# Support — Meeting Bot

Install instructions are in [INSTALL.md](INSTALL.md). This file is for when something is
not working.

## Before you file

1. Confirm **Screen Recording** permission is granted — Meeting Bot captures the system
   audio that is already playing on your Mac, and macOS gates that behind this permission.
2. Confirm **Microphone** permission is granted, if "Me" is missing from transcripts.
3. Confirm you are on macOS 14 or later.
4. Check whether the problem is capture (no audio at all) or transcription (audio
   recorded, no text) — they have different causes and it is the first thing anyone will
   ask.

## Getting help

Open an issue at <https://github.com/sandeepvijayarao09/meeting-bot/issues> with:

- Which front-end: the Mac app, the Chrome extension or the iOS app
- Your macOS version and Mac model
- The meeting app in use (Zoom, Meet, Teams, FaceTime, a browser tab)
- Whether the recording produced audio, a transcript, both or neither
- Whether summaries are configured (NVIDIA NIM key present)

**Never paste a meeting transcript or an API key into an issue.** Describe the failure
instead, or redact thoroughly.

## Common problems

| Symptom | Likely cause |
|---|---|
| No audio captured at all | Screen Recording permission not granted, or granted to an older build |
| "Them" is silent, "Me" works | System audio capture failed; check the audio device and that the meeting is actually playing through the Mac |
| "Me" is silent, "Them" works | Microphone permission denied, or the wrong input device is selected |
| Audio recorded, no transcript | The Whisper model is missing or still downloading |
| Transcription is very slow | Whisper runs on your Mac; a larger model is slower. Try a smaller one |
| Summaries never appear | No NVIDIA NIM key configured — transcription works without it, summaries do not |
| Summaries stop working | Free-tier credits exhausted; the transcript and notes are unaffected |
| Speaker labels are wrong | Diarization is optional and imperfect; Me/Them from mic vs system audio is the reliable split |
| Chrome extension cannot reach the app | The extension talks to `127.0.0.1` — the Mac app must be running |
| Export to Apple Notes fails | Check which Notes account is selected (iCloud vs on-device) |
| Gatekeeper warning on first launch | The current download is notarized; if you see this, you have an older build |

## Privacy reminder

Raw audio is transcribed locally and is never uploaded. The only optional network call
sends finished transcript **text** to summarize it. See [PRIVACY.md](PRIVACY.md).

## Security issues

Do not open a public issue. Follow [SECURITY.md](SECURITY.md).
