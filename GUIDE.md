# Using Meeting Bot

[INSTALL.md](INSTALL.md) gets the app running. This is what an actual meeting looks
like, start to finish, and what to do with the note afterwards. If something is broken
rather than unclear, go to [SUPPORT.md](SUPPORT.md).

## The shape of it

Meeting Bot does nothing until you click **Start Recording**. There is no meeting
detection, no background mic watching, nothing at login. You start it, it records, you
stop it, and a note appears. Everything between those two clicks happens on your Mac.

## Before you click Start

Two choices sit in the menu bar 🎤 and in the Meetings window, and both apply to the
recording you are about to make:

**Template** shapes the summary. The default is a general meeting; the others ask the
model for different things.

| Template | Sections you get |
|---|---|
| General | Summary · Key points · Decisions · Action items · Open questions |
| Standup | TL;DR · Updates, per person (done / doing / blockers) · Action items · Blockers to resolve |
| 1:1 | Summary · Topics discussed · Feedback & recognition · Growth & development · Action items · Follow up next time |
| Interview | Summary · Background & experience · Strengths · Concerns / risks · Notable answers · Recommendation |
| Sales call | Summary · Pain points & needs · Requirements & criteria · Objections & concerns · Next steps · Deal signals |

**Destination** decides where the finished note is filed: **Apple Notes**, **Google
Docs**, or **Markdown files**. Markdown is always written regardless, because it backs
the local search index — the destination adds a copy, it does not replace one.

Google Docs needs a one-time authorization (`mbot auth-google`, which opens a browser
once). Apple Notes files into a folder in your first Notes account; pick an "On My Mac"
account if you want the notes to stay off iCloud.

## During the meeting

Click **Start Recording**. Two audio streams are captured separately:

- **Me** — your microphone.
- **Them** — the system audio already playing on your Mac, via ScreenCaptureKit.

Keeping them apart is what makes speaker attribution reliable, and it is why Screen
Recording permission is required even though no video is ever captured.

The app reads your calendar at this moment, and only at this moment, to title the note
after whatever meeting is happening. Nothing else is taken from it.

Audio is written in chunks as you go, so a crash or a force-quit does not cost you the
meeting — `mbot recover` finishes anything left interrupted.

**Rough notes.** If you record from the terminal, `mbot record` prints the path to a
`notes.txt` inside the session directory. Anything you jot there is handed to the
summary alongside the transcript, so the model knows what mattered to *you*. (This is a
CLI feature today — the app does not surface the file.)

## Stopping

Click **Stop & Make Note**. Four things run in order:

1. **Transcription** — Whisper, on your Mac, merging the two streams into one
   timeline. The first run downloads the model (~1.5 GB); later runs do not.
2. **Refinement** — fillers, stutters and false starts are cleaned out of the
   transcript. This is local.
3. **Summary** — the transcript *text* goes to NVIDIA NIM with your key and comes back
   as a summary. **This is the only step that touches the network.**
4. **Export** — the note is written to your destination, and to Markdown.

The note opens when it is done.

**Without an API key**, step 3 is skipped and you get a transcript-only note. Recording,
transcription and refinement are unaffected. Set a key later and
`mbot summarize` fills in the summary for a session you already recorded.

## Where things live

```
~/.local/share/meetingbot/notes       # the Markdown notes + the search index
~/.local/share/meetingbot/sessions    # raw audio chunks and manifests, per meeting
```

Sessions are the recording; notes are the output. Deleting a session frees the disk
without touching the note.

## After the meeting

```bash
mbot list                      # recent notes
mbot open                      # open the latest note
mbot search "pricing"          # full-text search across every note
mbot ask "what did we decide about the deadline?"   # a question across all meetings
mbot transform key_points      # reshape a transcript: key_points | formal | short | long
mbot diarize                   # label individual remote speakers (Speaker A/B/C)
mbot summarize                 # (re)summarize, e.g. after adding a key
mbot sessions                  # what was recorded and what state it is in
```

`ask` and `summarize` use your key; the rest are local. `mbot --help` lists everything.

## Browser meetings

For Google Meet, Zoom web or Teams web, the Chrome extension captures **that tab's**
audio plus your mic — not everything playing on the Mac — and streams it to the app's
local server. Start the server first:

```bash
/Applications/MB.app/Contents/Resources/mbot serve
```

Then click the extension in the meeting tab and press **Start**. The extension holds no
key of its own; summaries use the one the server already has. It only works while that
server is running on the same Mac. Setup is in [INSTALL.md §5](INSTALL.md#5-connect-the-chrome-extension-browser-tab-meetings).

## What leaves your Mac

Audio never does. Neither does the raw recording, the session directory, or the search
index. The single outbound call is the summary, and only when you have set a key: the
refined transcript text goes to NVIDIA and the summary comes back. No key means no
network calls at all. [PRIVACY.md](PRIVACY.md) has the long version.

One thing worth saying out loud: recording a meeting may require the consent of the
people in it, depending on where you are. The app makes recording deliberate rather than
automatic for that reason.
