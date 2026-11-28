# claude-video-editor-skill

A **skeleton** Claude Code skill (`/podcast-edit`) that edits a podcast episode end to end, or just cuts regular clips out of any video. It removes filler words and long pauses, cleans the audio, exports lossless FLAC, makes vertical clips and thumbnails, writes captions per platform in your voice, and schedules the posts.

Created by **Giordano Bertin-Maurice** ([@jeeordahnoh](https://github.com/jeeordahnoh)), co-authored with Claude. It is a starting point: change the config, voice and look files to fit your own show.

## Two ways to use it

- **Long-form editing:** a full podcast edit, then clips, thumbnails and scheduling (`--mode full`), or the edit only (`--mode edit`).
- **Clipping only:** point it at any video with speech and get vertical clips, thumbnails, captions and a posting schedule (`--mode clips`).

## What you need first

| Tool | Why |
|---|---|
| [Claude Code](https://claude.com/claude-code), signed in | Runs the skill |
| Git | Downloads this repo |
| ffmpeg (with ffprobe) | All cutting, audio and video work |
| Python 3.10+ | Helper scripts |
| Whisper (`faster-whisper` recommended) | Speech-to-text with word timestamps, run locally. Used to find filler words, long pauses and the best clip moments, and to supply caption text |
| `opencv-python` | Keeps the 9:16 crop centred on the speaker's face |
| Pillow | Draws thumbnails |
| Optional: a GPU | Makes Whisper much faster |
| Optional: Chrome with Claude in Chrome | Only needed to schedule posts in the browser |

The skill checks for these on each run and tells you what is missing. It asks before downloading anything.

## Install

**1. Download the repo**

```powershell
git clone https://github.com/jeeordahnoh/claude-video-editor-skill.git
```

**2. Copy the skill into Claude Code's skills folder**

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\claude-video-editor-skill\skills\podcast-edit "$env:USERPROFILE\.claude\skills\podcast-edit"
```

macOS or Linux:

```bash
mkdir -p ~/.claude/skills
cp -r ./claude-video-editor-skill/skills/podcast-edit ~/.claude/skills/podcast-edit
```

That makes it available in every project. To use it in one project only, copy the same folder to `<your-project>/.claude/skills/podcast-edit` instead.

**3. Install the tools**

```powershell
pip install faster-whisper opencv-python pillow
```

Install ffmpeg from [ffmpeg.org](https://ffmpeg.org/download.html), or with a package manager (for example `winget install ffmpeg` on Windows, `brew install ffmpeg` on macOS), and make sure `ffmpeg -version` works in a new terminal.

**4. Restart Claude Code**

Start a new Claude Code session so it picks up the skill. Then run:

```
/podcast-edit <path to your video or episode folder>
```

If the command does not appear, check that the file is at `~/.claude/skills/podcast-edit/SKILL.md` and start a fresh session.

## First run

1. Claude checks your tools and tells you what is missing.
2. It asks the mode, an output folder (use an existing one, or it creates one with your OK), your platforms, niche, location and time zone.
3. It creates `config.yaml` and `style.yaml` from the templates (blank copies are in `examples/`). Keep them for later projects so you do not answer again.
4. It always does a dry run first. For a long-form edit you review the cuts before anything renders. For clips you approve one test clip before the rest.

**Recommended model:** Sonnet at Medium effort. Transcription and rendering run locally, so most of the work is reading transcripts and writing copy.

## Make it yours

Everything personal lives in two files, never in the skill itself:
- `config.yaml`: filler words, pause length, loudness, caption font and size, overlay and its chroma-key colour, clip length and count, logo.
- `style.yaml`: your niche, tone, words to avoid, call to action, disclaimer, and example captions, thumbnails and clips you like.

Put examples in `Reference\clips`, `Reference\thumbnails` and `Reference\captions.md`. Claude reads them before each batch.

## What you get

An edited video, lossless FLAC, vertical clips, thumbnails, a publishing pack, a posting schedule, a `usage-report.md`, and a `Posting-times.md` log of when clips go out and why.

## Safety

- It never overwrites or deletes your raw recording.
- It always schedules; it never publishes immediately.
- It never enters passwords and never changes account settings.
- It asks before downloading, creating folders or moving scheduled posts.

## Troubleshooting

| Problem | Fix |
|---|---|
| `/podcast-edit` is not found | Check the folder is `~/.claude/skills/podcast-edit/SKILL.md`, then start a new session |
| `ffmpeg` not found | Reinstall it and open a new terminal so the PATH updates |
| Whisper is very slow | Use a smaller model in `config.yaml`, or run on a GPU |
| Overlay shows a grey box | Set `overlay.chroma_key_color` to the exact background colour of your overlay |
| Schedule button is greyed out in Buffer | Check for a warning in each network section; Instagram allows at most 5 hashtags |

## Repo layout

```
claude-video-editor-skill/
  README.md
  LICENSE
  skills/
    podcast-edit/
      SKILL.md
  examples/
    config.example.yaml
    style.example.yaml
```

## Author

**Giordano Bertin-Maurice**: GitHub [@jeeordahnoh](https://github.com/jeeordahnoh). Co-authored with Claude.

Licensed under the MIT License (see `LICENSE`). If you fork or share this, please keep the credit.
