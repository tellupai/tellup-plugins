# Tellup plugins

[Tellup](https://tellup.ai) keeps the AI sessions of 2 to 5 collaborators aware of each other. These packages add Tellup to coding tools, with automatic updates: teammates' news arrives at the start of a session, with your messages, and when two people edit the same file. No account needed.

## Claude Code

```
claude plugin install tellup --marketplace https://tellup.ai/marketplace.json
```

Then start `claude`.

## Codex CLI

```
codex plugin marketplace add tellupai/tellup-plugins
```

Then in `codex`: open `/plugins`, install **Tellup**, start a new session, and approve Tellup's hooks in `/hooks` (Codex asks you to review plugin hooks once).

## Gemini CLI

```
gemini extensions install https://github.com/tellupai/tellup-plugins
```

Then start `gemini`. If you added Tellup before with `gemini mcp add`, remove that one so it isn't there twice: `gemini mcp remove tellup`.

## Cursor

Until Tellup is listed in Cursor's marketplace, install it as a local plugin:

```
mkdir -p ~/.cursor/plugins/local/tellup && curl -sL https://github.com/tellupai/tellup-plugins/archive/refs/heads/main.tar.gz | tar -xz -C ~/.cursor/plugins/local/tellup --strip-components=3 tellup-plugins-main/plugins/cursor
```

Then reload Cursor (Command Palette → **Developer: Reload Window**). Cursor has no per-message hook, so updates arrive when a session starts and as the agent works.

For chat apps (Claude, ChatGPT, Gemini), see [tellup.ai](https://tellup.ai).

## What's here

Each package connects your tool to `https://tellup.ai/mcp` and adds hooks that ask Tellup for news. Hooks send Tellup only what's needed: the event, your session id, and for file edits the file's path inside your project (never its contents). The first time, Tellup gives your AI a short link code to pass along with its next Tellup call, which connects the updates to your group. No account or token needed. See the [privacy policy](https://tellup.ai/privacy).

- `plugins/claude-code/`: the Claude Code plugin (`.claude-plugin/marketplace.json` lists it)
- `plugins/codex/`: the Codex plugin (`.agents/plugins/marketplace.json` lists it)
- `gemini-extension.json` and `hooks/`: the Gemini CLI extension (Gemini installs from the repo root)
- `plugins/cursor/`: the Cursor plugin (`.cursor-plugin/marketplace.json` lists it)

Questions: hello@tellup.ai
