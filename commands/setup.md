---
description: Install Cloakroom and add its hooks to your Claude Code settings. Asks before running anything.
disable-model-invocation: true
---

# Set up Cloakroom

The user typed `/cloakroom:setup`. Go one step at a time and speak in plain words. The steps are the same on Mac,
Linux and Windows (PowerShell is fine for the `uv` commands).

1. **Check for uv.** Run `uv --version`. If uv is missing, say that setup needs it, give the official install page
   https://docs.astral.sh/uv/getting-started/installation/, ask the user to install it, restart Claude Code and type
   `/cloakroom:setup` again. Then stop. Do not install uv yourself.

2. **Show the two commands and ask.** Show them exactly:

   ```
   uv tool install --python 3.12 "cloakroom[model,torch,ocr]==1.7.0"
   ```

   ```
   cloakroom install claude
   ```

   Say that the first installs the `cloakroom` package from PyPI, and the second adds Cloakroom's hooks to the user's
   Claude Code settings (`~/.claude/settings.json`) and turns on one Claude Code setting there,
   `CLAUDE_CODE_DISABLE_FILE_MENTIONS`, so that Claude reads files attached with `@` through its own tool and Cloakroom
   can mask them. A picture attached with `@` is then read as text; a pasted picture still shows. Say that the download
   is large: the package brings the parts that run a detection model, and the model itself is downloaded too. Ask
   whether to go on. Run nothing unless the user says yes.

   On an Intel Mac (`uname -sm` says `Darwin x86_64`) the model cannot run. Do not show the first command above: go to
   "Rules only" below.

3. **Install the package** with a long timeout. If it fails, show the error, then show this second command, which
   leaves out reading text in pictures and scanned PDFs, and run it:

   ```
   uv tool install --python 3.12 "cloakroom[model,torch]==1.7.0"
   ```

   If that fails too, go to "Rules only".

4. **Add the hooks.** Run `cloakroom install claude`. If `cloakroom` is not found, run `uv tool dir --bin` and call
   the program in that folder by its full path. If the command fails or refuses, show its message, explain it and
   stop. Do not add `--force` or any other option unless the user asks for it.

   If it says that Windows is not supported, tell the user in plain words that no hooks were added. They can use the
   full Cloakroom plugin instead: remove this plugin from `/plugin`, type these two lines inside Claude Code, one at a
   time, and restart it. Then stop.

   ```
   /plugin marketplace add shanjeevrajendran/cloakroom
   /plugin install cloakroom@cloakroom
   ```

5. **Check.** Run `cloakroom doctor` with a long timeout, because a first run downloads the model. Tell the user in
   plain words what it found. If any line says `FAIL`, say what failed and what the line suggests, and do not say
   that Cloakroom is protecting them. If they want the hooks out again, they can type `cloakroom uninstall claude`
   in their own terminal.

6. **Finish.** Tell the user to restart Claude Code (type `/exit`, then `claude`) so that it loads the hooks. If you
   installed with rules only, say so again here.

## Rules only

This is the last resort. Cloakroom then masks with pattern rules only: it still catches keys with a known shape and
card and ID numbers, but misses most names, addresses and other personal details written as plain text. Tell the user
that in plain words, show the command and the setting below, and ask before going on. If they say no, stop.

1. Install the package (on an Intel Mac, add `--no-build` before the quoted name):

   ```
   uv tool install --python 3.12 "cloakroom==1.7.0"
   ```

   If it fails, show the error and stop.

2. Set Cloakroom to rules only. Without this it expects the model and holds back what it cannot check. In
   `~/.cloakroom/config.json` (on Windows `%USERPROFILE%\.cloakroom\config.json`) set `"mode": "rules"`. If the file
   does not exist, create it with `{"mode": "rules"}`. If it exists, keep its other settings.

Then go on with step 4 above.
