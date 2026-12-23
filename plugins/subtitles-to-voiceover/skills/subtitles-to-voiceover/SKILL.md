---
name: subtitles-to-voiceover
description: "Check, fix, translate and time subtitle files (SRT or VTT), and turn them into a dubbing script: find overlaps, cues that are too fast to read and lines too long to say in their time, suggest shorter wording, and write a clean SRT and a cue sheet a voice actor can record from. Can also read the finished script aloud in Notevibes stock AI voices (no voice cloning) on the video's timing if the user asks. Use when the user has subtitles to check, fix or translate, or wants a dubbing script or a voiceover for a video."
---

# Prepare subtitles for dubbing

This skill turns an SRT or VTT file into clean, well-timed subtitles and a dubbing script: who says what, when, and how long they have. A voice actor, a studio or an AI voice can record from it. The subtitles and script are a complete result. Reading them aloud with Notevibes stock AI voices is optional and comes last (step 6).

## Rules

- **The user needs the right to use the video and its text.** If it looks like someone else's film or show, ask before going on.
- **Do not change the user's wording without asking.** Suggest changes and let the user decide. Never overwrite the original file.
- **Steps 1 to 5 use no credits.** Audio uses the user's Notevibes credits: make it only when the user asked for it, and say how many credits first.
- **Be open about AI voices.** If the user wants audio, say that the voices are AI-made.

## 1. Read and check the subtitles

Read every cue: its start, its end and its text. Drop formatting tags. Ask for the video's length if the user knows it. Work the numbers out with a script when you can run one.

Look for these problems. The limits are common ones for subtitles; use the user's own if they have a style guide.

- cues that overlap, are out of order or have no text
- too fast to read: more than about 17 characters per second (about 12 for Korean, 9 for Chinese and 4 for Japanese)
- on screen for less than about 0.8 seconds or more than 7 seconds
- more than two lines, or lines over about 42 characters (16 in Chinese, Japanese and Korean)
- likely typos, and names spelled in different ways

Show the user a short table of the problems, with the time and a suggested fix. Fix timing and line breaks yourself; ask about wording.

## 2. Translate, if asked

Translate for speaking, not word for word, and keep each line short enough for its time. Keep names and numbers right. Keep the original times, and let the user check the translation.

## 3. Prepare the lines for speaking

**Join cues into sentences.** Subtitles often break a sentence over two or three cues, and speech made from the pieces sounds choppy. Join cues that belong to one sentence and one speaker when the gap between them is under half a second: the line starts at the first cue's start and ends at the last cue's end. Keep different speakers apart. Give each line an id in order: `0001`, `0002`, and so on.

Mark who speaks. If the file does not say and it is not clear from the text, ask, or treat it as one speaker. Leave sound notes such as `[music]` in the subtitles but out of the script.

## 4. Check the spoken length

Speech runs at about 2.5 to 3 words per second in most European languages, and about 5 characters per second in Chinese, Japanese and Thai. A line may run on until the next line starts. If a line needs clearly more time than that, suggest shorter wording. Do not change the user's own text without asking.

## 5. Write the files

Write these to a `subtitles/` folder, or give them in the chat when there is no project folder:

- **the clean subtitles**, as a new SRT with the fixes the user agreed to, and one more per translation
- **the dubbing script**, as a table: line id, start, end, seconds available, speaker, text, and a note where a line is tight or a name needs care
- **open questions**: anything you were not sure about

Give a short summary: how many cues, what was fixed, and which lines are still too fast or too long. If they asked only for subtitles or a script, stop here. If they want it read aloud, or asked for a voiceover at the start, go to step 6.

## 6. Optional: read it aloud in stock AI voices

**Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice and never imitate the people in the video or any other real person, even if the user asks. Offer the closest stock voice by description instead.

You have the Notevibes MCP tools: `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `place_on_timeline`, `buy_credits`. If they are not connected, or a call says to sign in, tell the user to connect Notevibes and click Allow in the page that opens. No API key is needed.

### Voices and credits

- Search `list_voices` with the language's `locale` and a description in `q`. Offer two or three voices per speaker by name and how they sound, not by id, and let the user hear them with `preview_voices` without `text`, which is free. Wait until the user has chosen, unless they told you to pick.
- Call `estimate_speech_cost` with the same `lines` you will send, and tell the user in one short sentence what will be voiced and how many credits it will use. If the user asked for the audio, go on without a second confirmation. If they did not clearly ask for it, wait for their yes.
- `delivery: "overnight"` costs half and arrives within a day. Mention it for long videos, use it only if the user chooses it, and do not promise an hour.

### Make the audio

Call `create_speech` once with all `lines` (`id`, `text`, `voice`), `purpose: "video"`, `plugin: "subtitles-to-voiceover"`, the video's name as `title` (it names the files), and an `idempotencyKey`, so a retry does not charge twice. Call `get_speech_job` until `status` is `completed` or `failed`.

If credits run short, call `buy_credits` with the credits still needed, show the price and the checkout link, and wait until the user says they paid. Never retry in a loop.

### Place it on the timeline

Call `place_on_timeline` with the `jobId`, one cue per line (`id`, `start`, `end`), and `videoLength` if you know it. This is free.

The result shows a timing card: every line with its subtitle's time, marked if it fits, was sped up, ends after its subtitle, or is too long. Do not repeat the whole list in text; name only the lines that need a decision.

- `spedUp` lists lines that were made a little faster to fit.
- `tooLong` lists lines that still run into the next one. Suggest shorter wording for each.
- A line that ends a little after its own subtitle but before the next line is marked on the card only, not listed in the result. That is fine to keep. When `tooLong` is absent, say that no lines overlap, not that every line fits its subtitle.

**To redo a line**, agree on the new wording with the user and say how many credits that line uses. Then call `create_speech` with **only that line**, with the same `id` and the same `voice`. When it is done, call `place_on_timeline` again with the same `jobId`, all the cues, and the new job in `redoneJobIds` (keep earlier redo jobs in the list, oldest first). The other lines keep their audio and are not charged again. The user gets a new card marked "Updated"; tell them to download from that one.

### Give the user the audio

**If you can write files on the user's computer** (for example in Claude Code), save the track and the unpacked editor pack to a `voiceover/` folder in the project right away, plus the new SRT if you translated, and tell the user where they are. After a redo, save the new version under its own name, which ends in `-updated`, and do not overwrite the earlier one. Otherwise the user downloads from the card.

The user gets the full track (`audioUrl`, an MP3), the editor pack (`editorPackUrl`, which includes an SRT with the words as spoken) and the new SRT if you translated. Where the timing card is shown it has both downloads, so do not paste links as well; call `place_on_timeline` again whenever you need fresh ones. Say how long the track is, how many credits were used, and which lines were sped up or are too long. Tell them the voices are AI-made, and that the track still has to be added to the video in their editor.
