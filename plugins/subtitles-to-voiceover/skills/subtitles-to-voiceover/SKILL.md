---
name: subtitles-to-voiceover
description: "Turn a subtitle file (SRT or VTT) into a voiceover or dub that matches the video's timing: translate the subtitles if asked, group them into natural sentences, voice them with Notevibes AI voices (stock voices, no voice cloning), and place every line on one audio track with timeline files for video editors. Use when the user has an SRT or VTT file and wants a voiceover, a dub, another language, or audio timed to a video."
---

# Voiceover from subtitles

This skill turns an SRT or VTT file into one audio track that matches the video, and an editor pack with the separate lines.

## Rules

- **The user needs the right to use the video and its text.** If it looks like someone else's film or show, ask before going on.
- **Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice and never imitate the people in the video or any other real person, even if the user asks. Offer the closest stock voice by description instead.
- **Making audio uses the user's Notevibes credits.** Only make it when the user asked for audio, and always say how many credits it will use before you start (step 4).

You have the Notevibes MCP tools: `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `place_on_timeline`, `buy_credits`. If they are not connected, or a call says to sign in, tell the user to connect Notevibes and click Allow in the page that opens. No API key is needed.

## 1. Read the subtitles

Read every cue: its start, its end and its text. Drop formatting tags and sound notes such as `[music]`. Ask for the language of the voiceover if it is not clear, and for the video's length if the user knows it.

**Join cues into sentences.** Subtitles often break a sentence over two or three cues, and speech made from the pieces sounds choppy. Join cues that belong to one sentence and one speaker when the gap between them is under half a second: the line starts at the first cue's start and ends at the last cue's end. Keep different speakers apart. Give each line an id in order: `0001`, `0002`, and so on.

## 2. Translate, if asked

Translate for speaking, not word for word, and keep each line short enough for its time. Keep names and numbers right. Show the user the translation before making audio, and write it as a new SRT with the original times.

## 3. Check the length

Speech runs at about 2.5 to 3 words per second in most European languages, and about 5 characters per second in Chinese, Japanese and Thai. A line may run on until the next line starts. If a line needs clearly more time than that, suggest shorter wording. Do not change the user's own text without asking.

## 4. Voices and credits

- Find the speakers from the subtitles. If the file does not say who speaks, ask, or use one voice.
- Search `list_voices` with the language's `locale` and a description in `q`. Offer two or three voices per speaker, and let the user hear them with `preview_voices` without `text`, which is free.
- Call `estimate_speech_cost` with the same `lines` you will send, and tell the user in one short sentence what will be voiced and how many credits it will use. If the user asked for the audio, go on without a second confirmation. If they did not clearly ask for it, wait for their yes.
- `delivery: "overnight"` costs half and arrives within a day. Mention it for long videos, use it only if the user chooses it, and do not promise an hour.

## 5. Make the audio

Call `create_speech` once with all `lines` (`id`, `text`, `voice`), `purpose: "video"`, `plugin: "subtitles-to-voiceover"`, the video's name as `title` (it names the files), and an `idempotencyKey`, so a retry does not charge twice. Call `get_speech_job` until `status` is `completed` or `failed`.

If credits run short, call `buy_credits` with the credits still needed, show the price and the checkout link, and wait until the user says they paid. Never retry in a loop.

## 6. Place it on the timeline

Call `place_on_timeline` with the `jobId`, one cue per line (`id`, `start`, `end`), and `videoLength` if you know it. This is free.

The result shows a timing card: every line with its subtitle's time, marked if it fits, was sped up, ends after its subtitle, or is too long. Do not repeat the whole list in text; name only the lines that need a decision.

- `spedUp` lists lines that were made a little faster to fit.
- `tooLong` lists lines that still run into the next one. Suggest shorter wording for each.
- A line that ends a little after its own subtitle but before the next line is marked on the card only, not listed in the result. That is fine to keep. When `tooLong` is absent, say that no lines overlap, not that every line fits its subtitle.

**To redo a line**, agree on the new wording with the user and say how many credits that line uses. Then call `create_speech` with **only that line**, with the same `id` and the same `voice`. When it is done, call `place_on_timeline` again with the same `jobId`, all the cues, and the new job in `redoneJobIds` (keep earlier redo jobs in the list, oldest first). The other lines keep their audio and are not charged again. The user gets a new card marked "Updated"; tell them to download from that one.

## 7. Give the user the result

**If you can write files on the user's computer** (for example in Claude Code), save the track and the unpacked editor pack to a `voiceover/` folder in the project right away, plus the new SRT if you translated, and tell the user where they are. After a redo, save the new version under its own name, which ends in `-updated`, and do not overwrite the earlier one. Otherwise the user downloads from the card.

The user gets the full track (`audioUrl`, an MP3), the editor pack (`editorPackUrl`, which includes an SRT with the words as spoken) and the new SRT if you translated. Where the timing card is shown it has both downloads, so do not paste links as well; call `place_on_timeline` again whenever you need fresh ones. Say how long the track is, how many credits were used, and which lines were sped up or are too long. Tell them the voices are AI-made, and that the track still has to be added to the video in their editor.
