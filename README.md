# Notevibes agent plugins

Plugins that let AI coding agents use [Notevibes](https://notevibes.com) text-to-speech on their own.

## game-voice

Voice a whole game from your coding agent. One install gives the agent:

- **The Notevibes MCP server** (`https://notevibes.com/api/mcp`): list voices with samples, estimate the cost, make speech, follow jobs, read your balance and usage.
- **The `voice-a-game` skill**: find the dialogue in your project, cast one voice per character, add acting tags like `[sighs]` and `[whispers]`, check the cost with you first, then save one MP3 per line (named by the line id) into your assets folder.

No API key needed: you sign in to Notevibes in the browser and click Allow. New accounts start with free credits.

### Claude Code

```
/plugin marketplace add notevibes/agent-plugins
/plugin install game-voice@notevibes
```

Claude Code opens the Notevibes sign-in in your browser the first time the agent uses it. To sign in yourself, run `/mcp`, pick **notevibes**, then **Authenticate**.

From a terminal instead:

```
claude plugin marketplace add notevibes/agent-plugins
claude plugin install game-voice@notevibes
```

### Codex

Add the marketplace, then run `/plugins` inside Codex and install **game-voice**:

```
codex plugin marketplace add notevibes/agent-plugins
```

Then sign in once, and start a new session:

```
codex mcp login notevibes
```

### claude.ai and ChatGPT

Add a custom connector with the URL `https://notevibes.com/api/mcp`, then sign in and click Allow.

### Then ask your agent

- "Find a gruff, tired old guard voice and a sharp young thief voice on Notevibes. Play me the samples."
- "Voice every line in dialogue/act1.json. Each character keeps one voice. Save the files in assets/voice/act1."
- "Before you start, tell me what it will cost."

If your balance runs short, the agent shows you the cost, your balance and a link to buy credits, then waits.

### Other agents and scripts

Any agent that supports remote MCP servers over HTTP with OAuth can connect to `https://notevibes.com/api/mcp` and sign in the same way. API keys still work for scripts and agents without OAuth: create one at [notevibes.com/developer](https://notevibes.com/developer) and send the header `Authorization: Bearer <your API key>`. See the [API docs](https://notevibes.com/developer/docs/tts#mcp).

## Pricing and rights

Speech uses Notevibes credits per character, the same credits as the Studio. Overnight delivery costs half. Every paid plan includes commercial rights.

[Privacy policy](https://notevibes.com/privacy)
