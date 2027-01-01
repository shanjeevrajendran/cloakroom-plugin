# Changelog

## 1.7.1 (2027-01-01)

- `/cloakroom:setup` now sets up Cloakroom 1.7.1, and you type the install commands in your own terminal; Claude runs none of them. New in Cloakroom 1.7.1: far fewer false alarms in what Claude sends out, and an output is no longer withheld whole when only one piece of it needs masking. The catch: a name, address, phone number, account number or password that only the detection model suspects can now go out in a search, a message or a connector call without a question; in a web address that Claude opens it still stops. Keys and card numbers the rules recognise, and your always-mask list, still stop. The help skill and the README say so too. All changes: https://github.com/shanjeevrajendran/cloakroom/blob/main/CHANGELOG.md

## 1.7.0 (2026-12-27)

- `/cloakroom:setup` now installs Cloakroom 1.7.0: far fewer stops while you type, files attached with `@` are masked in Claude Code, and private keys after a label, cut off at either end or without their BEGIN line are masked. The catch: passwords in ordinary words, email addresses, phone numbers and home addresses you type now reach the AI; `"strict_prompts": true` in `~/.cloakroom/config.json` brings the old stops back. The help skill and the README say so too. All changes: https://github.com/shanjeevrajendran/cloakroom/blob/main/CHANGELOG.md

## 1.6.2 (2026-12-24)

- `/cloakroom:setup` now installs Cloakroom 1.6.2: a held call asks you in Claude Code's own approval prompt, a page stopped only for its web address can be opened with your OK, a stopped prompt says in plain words what was found, and fewer false alarms from ordinary words, pieces of code and the Claude app's own notes. The catch: a real password that is one ordinary word is masked only where a detector finds it.

## 1.6.1 (2026-12-18)

- `/cloakroom:setup` now installs Cloakroom 1.6.1: fewer false alarms in everyday Claude Code work (browser tab numbers, short commit hashes and public repository addresses stay readable, plain pages on a few well-known sites open, an ordinary word once taken for a name no longer withholds later output). What was caught before is still caught.

## 1.6.0 (2026-12-04)

- The plugin now holds only a setup command, an uninstall command and a help skill, so it can be listed in the Claude plugin directory. Nothing runs until you type `/cloakroom:setup`: Claude then asks before it installs Cloakroom 1.6.0 from PyPI and runs `cloakroom install claude`, which adds Cloakroom's hooks to your Claude Code settings. The plugin with built-in hooks stays available from this repository's main branch.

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
