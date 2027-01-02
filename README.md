# FreeTrainer plugin for Claude

Write freediving training described in your own words as FreeTrainer (https://free-trainer.app/) routines. Claude reads FreeTrainer's routine format, checks the routine against the app's own rules, shows it to you with its expected time and safety notes, and saves it to your FreeTrainer account after you agree. The routine then shows up in the app and syncs to your watch.

Version 0.1.2.

## What's inside

- `.mcp.json`: FreeTrainer's MCP server (https://api.free-trainer.app/mcp). The first use asks you to sign in to FreeTrainer and allow the connection.
- `skills/freetrainer-routines/`: how routines are written with FreeTrainer's tools.

## Install

In Claude Code:

```
claude plugin marketplace add <this repository>
claude plugin install freetrainer@freetrainer
```

## Help

- The guide: https://free-trainer.app/guide/#ai-assistants
- Support: https://free-trainer.app/support/
- Privacy: https://free-trainer.app/privacy/#ai-assistants

This repository is published from FreeTrainer's own source by a script: changes made here by hand are replaced by the next release.
