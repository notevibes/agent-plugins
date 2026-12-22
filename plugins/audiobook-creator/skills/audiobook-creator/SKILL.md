---
name: audiobook-creator
description: "Prepare a book or manuscript for audiobook production: split it into chapters, find the narrator and every speaking character, write a cast list, a script that says who speaks each line, a pronunciation guide and a production book a human narrator or studio can record from. Can also read the finished script aloud in Notevibes stock AI voices (no voice cloning) if the user asks. Use when the user wants to make or plan an audiobook, prepare a manuscript for narration, or find out who speaks in a book."
---

# Prepare a book for audiobook production

This skill turns a manuscript into a production book: chapters, a cast list, a script that says who speaks each line, a pronunciation guide and running times. A human narrator, a studio or an AI voice can record from it. The production book is a complete result. Reading it aloud with Notevibes stock AI voices is optional and comes last (step 6).

Follow the steps in order. Ask the user only where a step says so.

## Rules

- **Never change the author's words.** Do not shorten, correct or modernise the text unless the user asks. If you see a likely typo, list it for the user.
- **The user needs the right to use the text.** It should be their own book, one they have permission for, or one in the public domain. If it looks like someone else's published book, ask before going on.
- **Say what uses credits.** Steps 1, 4 and 5 use none. Casting (step 2) and audio (step 6) use the user's Notevibes credits: say how many before you start, and make audio only when the user asked for it.
- **Be open about AI voices.** If the user wants audio, say that the voices are AI-made.

## 1. Split the book into chapters

Read the whole manuscript. Use the book's own chapter headings. If there are none, propose breaks at scene changes and ask the user to confirm them. Leave out page numbers, running headers and the table of contents. Ask whether to include front and back matter such as a dedication or author's note.

Tell the user how many chapters and roughly how many characters of text you found.

**Then ask who should read it**, unless they already said:

- **One narrator** reads the whole book. Suggest this first for non-fiction and for books where people rarely speak. Skip steps 2 and 3.
- **A full cast**: the narrator, plus a voice for each character. Suggest this first when characters speak in at least 3 paragraphs and in about 15% of all paragraphs or more.

## 2. Cast the characters

You have the Notevibes MCP tools: `cast_characters`, `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `list_speech_jobs`, `get_balance`, `buy_credits`, `get_usage`. If they are not connected, or a call says to sign in, tell the user to connect Notevibes and click Allow in the page that opens. No API key is needed.

`cast_characters` finds everyone who speaks, says who speaks each line, and gives each character a stock voice. It uses a flat 600 credits per call, for up to 60,000 characters. Tell the user how many calls the book needs and the credits before the first one.

- **Choose the narrator first.** The narrator reads most of the book, so do not leave this to the tool. Search `list_voices` with the `locale` and a description that fits the book's mood in `q`, such as "calm, warm storyteller", pick the best match and pass its id as `narratorVoice`. A search can also return other accents: check each voice's `locale` and keep to the book's own unless the user wants another. Adding `bestFor: "audiobook"` helps. Use the user's choice if they named one.
- Send whole chapters in order, as many per call as fit in 60,000 characters. Use ids such as `ch01`, the chapter's exact text with its blank lines, and its title as the first paragraph if it should be read aloud. Set the book's `locale`, and `plugin: "audiobook-creator"`.
- In the next call, pass the `characters` you have so far as `people`, so everyone keeps their name and voice.
- Save the cast to `audiobook/cast.json` and each chapter's `lines` to `audiobook/script/ch01.json`.

## 3. Check the cast and script with the user

**Show the cast and stop. Make no audio yet.** The user has to see who is in the book and how each one will sound before you go on, even if they asked for the finished audiobook at the start. Go straight on only if they told you to skip this check.

- Show a table with the character, their number of lines, and the voice: its name (`voiceName`) and how it sounds (`sounds`), in the user's language, for example "Geoffrey: gruff older British man". If the cast has no `sounds`, look the voice up with `list_voices`. Add a short `quote` of theirs if it helps. Do not show voice ids. Most lines first. People with few lines share the voices "Other women" and "Other men".
- Read through the script. If a line is clearly given to the wrong person, correct its `speaker` and `voice` and tell the user. If you cannot tell who speaks, ask.
- Joining the `text` of every line must give back the chapter's words, in order. Quotation marks may differ. Paragraphs listed in `notRead` are speaker labels or stage directions that are not read aloud.
- In a first-person book the narrator is usually also a character. Offer to give both the same voice.

**Agree on the voices.** In the same turn as the table, let the user hear the cast with `preview_voices` without `text`, which is free, up to 8 voices at a time. Then ask one question: are they happy with these voices, or should any change? Wait for the answer. To change one, search `list_voices` with the `locale` and a description in `q`, such as "gruff old lighthouse keeper", and offer two or three by name and sound. Put the new voice on that character in `cast.json` and on all their lines. A character keeps one voice for the whole book.

If the user plans a human recording, the voices are only a guide to how each character should sound: skip the listening and ask only whether the cast is right.

## 4. Write the pronunciation guide

List what a reader could get wrong: names of people and places, invented words, foreign phrases, abbreviations, and numbers or dates with more than one reading. For each, give the chapter where it first appears and a simple respelling, such as "Siobhan: shi-VAWN". Mark the ones you are unsure of and ask the user about those only. Save it to `audiobook/pronunciation.md`.

## 5. Put together the production book

Write `audiobook/production-book.md`, or give it in the chat when there is no project folder:

- the title, author, and number of chapters
- the cast: each character, who they are in one line, how they should sound, number of lines, and an example line
- a chapter table: title, words, estimated running time (about 155 words a minute), and who speaks in it
- the pronunciation guide
- open questions: likely typos, unclear speakers, front and back matter to include or leave out

Then the script, chapter by chapter, with the speaker's name before each line, in the author's own words.

Give the user the production book and a short summary. If they asked only for preparation, stop here. If they want it read aloud, or asked for finished audio at the start, go to step 6.

## 6. Optional: read it aloud in stock AI voices

**Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice and never imitate a real or named person, even if the user asks. Offer the closest stock voice by description instead.

**Agree on the voices first.** For one narrator, search `list_voices` with the book's `locale` and `bestFor: "audiobook"`, offer two or three by name and how they sound, and let the user hear them with `preview_voices`. For a cast, the user agrees to the voices in step 3. Make no audio before that.

**Say the credits first.** Call `estimate_speech_cost` with the same `lines` you will send. For a whole book, estimate every chapter and give the total. Tell the user in one short sentence what will be voiced and how many credits it will use, and that `delivery: "overnight"` costs half and arrives within a day. Do not promise an hour. Use overnight only if they choose it.

**Start with a sample.** Voice the opening scene, about 10 to 20 lines, and let the user listen before the rest. Changing a voice after the whole book is made uses credits again. After the user approves the sample and the total, make the remaining chapters without asking again for each one.

**Make each chapter.** Call `create_speech` once per chapter with `lines` (each with `id`, `speaker`, `text`, the speaker's `voice` and the line's `style`), `purpose: "book"`, `plugin: "audiobook-creator"`, the chapter's name as `title` (it names the file), and an `idempotencyKey` such as `mybook-ch01-v1`, so a retry does not charge twice. If the sample is approved, chapter 1 still needs all its lines in one call to come back as one file, so the sample's lines are made again: count them in the total. If every line in a chapter has the same voice, send the chapter as `text` instead and get one finished file back.

**Collect the chapter.** Call `get_speech_job` with `joined: true` until `status` is `completed` or `failed`. `audioUrl` is the whole chapter as one MP3, and `zipUrl` has the separate lines. Joining is free. Save the chapter to `audiobook/audio/` under a clear name, such as `01 The Lamp.mp3`. In a chat without a project folder, tell the user to download it from the card. Do not paste links where the player card is shown; call `get_speech_job` again whenever you need fresh ones. Record each `jobId` in `audiobook/progress.json`, so a long book can continue in a later conversation. For overnight jobs, tell the user they can close the chat and come back.

**If credits run short,** stop, call `buy_credits` with the credits still needed, show the price and the checkout link, and wait until the user says they paid. Never retry in a loop. Chapters already made are kept.

When the audio is done, tell the user which chapters are finished, where the files are, how many credits were used, and anything still open. Remind them once that the voices are AI-made, and that audiobook stores may ask them to say so.
