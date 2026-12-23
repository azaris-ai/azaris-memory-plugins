# Azaris Memory for Claude Code and Codex

Your coding agent starts each session knowing who you are and what you work on. What you tell it reaches your other AI apps.

You need an [Azaris Memory](https://memory.azaris.ai) account.

## Claude Code

```
claude plugin marketplace add azaris-ai/azaris-memory-plugins
claude plugin install azaris-memory@azaris
```

Start Claude Code, type `/mcp`, choose **azaris-memory** and **Authenticate**.

## Codex

```
codex plugin marketplace add azaris-ai/azaris-memory-plugins
codex plugin add azaris-memory@azaris
codex mcp login azaris-memory
```

Start Codex, type `/hooks`, and trust the two Azaris Memory hooks. Codex skips them until you do.

If you added Azaris Memory by hand before, remove that entry (`claude mcp remove azaris-memory` or `codex mcp remove azaris-memory`).

## What it sends

- **Every prompt you send** goes to Azaris Memory, including text you paste into it. The agent's replies, your files and command output are not sent.
- **Before anything is kept**, our server drops slash commands, code blocks and pastes the app marks as pasted, and removes text that looks like a password or key. That check can miss one, so don't type secrets into prompts. At most the first 2,000 characters of a prompt are kept.
- **Lasting facts are learned from the rest**: people, projects, decisions and preferences. Up to 150 prompts a day are kept.
- **If you turn off "Can save"** for the app at [memory.azaris.ai/apps](https://memory.azaris.ai/apps), prompts still reach our server so it can add your context, but none are kept.

You can read and delete what was kept at [memory.azaris.ai/activity](https://memory.azaris.ai/activity).

The plugin is a few settings files. It runs no code on your computer and stores no key.

## Turn it off

```
claude plugin disable azaris-memory@azaris
codex plugin remove azaris-memory@azaris
```

## Help

Email [support@azaris.ai](mailto:support@azaris.ai). How we handle your data: [azaris.ai/privacy](https://azaris.ai/privacy).
