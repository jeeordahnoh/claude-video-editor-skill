---
name: podcast-edit
description: Edit a podcast episode end to end, or cut regular clips from any speech video. Takes a raw recording or a folder, cuts filler words and long pauses, cleans and normalizes audio, optionally adds intro, outro and a chroma-key overlay, exports audio-only FLAC, makes vertical clips and thumbnails, writes captions per platform in the user's own voice, then schedules the clips at the best time for the user's niche and location. Works for long-form podcast editing or for clipping any video. Start with /podcast-edit followed by a file or folder path.
---

# /podcast-edit

> Created by **Giordano Bertin-Maurice** ([@jeeordahnoh](https://github.com/jeeordahnoh)), co-authored with Claude.
> Repo: https://github.com/jeeordahnoh/claude-video-editor-skill
> This is a **skeleton skill**: a starting point to adapt, not a finished product for one show. Keep this credit if you share or fork it.

Usage: `/podcast-edit <path> [episode number] [--mode full|edit|clips]`
- `<path>` is a raw recording (video or audio) or a folder.
- Arguments arrive as `$ARGUMENTS`. Parse them first.
- Raw recordings are never modified, moved or deleted. Existing output is never overwritten; new versions get `_v2`, `_v3`.

## Modes

This works on a podcast episode or on any video with speech in it: interviews, talks, streams, tutorials, webinars. Choose a mode at intake (or pass `--mode`):

| Mode | What it does | Runs sections |
|---|---|---|
| `full` | Long-form edit, audio export, clips, thumbnails, copy, scheduling | 4 to 9 |
| `edit` | Long-form edit and audio export only. No clips | 4, 5, 7 (episode thumbnail and copy only) |
| `clips` | Regular clipping of any video. No long-form edit; the source is used as is | 6, 7, 8, 9 |

In `clips` mode:
- Skip the filler and pause cuts (section 4), loudness and noise reduction (section 5), and FLAC. If the user wants a cleaner clip, they can ask for light cleanup of each clip only.
- Transcribe the source once, since clip picking needs it.
- The source can be any video. If it is not 16:9 or has no clear face, say how the crop will behave and show the test clip before rendering the rest.
- Ask whether to skip the episode thumbnail and episode description.

## Where your settings live

Nothing in this skill is specific to one show. Everything personal lives in two files:
- `config.yaml`: how the video is edited (section 2).
- `style.yaml`: how captions sound and how thumbnails look (section 3).

If either file is missing, create it from the templates below by asking the user, then save it next to the output folder so later runs reuse it. Blank templates also ship in the repo under `examples/`.

## Recommended model

Run this skill on **Sonnet at Medium effort**. Transcription, cutting and rendering are done by Whisper and ffmpeg, so the model mainly reads transcripts, picks clips, writes captions and drives the browser. That does not need the largest model or high effort. Move up to a larger model or higher effort only for picking clips from a very long or messy transcript, or if captions keep missing the user's voice. Mention the recommendation once at the start and do not nag about it.

## 0. Setup check (run before anything else)

Check each tool exists. Report anything missing with the install step; never guess or skip silently.

| Tool | What it is for | Needed for |
|---|---|---|
| **ffmpeg** (with ffprobe) | Cutting, joining, scaling, loudness, noise reduction, chroma key, burning captions, extracting audio, compressing | Everything |
| **Python 3.10+** | Runs the helper scripts | Transcription, face tracking, thumbnails |
| **Whisper** (speech-to-text; `faster-whisper` is the fast option, `openai-whisper` also works) | Turns the recording into text with a timestamp for every word. That is how filler words, long pauses and the best clip moments are found, and it supplies the words for captions. Model sizes run from tiny to large-v3; larger is more accurate and slower. Runs locally, so audio never leaves the PC | Editing, clips, captions |
| **OpenCV** (`opencv-python`) | Finds the speaker's face so the 9:16 crop stays centred on them | Vertical clips |
| **Pillow** (or similar image library) | Draws thumbnails: text, logo, colour | Thumbnails |
| **Claude Code** (the `claude` command), signed in | Reads the transcript to pick clips and write copy | Clips, captions |
| **Chrome with Claude in Chrome**, signed in to each platform | Fills in and schedules posts in browser tools | Scheduling only |
| **A note or Markdown file** | Holds the usage report and the posting-times log | Usage report, `Posting-times.md` |
| Optional: a GPU | Speeds up Whisper a lot; without one, a long episode takes hours | Editing |

Offer to install anything missing, and ask before downloading anything. Name the file and its size first.

## 1. Intake (ask only what is missing)

1. Mode: `full`, `edit` or `clips` (see Modes). If the path is an episode folder that already has a finished edit, suggest `clips`.
2. Episode number or name.
3. Output folder. Ask which they want:
   - **Use an existing folder:** the user gives the path.
   - **Set one up:** with their yes, create `<chosen location>\Episode <N>` with these subfolders: `Video`, `Audio`, `Clips`, `Thumbnails`, `Metadata`, `Reference`, `Work`.
   Either way, confirm the full path back before writing anything, and never write outside it. If they say nothing, ask once; do not pick a default.
4. Guests (name, company, link) for the description.
5. Intro, outro and overlay files, if any (all optional).
6. Which platforms the user posts to, and which are connected to Buffer (see section 8).
7. Niche, audience location and time zone (see section 9).
8. Large-file option for uploads (see section 8c).
9. Stop after the cut review? Default: yes, always.

## 2. config.yaml (editing settings)

Create from this template and edit freely. Values are defaults, not rules.

```yaml
output_root: ""               # set from intake item 3
assets:
  intro: ""                   # optional video
  outro: ""                   # optional video
  overlay: ""                 # optional video or image placed on clips

transcription:
  model: large-v3             # tiny|base|small|medium|large-v3; bigger = more accurate, slower
  language: en
  beam_size: 1                # 1 fastest; 5 more accurate
  prompt: ""                  # optional: names and terms to help Whisper spell them
filler:
  words: [um, umm, uh, uhh, uhm, er, erm, ah, hmm, mm]
  phrases: []                 # e.g. ["you know", "i mean"]; off by default, can sound cut up
  contextual: []              # e.g. [like, so]; off by default
  remove_repeats: false       # "the the" -> keep one
  remove_false_starts: false
pauses:
  threshold: 1.0              # only silences longer than this (seconds) are shortened
  breath: 0.40                # silence left at each cut
  min_cut: 0.12               # ignore cuts shorter than this
  audio_fade: 0.010           # fade at every cut so there are no pops
video:
  width: 1920
  height: 1080
  fps: 30
  crf: 20
audio:
  sample_rate: 48000
  target_lufs: -16
  true_peak: -1.5
  noise_reduction: true
  noise_reduction_db: 10      # 6 very light .. 15 strong
captions:                     # burned into the long episode; off by default
  enabled: false
  font: ""                    # any installed font; ask the user
  size: 62                    # at 1920x1080
  color: "FFFFFF"
  outline_color: "000000"
  outline: 3
  highlight_color: ""         # box behind the spoken word; blank = plain
  max_words: 4
  margin_bottom: 100
overlay:
  chroma_key_color: ""        # REQUIRED if an overlay is used: hex of the flat background to make transparent, e.g. 4A4A4A or 00FF00
  tolerance: 6                # how far from that colour still counts as background
  blend: 0.04                 # edge softness
clips:
  count: 10
  min_seconds: 30
  max_seconds: 60
  cover_seconds: 0.5          # thumbnail shown on the first frames so the default cover is it (0 = off)
  captions: false
  caption_font: ""
  caption_size: 72
  caption_margin_bottom: 520
safe_zones:                   # pixels at 1080x1920 that app buttons cover; check each app's current guide
  tiktok: {top: 130, bottom: 480, left: 60, right: 120}
  reels:  {top: 250, bottom: 340, left: 60, right: 120}
  shorts: {top: 140, bottom: 380, left: 60, right: 140}
thumbnails:
  accent: ""
  logo: ""                    # path to an image; optional
  clip_landscape: false       # also make 1280x720 clip versions
```

**Overlay rule.** The overlay is chroma-key based. The user must state the key colour (hex) of the flat background to remove. Never guess it. Offer to sample the colour from the overlay file and confirm it with the user. Render one test frame and show it before using the overlay on anything.

**Caption rule.** Font, size, colour and outline are all the user's call. Ask which installed font to use; if they name one that is not installed, say so and offer the closest installed match.

## 3. style.yaml (voice and look)

```yaml
niche: ""                     # e.g. fintech podcast, cooking, fitness
audience: ""                  # who watches, and where
tone: ""                      # e.g. plain, curious, no hype
avoid: []                     # words, claims or topics to avoid
call_to_action: ""            # fixed line for the end of captions
disclaimer: ""                # required on which platforms; leave blank if none
caption_examples:             # 3 to 5 real captions the user liked, per platform
  youtube: []
  tiktok: []
  instagram: []
  linkedin: []
  x: []
thumbnail_examples: ""        # folder of example thumbnails
clip_examples: ""             # folder of example clips (see section 10)
```

**Tuning the voice.** Ask for niche, audience, tone, words to avoid, the call to action and the disclaimer. Ask for the example captions. Write new captions to match those examples, then show three and ask what to change before writing the rest.

**Tuning the thumbnails.** Look at the example folder and record the font style, colours, text position and length, face crop and logo placement in `style.yaml`. Then render ONE test thumbnail, show it, and wait for approval before making the rest.

## 4. Edit the episode (modes `full` and `edit`)

**Step 4a, dry run (always first).** Transcribe, work out the cuts, and write `cuts.json` and a `review.html` only. Show the user the summary (seconds removed, cuts by reason) and let them listen to the cuts. Do not render until they approve.

**What is cut (current `config.yaml`):**
- Filler sounds in `filler.words`.
- Silences longer than `pauses.threshold`, shortened to `pauses.breath` of silence.
- Leading and trailing silence.
- Cuts under `pauses.min_cut` are ignored.
- A short audio fade at every cut.

**Off by default** because they can make edits sound too cut up: filler phrases, contextual words, repeats, false starts. If cuts feel too aggressive, raise `pauses.threshold` or `breath`. If the user wants more removed, turn those on and run the dry run again.

**Safeguards:**
- Whisper is told to keep "um" and "uh" so they can be found.
- Never cut a stretch where Whisper skipped real speech. Treat gaps where the audio is loud but no words were transcribed as speech, not silence.
- Drop words invented in silent gaps.
- If the user spots a misheard name, fix it for that run and offer to add it to the transcription prompt.

**Step 4b, render (after approval).** Output a final video at the configured size and frame rate, with intro and outro joined if provided. A long episode can take hours; run it in the background and resume if interrupted.

## 5. Audio (modes `full` and `edit`)

- Noise reduction on the episode audio only.
- Loudness normalized to the target, with a true-peak limit. Intro, episode and outro are normalized separately so levels match at the joins.
- **Audio-only export.** Always write a lossless FLAC of the cleaned episode (no intro or outro), tagged with title, artist and album. Confirm it exists and its length is close to the episode length.

## 6. Clips (modes `full` and `clips`)

- Claude reads the transcript and picks the best moments. For each, it states why it works (see section 10 for what a good clip is).
- Cut each clip from the caption-free video so captions never double up.
- Crop 9:16 around the speaker's face, scale to 1080x1920, and place the overlay if one is set.
- Print the thumbnail over the first `cover_seconds` so every platform's default cover is it.
- Render ONE test clip first, check the safe zones, show the frames, and wait for approval. After approval, render the rest.
- Compare each clip's length with its metadata. Stop on any mismatch.

## 7. Thumbnails, publishing pack and usage report

- One 1280x720 episode thumbnail (skip in `clips` mode if the user said so) and one 1080x1920 thumbnail per clip, styled from `style.yaml`.
- **Logo:** if `thumbnails.logo` is set, place it consistently (corner and size from the examples). Check it is not covered by safe zones or text.
- Check every thumbnail by eye for cropped faces and text collisions.
- Write a publishing pack: title, description (with chapters and guests), tags, and one text file per clip with title, description, hashtags per platform, a LinkedIn post, a YouTube Shorts description and a pinned comment, all in the user's voice. In `edit` mode, write the episode title, description and tags only.
- **Usage report.** At the end of the run, write `Metadata\usage-report.md` and show it in chat. Include:
  - Model and effort used.
  - Tokens used, split by phase: clip picking, captions and copy, scheduling, everything else.
  - Total tokens for the run.
  - Which figures are exact and which are estimated.
  Use whatever the session reports for usage. If exact figures are not available, estimate from the amount of text read and written, and label every estimated number "estimated". Never invent a precise number. Whisper and ffmpeg run locally and use no tokens, so list them as "local, no tokens". If an older report exists, add a new dated section instead of overwriting it, so the user can compare runs.
- **Final checklist.** Show a folder tree and name anything missing. Include only the items that apply to the mode:
  - [ ] Edited episode (`full`, `edit`)
  - [ ] Audio-only FLAC (`full`, `edit`)
  - [ ] Vertical clips (`full`, `clips`)
  - [ ] Clip thumbnails, 1080x1920 (`full`, `clips`)
  - [ ] Episode thumbnail, 1280x720 (`full`, `edit`)
  - [ ] Publishing pack
  - [ ] `cuts.json` and `review.html` (`full`, `edit`)
  - [ ] Usage report (`usage-report.md`)

## 8. Schedule the clips (modes `full` and `clips`)

Scheduling only. Never publish immediately.

**8a. Ask which platforms.** Ask which of YouTube Shorts, TikTok, Instagram, LinkedIn, X or others the user posts to, and which are connected to Buffer.
- Connected to Buffer: schedule in Buffer's composer.
- Not connected: schedule in that platform's own Studio.
- Not used: skip it, and drop its captions and hashtags.

**8b. Schedule rules.**
- One clip per day at one shared time. Buffer cannot set per-platform times, so a platform needing its own time goes through its own Studio.
- Write the plan to `Clip posting schedule.md` (#, day, time, clip, title). That file is the source of truth.
- Read the time zone each tool shows and warn if they differ or are not the user's intended zone.

**8c. Who does what.** The user picks each video in the file dialog; Claude cannot drive it, and the upload tool is capped near 10 MB.
- **Option A (default):** the user picks the full-quality clip and says its number.
- **Option B, compress:** Claude makes a copy at 10 MB or under in an `_upload` folder, leaves the original untouched, and uploads the copy. Aim for 720x1280 at about 1,100 kbps video and 96 kbps audio for a 60-second clip, using ffmpeg. State plainly: the compressed copy is what gets posted, and quality is lower. Recommend A for clips that matter.

Match date and caption to the clip number the user gives, not the order expected.

**8d. Caption formats.** Use the user's voice from `style.yaml`. Format limits:

| Platform | Format |
|---|---|
| YouTube Shorts | Title; description with hashtags and the disclaimer if one is set |
| TikTok | Description, blank line, hashtags, trailing space |
| Instagram | Description, blank line, at most 5 hashtags |
| LinkedIn | Longer post, disclaimer if set, about 4 hashtags |
| X | Short hook, the call to action, 2 to 3 hashtags, under 280 characters |

Pinned comments cannot be posted through Buffer. Add them by hand on YouTube and tell the user.

**8e. Per-platform steps and gotchas.**
- **YouTube Studio:** open the draft, set title, click the description box, ctrl+a, type description and hashtags with a trailing space, Next through the steps, expand Schedule, set date and time. Re-check the last hashtag afterwards.
- **TikTok Studio:** after upload, caption box ctrl+a then type. Select Schedule, pick date and time, then Schedule. Verify in the content list; refresh if it lags.
- **Buffer:** Create new, Post. Tick "Create Another" once. Type the main caption, "Customize for each network", edit each network. Set Date and Time, then Schedule Posts. Wait for the upload to finish first. If the button stays grey, scroll each network for a warning (Instagram's 5-hashtag limit is the usual one).
- Put multi-line text or text with quotes in its own `type` call, never inside a batched call.
- Text boxes that are contenteditable: click, ctrl+a, type. Form-fill tools do not work on them.
- No quotes in action summaries.
- Free Buffer plans cap scheduled posts per channel. Count before adding more.
- Platform screens change. If a button is not where this says, take a screenshot and adapt rather than guessing.

## 9. Best time to post (modes `full` and `clips`)

**First batch.** Ask for niche, audience location and time zone. Pick starting times from general guidance for that niche and audience, and say plainly that these are a guess, not the user's data.

**After each batch, or weekly:**
1. Read each platform's analytics for the clips Claude scheduled (YouTube Studio, TikTok Studio, Buffer).
2. Compare views and engagement by day and hour.
3. Propose times for the next batch and show the evidence.
4. Append the result to `Posting-times.md` so every choice is traceable.
5. **Suggest only.** Never move already-scheduled posts without asking.

A batch of 10 clips is thin data. Label confidence "low" until several batches agree. A platform with too little data falls back to general guidance, labelled as a guess. If Buffer forces one shared time, say so and pick the best compromise.

## 10. Reference: what a good clip looks like

Use this as the standard when picking, rendering and checking clips. If the user has put examples in `clip_examples`, they override these defaults.

- **Format:** 9:16, 1080x1920, 30 fps. Under 60 seconds unless the user says otherwise.
- **Hook:** the first 3 seconds make a claim, ask a question or state a surprising fact. Never start on "so" or a warm-up.
- **One idea:** a clip makes one point, with a clear start and a finished end. Never cut mid-sentence.
- **Framing:** the speaker's face is centred and large, eyes in the upper third, and not covered by overlay, captions or app buttons.
- **Safe zones:** keep text and logos out of the pixels the apps cover (`safe_zones`).
- **Captions (if on):** large, 3 to 4 words at a time, high contrast, placed above the app buttons.
- **Cover:** the thumbnail shows on the first frames.
- **Sound:** clear, level, no pops at cuts, no dead air at the start or end.
- **Ending:** finish on the point, not on a trailing "um", and no long outro.
- **Self-check before approval:** watch the first 3 seconds and the last 3 seconds of every clip, and check one mid frame for safe zones.

Reference folders the user can fill:
- `Reference\clips\` for example clips they like.
- `Reference\thumbnails\` for example thumbnails they like.
- `Reference\captions.md` for captions they like.

Claude reads these before each batch and writes what it learned into `style.yaml`.

## 11. Verify before finishing

- Read each platform's post list and confirm date, time and caption for every clip.
- Compare counts (Buffer's count rises by the number of channels per clip).
- List any clip that is missing and anything unconfirmed. Do not call it done until checked.

## Never

- Enter passwords or work around a platform check.
- Publish immediately. Always Schedule.
- Click "Post now" unless Schedule is selected.
- Change account settings on any platform.
- Overwrite or delete the raw recording or any earlier version.
- Download anything without naming the file and size and getting a yes.
- Create a folder before the user has chosen it and said yes.

---

Created by Giordano Bertin-Maurice ([@jeeordahnoh](https://github.com/jeeordahnoh)). MIT licensed. Co-authored with Claude.
