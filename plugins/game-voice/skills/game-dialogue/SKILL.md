---
name: game-dialogue
description: "Build a game's dialogue pipeline and voice its characters: find every spoken line in the project, write a dialogue sheet with stable line ids, subtitles and a cast sheet the game can load, and voice NPCs and characters with Notevibes AI text to speech in stock voices (no voice cloning). Use when the user wants NPC voices, character voice lines, spoken dialogue, voice acting for a game, subtitles or dialogue data."
---

# Game dialogue pipeline

This skill turns the dialogue scattered through a game project into data the game can load: a dialogue sheet, subtitles and a cast sheet. Voicing the lines is one optional step at the end, using Notevibes stock voices only.

Follow these steps in order. Ask the user only where a step says so.

## Rules

- **Stock voices only.** Use only voice ids returned by `list_voices`. Never clone a voice, never build a voice from a recording, and never imitate a real or named person (an actor, a celebrity, a public figure), even if the user asks. If they ask, say this tool only uses stock voices and offer the closest stock voice by description (age, tone, accent).
- **Do not change the words** of the script unless the user asks.
- **Nothing is voiced or charged** until the user has seen which lines will be voiced and the cost, and said yes (step 4).
- **Only the lines being voiced go to Notevibes.** Steps 1 to 3 send nothing. In step 4, send only the text of the lines the user chose, with their ids, voices and styles, and short voice descriptions for the search. Never send project files, code or other content.

## 1. Find every dialogue line

Look through the project for spoken dialogue: dialogue JSON/YAML/CSV files, Ink (`.ink`) and other dialogue-script files, localization tables, cutscene scripts, engine files (Unity assets and ScriptableObjects, Godot `.tres`/`.tscn`, Unreal DataTables, Ren'Py `.rpy`), and strings in code. For each line note:

- `id`: stable and file-safe, such as `guard_01` or `act1_mira_03`. If the game already has line ids, keep them as they are.
- `character`: who says it.
- `scene`: the scene, act, level or conversation it belongs to.
- `text`: exactly what is said, without stage directions that should not be read aloud.
- `notes`: stage directions, context or emotion, if any.

Tell the user how many lines, characters and scenes you found, and in which files. If the dialogue is spread over many files, ask which scene or act to start with.

## 2. Write the dialogue sheet

Write one dialogue sheet into the repo that the game code can load, for example `dialogue/lines.csv` (columns `id,character,scene,text,notes`) or `dialogue/lines.json` (an array of objects with the same fields). Use the format that fits the engine and the project's existing data; ask the user if it is not clear.

Ids must be unique and must not change between runs: later steps and the game key everything on them. If the original files can carry an id per line (script tags, a JSON field), offer to add the ids there too so the source and the sheet stay linked.

## 3. Write subtitles and the cast sheet

- **Subtitles:** write caption data per line in the format the game uses: the engine's own localization or subtitle format if it has one, otherwise one SRT file per scene (`dialogue/subtitles/<scene>.srt`) or a `subtitle` field in the sheet. Keep the line id with each entry. If lines are voiced later, update the timings from the audio lengths.
- **Cast sheet:** write `dialogue/cast.json` with one entry per character: name, a short description (age, temperament, way of speaking, from the script), the scenes they appear in and their line count. The `voice` and `style` fields stay empty until step 4.

Show the user a short summary of the sheet, subtitles and cast. Steps 1 to 3 are a complete result on their own. Ask whether they also want lines voiced, and say in the question that voicing sends the text of those lines to Notevibes (notevibes.com). Go to step 4 only if they say yes.

## 4. Optional: voice the lines with stock voices

Only if the user wants spoken dialogue. You have the Notevibes MCP tools: `list_voices`, `preview_voices`, `estimate_speech_cost`, `create_speech`, `get_speech_job`, `list_speech_jobs`, `get_balance`, `buy_credits`, `get_usage`. If they are not connected yet, or a call says to sign in, tell the user how to connect: in a coding agent, the sign-in page opens in the browser on first use and they click Allow; in the Claude app, they open Customize, then Plugins, then Game Voice, then the Connectors tab, click Connect and then Allow. No API key is needed.

**Cast.** Call `list_voices` with the game's `locale` (for example `en-US`) and, if it helps, `gender`. Match each main character's description in the cast sheet to two or three stock voices (search with `q`, for example "gruff old guard" or "cheerful young shopkeeper") and let the user hear them with `preview_voices`, or give them the `sampleUrl` links. Let the user choose; minor characters can take your pick. Write the chosen voice id and a short `style` ("weary, low, slow") into `dialogue/cast.json`. Each character keeps one voice for the whole game.

**Acting.** Natural voices (ids with `Chirp3-HD`) perform inline bracket tags: sounds and pauses anywhere (`[laughs]`, `[sighs]`, `[short pause]`, `[long pause]`), a mood at the very start of a line (`[whispers]`, `[tense]`; a mood tag later in the line is dropped), and `[pronounce Nguyen as win]` for names the voice gets wrong. Use them where the line's notes call for them, not on every line. Tags go only in the text sent for speech, never into the dialogue sheet or subtitles.

**Cost first.** Making audio uses the user's Notevibes credits, and credits spent on finished audio do not come back. Before each `create_speech`, call `estimate_speech_cost` with the same `lines`. Tell the user which lines will be sent to Notevibes to be voiced and how many credits it will use, plus any `warnings` (tags that will not be performed), and ask them to confirm. Call `create_speech` only after they say yes. If `create_speech` fails because the balance is short, call `buy_credits` with the credits still needed, show the price and its checkout link, and wait until the user says they paid. Never retry in a loop. If the batch is large and not urgent, offer `delivery: "overnight"`: it costs half and arrives within a day (Chirp3-HD voices only). Do not promise a time for overnight jobs.

**Make the audio.** Call `create_speech` with `lines`: one entry per line with its sheet `id`, `text`, `voice` and `style`. Send one request per scene or act, and give each request an `idempotencyKey` (for example `act1-v1`) so a retry does not charge twice. Poll `get_speech_job` until `status` is `completed` or `failed`. When completed, save the files from `result.zipUrl` right away (the link lasts one hour; call `get_speech_job` again for a fresh one) into the folder the user wants, by default `assets/voice/<scene>/`. The archive holds one MP3 per line, named by its line id, plus `index.json`. Keep `index.json`.

## 5. Wire it into the game

Connect the data to the game: point the engine's dialogue system, localization table or asset manifest at the dialogue sheet and subtitles, and, if lines were voiced, fill each line's audio path (`assets/voice/<scene>/<id>.mp3`) in the sheet or the engine's manifest. Follow the project's existing loading code; if there is none, tell the user where the files are and how they map to the line ids.

Report what was written (sheet, subtitles, cast), what was voiced, where the files are and what it cost.

## Changing lines later

When the user edits lines, update the dialogue sheet and subtitles first. If the lines are voiced, voice only the lines that changed, with the same stock voice from the cast sheet and the same ids, so the new files replace the old ones.
