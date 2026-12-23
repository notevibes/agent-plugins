# Notevibes agent plugins

Plugins that let AI coding agents use [Notevibes](https://notevibes.com) on their own.

## Folders

- `plugins/`: the Claude plugins.
- `openai/`: the ChatGPT and Codex plugins. They use the same Notevibes server through their own address, which never offers to sell credits in the chat.

## game-voice

A game dialogue pipeline for your coding agent. One install gives the agent:

- **The `game-dialogue` skill**: finds every spoken line in your project (scripts, JSON/YAML/CSV, Ink/Yarn, engine files), writes a dialogue sheet with stable line ids the game can load, subtitles per line and a cast sheet, then wires them into your assets. Optionally it voices the lines with Notevibes stock voices, one MP3 per line id, after showing you the cost.
- **The Notevibes MCP server** (`https://notevibes.com/api/mcp`), used for the optional speech step: list stock voices with samples, estimate the cost, make speech, follow jobs, read your balance and usage.

Speech uses stock voices only. There is no voice cloning, and the agent will not imitate real or named people.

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

- "Find all the dialogue in this project and build a dialogue sheet with line ids, subtitles and a cast sheet."
- "Voice act 1 with stock voices. Each character keeps one voice. Save the files in assets/voice/act1."
- "Before you voice anything, tell me what it will cost."

If your balance runs short, the agent tells you how many credits are missing, then waits.

### Other agents and scripts

Any agent that supports remote MCP servers over HTTP with OAuth can connect to `https://notevibes.com/api/mcp` and sign in the same way. API keys still work for scripts and agents without OAuth: create one at [notevibes.com/developer](https://notevibes.com/developer) and send the header `Authorization: Bearer <your API key>`. See the [API docs](https://notevibes.com/developer/docs/tts#mcp).

## Pricing and rights

Speech uses Notevibes credits per character, the same credits as the Studio. Overnight delivery costs half. Every paid plan includes commercial rights.

[Privacy policy](https://notevibes.com/privacy)
