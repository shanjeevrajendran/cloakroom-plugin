# Cloakroom plugin (setup and help)

Cloakroom masks API keys, passwords and personal data in files and command output on your machine before your AI coding
agent sees them, and puts the real values back in the files and commands the agent writes. It is not a filter for what
you type: a message pauses once for a recognised high-risk secret, a card number or a US social security number, and
other personal data you type goes through. Its docs, code and issues live at
https://github.com/shanjeevrajendran/cloakroom

## What this plugin does

It has two commands and one skill:

- `/cloakroom:setup` walks you through setting Cloakroom up. You type the commands; the plugin installs nothing itself.
- `/cloakroom:uninstall` walks you through removing it.
- The `cloakroom` skill answers questions about how Cloakroom works. It runs nothing.

What setup changes: the commands you type install the `cloakroom` package from PyPI and add Cloakroom's hooks to your
Claude Code settings, with one Claude Code setting (`CLAUDE_CODE_DISABLE_FILE_MENTIONS`) so that files you attach with
`@` are masked too. Installing this plugin alone masks nothing.

## Get started

You need Claude Code and [uv](https://docs.astral.sh/uv/getting-started/installation/).

1. Inside Claude Code, type `/cloakroom:setup` and run the commands it shows you in your own terminal.
2. Restart Claude Code (type `/exit`, then `claude`).

## Remove

Type `/cloakroom:uninstall` **before** you remove this plugin. Removing the plugin alone leaves Cloakroom's hooks in
your Claude Code settings and the program on your machine.

## The full plugin

If you would rather have one-click setup, install the full Cloakroom plugin from its own marketplace. Inside Claude
Code, one line at a time, then restart it:

```
/plugin marketplace add shanjeevrajendran/cloakroom
/plugin install cloakroom@cloakroom
```

It has its own hooks and installs the program on first start. Use one or the other: before you switch, type
`/cloakroom:uninstall` if you ran setup, then remove this plugin.

## Privacy

Everything runs on your machine. Once set up, Cloakroom reads your prompts, the output of Claude's tool calls and the
files Claude writes, so it can mask and restore values. It also checks what Claude sends out, such as searches, messages
and connector calls: keys and card numbers that its fixed rules recognise are stopped, and so is your always-mask list
until you allow it. What only the detection model suspects, such as a name, a home address or an unusual password, can go
out without a question, except in a web address that Claude opens. Cloakroom itself sends none of your data anywhere; its
only network use is downloading the package and, once, the detection model. The real values are kept in an encrypted vault on your
machine, with its key in your system's key store. How it works and what it does not protect against:
[How it works](https://github.com/shanjeevrajendran/cloakroom/blob/main/docs-HOW-IT-WORKS.md#threat-model).
Security reports: [SECURITY.md](https://github.com/shanjeevrajendran/cloakroom/blob/main/SECURITY.md).

License: Apache-2.0. Made by Shanjeev Rajendran.
