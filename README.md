# Agent Memory

> This standalone project is archived. [Install HiveMind](https://github.com/Ameer-Jamal/HiveMind#one-command-install) for the maintained version.

![Agent Memory](docs/assets/overview.svg)

**Pick up where you left off, even when you switch coding assistants.**

You spent an hour getting the tests to pass in Claude Code. Tomorrow, Codex hits the same problem. Give both assistants a shared folder of Markdown notes and the next fix starts with a search.

## Get started

1. [Set up HiveMind](https://github.com/Ameer-Jamal/HiveMind#one-command-install) and restart your assistant.
2. Point your assistants at the same memory folder. You can use an existing Obsidian vault.
3. Open a new chat and try this.

> Search my notes for the last time the test database failed to start. Show me the fix and link to the note.

## Build your notebook

With saving enabled, ask your assistant to record a fix after you’ve tested it. Include the error, what worked and how you checked it. Leave out passwords and tokens.

You can open, edit or delete the notes in any text editor.

## Check your setup

Search from your terminal to check that HiveMind can read your notebook. An empty result is normal for a new folder.

```sh
hivemind memory search "test database"
```

[Choose a folder and set up the standalone app](docs/guide.md#get-started) · [Check your setup](docs/guide.md#verify-it-works)
