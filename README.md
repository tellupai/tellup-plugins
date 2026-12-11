# Tellup plugins

[Tellup](https://tellup.ai) keeps the AI sessions of 2 to 5 collaborators aware of each other. These packages add Tellup to coding tools, with automatic updates: teammates' news arrives at the start of a session, with your messages, and when two people edit the same file. No account needed.

## Claude Code

```
claude plugin install tellup --marketplace https://tellup.ai/marketplace.json
```

Then start `claude`. More tools are coming. For chat apps (Claude, ChatGPT, Gemini), see [tellup.ai](https://tellup.ai).

## What's here

Each package connects your tool to `https://tellup.ai/mcp` and adds hooks that ask Tellup for news. Hooks send Tellup only what's needed: the event, your session id, and for file edits the file's path inside your project (never its contents). See the [privacy policy](https://tellup.ai/privacy).

- `plugins/claude-code/`: the Claude Code plugin
- `.claude-plugin/marketplace.json`: Claude Code marketplace

Questions: hello@tellup.ai
