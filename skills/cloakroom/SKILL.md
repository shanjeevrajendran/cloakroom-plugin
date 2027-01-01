---
name: cloakroom
description: Explains Cloakroom and answers how-to questions about it, such as masking and placeholders, cloakroom give, cloakroom exposure and the dashboard. Use when the user asks about Cloakroom. Explains only; it runs and installs nothing.
---

# About Cloakroom

Answer the user's question from the notes below. Run nothing and install nothing: show the command and let the user
type it. If the notes don't cover the question, say so and point to https://cloakroom.sh.

If Cloakroom is not set up yet and the user wants it, tell them to type `/cloakroom:setup`. Only they can start it.

## What it does

Cloakroom masks API keys, passwords and personal data on the user's machine before the AI coding agent sees them, and
puts the real values back in the files and commands the agent writes. It works with Claude Code, Codex, Gemini CLI and
Cursor. It is free and open source.

## Masking

- Cloakroom runs as hooks: checks that run before and after each tool call.
- Pattern rules and a small local detection model find secrets and personal data. Each value is swapped for a
  placeholder such as `PII_SECRET_1`, which stays the same for the session.
- The pairs are kept in an encrypted vault on the user's machine, with its key in the system's key store.
- In writes and commands, placeholders get their real values back just before they run.
- A message the user types can't be masked. It pauses once for a recognised high-risk secret (a live key or token in a
  known format, a private key, a password inside a link), a card number or a US social security number. Sending the same
  message again within 10 minutes lets it go.
- Passwords in ordinary words, email addresses, phone numbers and home addresses the user types go through. To stop on
  everything private, put `"strict_prompts": true` in `~/.cloakroom/config.json`.
- Files attached with `@` in Claude Code are read through Claude's own tool, so they are masked (Claude Code 2.1.299 or
  later).
- If Cloakroom can't check something, it holds it instead of letting it through.
- Cloakroom itself sends none of the user's data anywhere. Its only network use is downloading the package and, once, the
  model.

## What Claude sends out

Cloakroom also checks Claude's searches, messages, connector calls and the web addresses it opens.

- A key, a card number or a US social security number that a fixed rule recognises is refused every time.
- Other private data a rule finds, such as an email address, a value seen earlier in the session, and anything on the
  user's always-mask list wait for the user's yes.
- What only the detection model suspects goes out without a question, and Cloakroom's log notes it without the value. That
  can be a real name, home address, phone number, account number or unusual password. In a web address that Claude opens,
  such a guess still stops the call.
- To be sure a certain word never goes out without a yes, the user puts it on their always-mask list.

## Commands the user can type

- `cloakroom doctor`: health check. Every line should say ok.
- `cloakroom give NAME`: for when the agent needs a key, such as a database password. Don't paste the key into a
  prompt; this asks for it in a hidden prompt and gives a placeholder to paste.
- `cloakroom exposure`: lists the keys and passwords coding agents saw, so the user knows what to replace. It shows
  hints only, never the key. With `--personal` it also finds personal data typed in old chats with Claude Code, Codex,
  Cursor or Gemini CLI.
- `cloakroom dashboard`: alerts in the browser. When something harmless was masked, mark it once there and a rule
  stops it next time.
- `cloakroom check FILE`, `cloakroom explain FILE`, `cloakroom mask FILE`: preview what would be masked, and why.
- `cloakroom scan`: the commands that a repository's agent and editor config would run.
- `cloakroom allow`: lets one held command run once. It works only in the user's own terminal, never in the agent's
  shell.
- `cloakroom update`: updates the program and sets up the hooks again.

All commands: https://cloakroom.sh/commands. Settings: https://cloakroom.sh/settings.

## Limits

- It is not a sandbox. It stops accidental leaks and contains prompt injection, but does not prevent it.
- Not everything has a hook, for example Cursor's Tab completion and the vendors' own server-side web search.
- It is not a filter for what the user types: see "Masking".
- Private data that no fixed rule recognises can go out in a search or a message: see "What Claude sends out".
- `CLAUDE.md` and other instruction files that Claude Code loads by itself are warned about, not masked.

Every gap, with the reason: https://github.com/shanjeevrajendran/cloakroom/blob/main/docs-LIMITS.md
