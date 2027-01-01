# Changelog

## 1.7.2 (2027-01-01)

- Version 1.7.2: installs Cloakroom 1.7.2 (one word or file path misread as private is masked only where it was found, no longer everywhere it repeats; a folder after `PWD=` is no longer read as a password; a few product names are no longer masked as a person). The catch: a real password that is a common small word, or a plain path, stays readable where it stands again without its label. All changes: https://github.com/shanjeevrajendran/cloakroom/blob/main/CHANGELOG.md

## 1.7.1 (2027-01-01)

- Version 1.7.1: installs Cloakroom 1.7.1 (far fewer false alarms in what the agent sends; an output is no longer withheld whole when one piece of it can be masked; the short last line of a cut-off private key no longer stays readable after a file name or a line number). The catch: what only the local model takes for private data no longer stops a call that goes out, except in a web address that is opened, so a real name, home address, phone number, account number or password that no rule recognises can go out in a search, a message or a connector call. Keys and card numbers the rules recognise, and your always-mask list, still stop. All changes: https://github.com/shanjeevrajendran/cloakroom/blob/main/CHANGELOG.md

## 1.7.0 (2026-12-27)

- Version 1.7.0: installs Cloakroom 1.7.0 (far fewer stops while you type; files attached with `@` are masked in Claude Code; private keys after a label, cut off at either end or without their BEGIN line are masked, and no whole key is taken for an example by chance). The catch: passwords in ordinary words, email addresses, phone numbers and home addresses you type now reach the AI; `"strict_prompts": true` in `~/.cloakroom/config.json` brings the old stops back. Skips plugin 1.6.0 to 1.6.2; their changes are included. All changes: https://github.com/shanjeevrajendran/cloakroom/blob/main/CHANGELOG.md

## 1.5.0 (2026-11-27)

- Version 1.5.0: installs Cloakroom 1.5.0 (personal data at the end of long, dense output now gets the model check, faster on large files, a check too slow for the agent is withheld instead of passed). Skips plugin 1.4.0; Cloakroom 1.4.0's changes are included (no more Keychain prompt naming "python" on macOS, `cloakroom exposure --personal` reads Codex, Cursor and Gemini CLI chats).

## 1.3.0 (2026-11-01)

- Version 1.3.0: installs Cloakroom 1.3.0 (an agent can't approve its own held call, switch Cloakroom off or plant a hook or MCP server; `cloakroom exposure --personal`).

## 1.2.0 (2026-11-01)

- Version 1.2.0: installs Cloakroom 1.2.0 (Cursor's editor checked, Codex signed in with ChatGPT through the proxy, fewer false alarms).

## 1.1.0 (2026-10-31)

- Version 1.1.0: installs Cloakroom 1.1.0 (more key types detected, passport numbers, commit messages keep placeholders, Cursor's command-line agent support in the `cloakroom` program).

## 1.0.0 (2026-10-30)

- Version 1.0.0: installs Cloakroom 1.0.0 (outgoing-data control and `cloakroom proxy`), and registers the `Stop`, `SessionEnd` and `PostToolUseFailure` events from 0.9.0.
- A small panel inside Claude Code (command `/cloakroom-panel`): shows that Cloakroom is on, this session's counts, and pause and resume buttons.
