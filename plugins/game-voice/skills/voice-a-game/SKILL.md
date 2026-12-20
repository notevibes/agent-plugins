---
name: voice-a-game
description: "Voice a game's dialogue with Notevibes text-to-speech. Use when the user wants voice acting, NPC voices, narration or spoken dialogue for a game: find the lines in the project, cast a voice per character, add acting tags, check the cost, then save one audio file per line into the game's assets."
---

# Voice a game with Notevibes

You have the Notevibes MCP tools: `list_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `list_speech_jobs`, `get_balance`, `get_usage`. Follow these steps in order. Ask the user only where a step says so.

If the tools are not connected yet, or a call says to sign in, tell the user to sign in to Notevibes in the browser: the agent opens the sign-in page on first use, and they click Allow. No API key is needed.

## 1. Find the lines

Look through the project for spoken dialogue: dialogue JSON/YAML/CSV files, Ink or Yarn scripts, localization tables, cutscene scripts, or strings in code. Build one list of lines, each with:

- `id`: stable and file-safe, such as `guard_01` or `act1_mira_03`. If the game already has line ids, use them as they are. The id becomes the file name, so the game can load it.
- `character`: who says it.
- `text`: exactly what is said, without stage directions that should not be read aloud.

Tell the user how many lines and characters you found, and where. If the dialogue is spread over many files, ask which scene or act to start with.

## 2. Cast one voice per character

For each character, call `list_voices` with `q` describing the character (for example "gruff tired old man, guard") and `language` or `locale` for the game's language. Pick two or three candidates per main character and give the user their `sampleUrl` links to listen to. Let the user choose. Minor characters can take your pick.

Save the cast in the project (for example `assets/voice/cast.json`: character → voice id, plus the style you chose) so later runs reuse the same voices. Each character keeps one voice for the whole game.

## 3. Add acting

Natural voices (catalog ids with `Chirp3-HD`, library `lib:…` and cloned `clone:…` voices) perform inline bracket tags:

- Sounds and pauses anywhere: `[laughs]`, `[sighs]`, `[short pause]`, `[long pause]`.
- A mood at the very start of a line: `[whispers]`, `[tense]`. A mood tag later in the line is dropped.
- `[pronounce Nguyen as win]` for names the voice gets wrong.

Use tags where the scene calls for them, not on every line. Put a short `style` per character or per line for the overall delivery ("weary, low, slow"). Do not change the words of the script unless the user asks.

## 4. Check the cost first

Call `estimate_speech_cost` with the same `lines` you will send, and `get_balance`. Tell the user the credits it will take, their balance, and any `warnings` (tags that will not be performed). Wait for the user to say go. If the balance is short (`sufficient` is false), show the cost, the balance and the `topUpUrl` link, and wait until the user has topped up. Never retry in a loop. If the batch is large and not urgent, offer `delivery: "overnight"`: it costs half and arrives within a day (Chirp3-HD catalog and library voices only). Do not promise a time for overnight jobs.

## 5. Make the audio

Call `create_speech` with `lines`: one entry per line with `id`, `text`, `voice` and `style`. Send one request per scene or act, and give each request an `idempotencyKey` (for example `act1-v1`) so a retry does not charge twice.

Poll `get_speech_job` until `status` is `completed` or `failed`. When it is completed, download `result.zipUrl` right away (the link lasts one hour; call `get_speech_job` again for a fresh one) and unzip it into the folder the user wants. If they did not say, use `assets/voice/<scene>/`. The ZIP holds one MP3 per line named by its id, plus `index.json` listing every file. Keep `index.json`.

## 6. Hook it up and report

If the game's dialogue data has a field for an audio path, fill it with the new files. Otherwise tell the user where the files are and how they map to the line ids. Report what was voiced, where the files are and what it cost.

## Changing lines later

When the user edits lines or wants another take, voice only the lines that changed, with the same voice from the cast file and the same ids, so the new files replace the old ones.
