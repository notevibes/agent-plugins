---
name: audiobook-creator
description: "Turn a book or manuscript into a cast audiobook: split it into chapters, find the narrator and every speaking character, write a cast list and a script that says who speaks each line, and voice it chapter by chapter with Notevibes AI voices (stock voices, no voice cloning). Use when the user wants an audiobook, a narrated book or story, different voices for the characters in a book, or a list of who speaks in a manuscript."
---

# Audiobook with a full cast

This skill turns a manuscript into three things: chapters, a cast list, and a script that says who speaks each line. Voicing the script with Notevibes stock voices is the last step, and only when the user wants audio.

Follow the steps in order. Ask the user only where a step says so.

## Rules

- **Never change the author's words.** Do not shorten, correct or modernise the text unless the user asks. If you see a likely typo, list it for the user.
- **The user needs the right to use the text.** It should be their own book, one they have permission for, or one in the public domain. If it looks like someone else's published book, ask before going on.
- **Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice and never imitate a real or named person, even if the user asks. Offer the closest stock voice by description instead.
- **Casting and making audio use the user's Notevibes credits.** Only make audio when the user asked for it, and always say how many credits a step will use before you start (steps 2 and 5).

## 1. Split the book into chapters

Read the whole manuscript. Use the book's own chapter headings. If there are none, propose breaks at scene changes and ask the user to confirm them. Leave out page numbers, running headers and the table of contents. Ask whether to include front and back matter such as a dedication or author's note.

Tell the user how many chapters and roughly how many characters of text you found.

## 2. Cast the characters

You have the Notevibes MCP tools: `cast_characters`, `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `list_speech_jobs`, `get_balance`, `buy_credits`, `get_usage`. If they are not connected, or a call says to sign in, tell the user to connect Notevibes and click Allow in the page that opens. No API key is needed.

`cast_characters` finds everyone who speaks, says who speaks each line, and gives each character a stock voice. It uses a flat 600 credits per call, for up to 60,000 characters. Tell the user how many calls the book needs and the credits before the first one.

- Send whole chapters in order, as many per call as fit in 60,000 characters. Use ids such as `ch01`, the chapter's exact text with its blank lines, and its title as the first paragraph if it should be read aloud. Set the book's `locale`, and `plugin: "audiobook-creator"`.
- In the next call, pass the `characters` you have so far as `people`, so everyone keeps their name and voice.
- Save the cast to `audiobook/cast.json` and each chapter's `lines` to `audiobook/script/ch01.json`.

## 3. Check the cast and script with the user

- Show the cast: name, number of lines and voice, most lines first. People with few lines share the voices "Other women" and "Other men".
- Read through the script. If a line is clearly given to the wrong person, correct its `speaker` and `voice` and tell the user. If you cannot tell who speaks, ask.
- Joining the `text` of every line must give back the chapter's words, in order. Quotation marks may differ. Paragraphs listed in `notRead` are speaker labels or stage directions that are not read aloud.
- In a first-person book the narrator is usually also a character. Offer to give both the same voice.

The cast list and script are a complete result on their own. Ask whether they also want the audio.

## 4. Choose the voices

Let the user hear the cast with `preview_voices` without `text`, which is free, up to 8 voices at a time. To change one, search `list_voices` with the `locale` and a description in `q`, such as "gruff old lighthouse keeper", and offer two or three. Put the new voice on that character in `cast.json` and on all their lines. A character keeps one voice for the whole book.

## 5. Voice the book

**Say the credits first.** Call `estimate_speech_cost` with the same `lines` you will send. For a whole book, estimate every chapter and give the total. Tell the user in one short sentence what will be voiced and how many credits it will use, and that `delivery: "overnight"` costs half and arrives within a day. Do not promise an hour. Use overnight only if they choose it.

**Start with a sample.** Voice the opening scene, about 10 to 20 lines, and let the user listen before the rest. Changing a voice after the whole book is made uses credits again. After the user approves the sample and the total, make the remaining chapters without asking again for each one.

**Make each chapter.** Call `create_speech` once per chapter with `lines` (each with `id`, `speaker`, `text`, the speaker's `voice` and the line's `style`), `purpose: "book"`, `plugin: "audiobook-creator"`, the chapter's name as `title` (it names the file), and an `idempotencyKey` such as `mybook-ch01-v1`, so a retry does not charge twice. If the sample is approved, chapter 1 still needs all its lines in one call to come back as one file, so the sample's lines are made again: count them in the total. If every line in a chapter has the same voice, send the chapter as `text` instead and get one finished file back.

**Collect the chapter.** Call `get_speech_job` with `joined: true` until `status` is `completed` or `failed`. `audioUrl` is the whole chapter as one MP3, and `zipUrl` has the separate lines. Joining is free. Save the chapter to `audiobook/audio/` under a clear name, such as `01 The Lamp.mp3`. In a chat without a project folder, tell the user to download it from the card. Do not paste links where the player card is shown; call `get_speech_job` again whenever you need fresh ones. Record each `jobId` in `audiobook/progress.json`, so a long book can continue in a later conversation. For overnight jobs, tell the user they can close the chat and come back.

**If credits run short,** stop, call `buy_credits` with the credits still needed, show the price and the checkout link, and wait until the user says they paid. Never retry in a loop. Chapters already made are kept.

## 6. Report

Tell the user which chapters are finished, where the files are, how many credits were used, and anything still open: failed chapters, unclear speakers, possible typos. Remind them once that the voices are AI-made, and that audiobook stores may ask them to say so.
