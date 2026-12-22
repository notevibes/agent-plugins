---
name: audiobook-cast
description: "Turn a book or manuscript into a cast audiobook: split it into chapters, find the narrator and every speaking character, write a cast list and a script that says who speaks each line, and voice it chapter by chapter with Notevibes AI voices (stock voices, no voice cloning). Use when the user wants an audiobook, a narrated book or story, different voices for the characters in a book, or a list of who speaks in a manuscript."
---

# Audiobook with a full cast

This skill turns a manuscript into three things: chapters, a cast list, and a script that says who speaks each line. Voicing the script with Notevibes stock voices is the last step, and only when the user wants audio.

Follow the steps in order. Ask the user only where a step says so.

## Rules

- **Never change the author's words.** Do not shorten, correct or modernise the text unless the user asks. If you see a likely typo, list it for the user.
- **The user needs the right to use the text.** It should be their own book, one they have permission for, or one in the public domain. If it looks like someone else's published book, ask before going on.
- **Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice and never imitate a real or named person, even if the user asks. Offer the closest stock voice by description instead.
- **Making audio uses the user's Notevibes credits.** Only make it when the user asked for audio, and always say how many credits it will use before you start (step 5).

## 1. Split the book into chapters

Read the whole manuscript. Use the book's own chapter headings. If there are none, propose breaks at scene changes and ask the user to confirm them. Leave out page numbers, running headers and the table of contents. Ask whether to include front and back matter such as a dedication or author's note.

Tell the user how many chapters and roughly how many characters of text you found.

## 2. Write the cast list

Write `audiobook/cast.json` with one entry for the narrator and one for each character who speaks:

- `name`, plus `aliases` (other names, titles and nicknames the book uses for the same person)
- `description`: age, temperament and way of speaking, taken from the book, not invented
- `chapters` they speak in and their number of lines
- `voice` and `style`: empty until step 4

In a first-person book the narrator is usually also a character. Give both one entry, so they share a voice.

Show the user the cast, most lines first, and ask them to correct it before you go on.

## 3. Write the script

Write one file per chapter, `audiobook/script/ch01.json`: an array in reading order of `{ "id", "speaker", "text", "style" }`.

- `id`: chapter and line number with zeros in front, such as `ch01_0001`, so files sort in reading order. Ids are unique and do not change between runs.
- The chapter title is the first line, read by the narrator.
- Split a paragraph where the speaker changes. In `"Run," said Mira. "Now."`, Mira speaks `Run,` and `Now.`, and the narrator speaks `said Mira.`
- Keep narration in whole paragraphs. Short pieces sound choppy.
- `style` is optional: a short phrase only where the book says how a line is spoken ("whispering", "furious").
- If you cannot tell who speaks, set `speaker` to `"?"`. Never guess silently.

Then check each chapter: joining the `text` of every line must give back the chapter's words, in order, with nothing missing or repeated. Quotation marks and spacing may differ. Fix any difference.

Show the user the lines marked `"?"` and ask who speaks. The cast list and script are a complete result on their own. Ask whether they also want the audio.

## 4. Choose the voices

You have the Notevibes MCP tools: `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `list_speech_jobs`, `get_balance`, `buy_credits`, `get_usage`. If they are not connected, or a call says to sign in, tell the user to connect Notevibes and click Allow in the page that opens. No API key is needed.

- Start with the narrator, who reads most of the book. Search `list_voices` with the book's `locale` and a description in `q`, such as "calm warm storyteller".
- For each main character find two or three voices that fit the description. Let the user hear them with `preview_voices` without `text`, which is free, and choose.
- Pick voices for minor characters yourself, and make characters who talk to each other easy to tell apart.
- Write the chosen ids into `audiobook/cast.json`. A character keeps one voice for the whole book.

## 5. Voice the book

**Say the credits first.** Call `estimate_speech_cost` with the same `lines` you will send. For a whole book, estimate every chapter and give the total. Tell the user in one short sentence what will be voiced and how many credits it will use, and that `delivery: "overnight"` costs half and arrives within a day. Do not promise an hour. Use overnight only if they choose it.

**Start with a sample.** Voice the opening scene, about 10 to 20 lines, and let the user listen before the rest. Changing a voice after the whole book is made uses credits again. After the user approves the sample and the total, make the remaining chapters without asking again for each one.

**Make each chapter.** Call `create_speech` once per chapter with `lines` (each with `id`, `text`, the speaker's `voice` and the line's `style`), a `title`, and an `idempotencyKey` such as `mybook-ch01-v1`, so a retry does not charge twice. Do not voice the sample's lines a second time: leave them out of chapter 1 and use the files you have. If every line in a chapter has the same voice, send the chapter as `text` instead and get one finished file back.

**Collect the files.** Call `get_speech_job` until `status` is `completed` or `failed`. Save the files to `audiobook/audio/ch01/`. Links last one hour; call `get_speech_job` again for fresh ones. Record each `jobId` in `audiobook/progress.json`, so a long book can continue in a later conversation. For overnight jobs, tell the user they can close the chat and come back.

**If credits run short,** stop, call `buy_credits` with the credits still needed, show the price and the checkout link, and wait until the user says they paid. Never retry in a loop. Chapters already made are kept.

## 6. Join each chapter

A chapter with several voices arrives as one MP3 per line. If you can run commands and `ffmpeg` is installed, write the files in reading order to `audiobook/audio/ch01/list.txt`, one `file 'ch01_0001.mp3'` per row, and join them:

```
ffmpeg -f concat -safe 0 -i list.txt -c:a libmp3lame -b:a 128k ../ch01.mp3
```

Check that the joined file is about as long as its lines together. If `ffmpeg` is not available, do not install it without asking. Give the user the numbered files, which play in reading order, and say that they are not joined.

## 7. Report

Tell the user which chapters are finished, where the files are, how many credits were used, and anything still open: failed chapters, unclear speakers, possible typos. Remind them once that the voices are AI-made, and that audiobook stores may ask them to say so.
