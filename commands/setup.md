---
description: Install Cloakroom and add its hooks to your Claude Code settings. Asks before running anything.
disable-model-invocation: true
---

# Set up Cloakroom

The user typed `/cloakroom:setup`. Go one step at a time and speak in plain words.

1. **Check for uv.** Run `uv --version`. If uv is missing, say that setup needs it, give the official install page
   https://docs.astral.sh/uv/getting-started/installation/, ask the user to install it, restart Claude Code and type
   `/cloakroom:setup` again. Then stop. Do not install uv yourself.

2. **Show the two commands and ask.** Show them exactly:

   ```
   uv tool install cloakroom==1.6.0
   ```

   ```
   cloakroom install claude
   ```

   Say that the first installs the `cloakroom` package from PyPI, and the second adds Cloakroom's hooks to the user's
   Claude Code settings (`~/.claude/settings.json`). Ask whether to run them. Run nothing unless the user says yes.

3. **Run them, one at a time.** If one fails or refuses, show its message, explain it and stop. Do not add `--force`
   or any other option unless the user asks for it. If `cloakroom` is not found after the first command, run
   `uv tool dir --bin` and call the program in that folder by its full path.

4. **Check.** Run `cloakroom doctor` with a long timeout, because a first run may download a model. Tell the user in
   plain words what it found. If any line says `FAIL`, say what failed and what the line suggests, and do not say
   that Cloakroom is protecting them. If they want the hooks out again, they can type `cloakroom uninstall claude`
   in their own terminal.

5. **Finish.** Tell the user to restart Claude Code (type `/exit`, then `claude`) so that it loads the hooks.
