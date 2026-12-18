# Architecture — how the pieces fit

[CONTRIBUTING.md](../CONTRIBUTING.md) covers the mechanics of sending a change. This is
the map you want before making one: what the parts are, where the seams are, and where
to put a new feature so it reaches every front-end instead of one.

## One pipeline, several front-ends

There are four ways to start a recording — the macOS app, the Chrome extension, the
`mbot` CLI, and the iOS app — and they converge almost immediately. Everything after
capture is shared.

```
macOS app (SwiftUI)  ─┐
Chrome extension     ─┼─→  a session directory  ─→  transcribe → refine → summarize → export
mbot CLI             ─┘                                                                  │
                                                                                   note + index
iOS app  ──────────────→  MeetingBotKit, entirely in-process  ─────────────────────→  note
```

The session directory is the seam that matters. Anything that can produce one gets the
rest of the pipeline for free, which is why the extension's server writes the exact
same format the native capture does rather than inventing its own.

## The Swift side (`mac/`)

Four SwiftPM targets, three of which the iOS app also links (`ios/MB/project.yml`
pulls in the CaptureKit and MeetingBotKit products rather than duplicating them).

| Target | What it is |
|---|---|
| `MeetingBot` | The SwiftUI app: menu bar, Meetings window, Settings, calendar titling, permissions. |
| `CaptureKit` | Audio capture. `MicCapture` and `SystemAudioCapture` (ScreenCaptureKit) feed `SessionRecorder`, which writes chunked WAVs through `StreamWriter` and logs them via `Manifest`. |
| `MeetingBotKit` | The native, in-process pipeline: `MeetingPipeline`, `AppleSpeechASR`, `Refiner`, `Transcript`, and the summary `Providers` (NIM, Gemma). This is what iOS runs. |
| `audiocap` | A small CLI capture helper. The GUI does **not** use it — it captures in-process through CaptureKit. `audiocap` is the CLI's path. |

That last row catches people out. If you are chasing a GUI capture bug, `audiocap` is
not in the picture.

## The Python side (`meetingbot/`)

| Module | Responsibility |
|---|---|
| `cli.py` | The `mbot` command surface. |
| `recorder.py` | Orchestrates one meeting: capture → live transcription → note. Shared by the CLI and the dev menu bar app. |
| `capture.py` | Spawns and stops the `audiocap` helper. |
| `transcribe.py` | mlx-whisper, merging the mic and system streams into one timeline. |
| `refine.py` | Cleans fillers, stutters and false starts out of the transcript. Local. |
| `summarize.py` | NVIDIA NIM. **The only module that uses the network or spends credits.** |
| `notes.py` | Markdown note writing and the SQLite FTS5 search index. |
| `exporters/` | Where a finished note is filed. See below. |
| `server.py` | The `mbot serve` WebSocket server the Chrome extension talks to. |
| `diarize.py`, `transform.py`, `ask.py`, `analytics.py` | Optional extras: speaker labels, text tools, cross-meeting Q&A, talk-time stats. |
| `config.py` | Env vars and defaults. Reads `~/.config/meetingbot/.env` first. |

## The seam between Swift and Python

The shipped app does not import Python. It runs the bundled sidecar as a subprocess —
`RecordingController.runPipeline` builds:

```
mbot process <session-dir> --print-note-path [--title "..."]
```

with three environment variables carrying the user's choices: `MBOT_EXPORTERS` (the
destination), `MBOT_TEMPLATE` (the summary template), and `MBOT_NOTES_DIR` (pinned so
the pipeline writes exactly where the Meetings window reads). `Paths.mbotExecutable()`
finds the sidecar in `Contents/Resources/mbot`, or at `MBOT_BIN` during development.

A native path exists behind `MBOT_NATIVE_PIPELINE=1` (`Paths.swift`), which runs
MeetingBotKit in-process and skips the sidecar entirely. It is the Mac App Store
migration route, since the App Sandbox forbids the Python subprocess — see
[RELEASE.md](../RELEASE.md).

## The on-disk contract

A session directory is the whole interface between capture and everything else:

```
20261125-130215-meeting/
  manifest.jsonl     one line per closed audio chunk
  meta.json          title, timing, session metadata
  mic-0001.wav …     your microphone, in chunks
  sys-0001.wav …     system audio, in chunks
```

A manifest line is exactly:

```json
{"stream":"sys","file":"sys-0001.wav","start":0,"end":30.02}
```

Chunking is deliberate: a crash loses at most the open chunk, and `mbot recover`
finishes whatever was interrupted. Transcription feeds the tail of the previous chunk's
transcript back in as Whisper's `initial_prompt`, so proper nouns survive the 30-second
boundaries.

## The extension protocol

One WebSocket to `ws://127.0.0.1:8765`:

- text `{"type":"start","title":"..."}` → `{"type":"started",...}`
- binary: **1 tag byte** (`0` = mic, `1` = tab) followed by Int16LE PCM at 16 kHz mono
- text `{"type":"stop"}` → `{"type":"note",...}`

The handshake enforces an origin allow-list — browser extensions and originless clients
only, never web page origins. That closes a cross-site WebSocket hijacking vector where
any page you visited could drive recordings on localhost. Pin a single origin with
`MBOT_ALLOWED_ORIGIN`.

## Where to add things

**A new export destination.** Implement the `Exporter` protocol in
`meetingbot/exporters/base.py` — a `name`, an `available()` check, and
`export(meta, summary_md, transcript_md) -> ExportResult` — then add an instance to
`_REGISTRY` in `exporters/__init__.py`. Users select it with `MBOT_EXPORTERS`. Markdown
is always written regardless, because the search index reads it; your target adds a
copy. Raise `NeedsSetupError` rather than failing opaquely when credentials are absent.

**A new summary template.** Drop a Markdown prompt in `prompts/` and add its name to
`TEMPLATES` in `config.py`. The macOS app's picker reads the same list.

**A new front-end.** Produce a session directory in the format above and call
`mbot process` on it. That is the entire contract — it is how the extension works
without sharing a line of code with the Mac app.

**Anything touching capture.** Decide first whether it is the GUI path (CaptureKit,
in-process) or the CLI path (`audiocap`). They are genuinely separate.

## Build and release

```bash
make check           # the full gate: ruff, mypy, pytest+coverage, Swift, extension, iOS
make app             # build dist/MB.app with the embedded sidecar
make notarize        # sign + notarize + staple, then audit    (needs Developer ID)
make release-check   # audit the BUILT artifact, not the source tree
```

The distinction in that last line is the one to internalize. `make check` tests the
repository; users download a bundle. Two defects shipped in the 1.0.0 DMG precisely
because nothing inspected the artifact — missing prompt templates and a stale sidecar,
both invisible to the test suite. `scripts/preflight-release.sh` exists for that, and
must end with `fit for public distribution`.

`scripts/build-sidecar.sh` fingerprints its inputs (`meetingbot/`, `prompts/`,
`uv.lock`, `pyproject.toml`) and rebuilds when they change, so `dist/` cannot leak a
previous release's sidecar into a new build.

Version numbers live in several files that nothing reconciles automatically; the table
in [RELEASE.md](../RELEASE.md#versioning) lists every one, and `tests/test_version.py`
enforces the pairs that must never diverge.
