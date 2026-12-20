# Notevibes agent plugins

Plugins that let AI coding agents use [Notevibes](https://notevibes.com) text-to-speech on their own.

## game-voice

Voice a whole game from your coding agent. One install gives the agent:

- **The Notevibes MCP server** (`https://notevibes.com/api/mcp`): list voices with samples, estimate the cost, make speech, follow jobs, read your balance and usage.
- **The `voice-a-game` skill**: find the dialogue in your project, cast one voice per character, add acting tags like `[sighs]` and `[whispers]`, check the cost with you first, then save one MP3 per line (named by the line id) into your assets folder.

You need a Notevibes API key: sign in at [notevibes.com/developer](https://notevibes.com/developer) and create a write key. The free plan works.

### Claude Code

```
/plugin marketplace add notevibes/agent-plugins
/plugin install game-voice@notevibes
```

Claude Code asks for your API key when you install the plugin and keeps it in its credential store. To change it later, run `/plugin configure game-voice@notevibes`.

From a terminal instead (then set the key with `/plugin configure game-voice@notevibes` inside Claude Code, so it never lands in your shell history):

```
claude plugin marketplace add notevibes/agent-plugins
claude plugin install game-voice@notevibes
```

### Codex

Set your key in your shell profile, then add the marketplace and install **game-voice** from the plugin browser:

```
export NOTEVIBES_API_KEY=nvb_your_api_key
codex plugin marketplace add notevibes/agent-plugins
```

Then run `/plugins` inside Codex, install **game-voice**, and start a new session.

### Then ask your agent

- "Find a gruff, tired old guard voice and a sharp young thief voice on Notevibes. Play me the samples."
- "Voice every line in dialogue/act1.json. Each character keeps one voice. Save the files in assets/voice/act1."
- "Before you start, tell me what it will cost."

### Other agents

Any agent that supports remote MCP servers over HTTP can connect to `https://notevibes.com/api/mcp` with the header `Authorization: Bearer <your API key>`. See the [API docs](https://notevibes.com/developer/docs/tts#mcp).

## Pricing and rights

Speech uses Notevibes credits per character, the same credits as the Studio. Overnight delivery costs half. Every paid plan includes commercial rights.

[Privacy policy](https://notevibes.com/privacy)
