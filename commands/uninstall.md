---
description: Take Cloakroom's hooks out of your Claude Code settings and remove the program. Asks first.
disable-model-invocation: true
---

# Remove Cloakroom

The user typed `/cloakroom:uninstall`. Speak in plain words.

Cloakroom refuses to be switched off from an agent's shell, so the user types these commands themselves. Do not run
them, do not edit the settings file for them, and do not look for another way around the refusal.

1. **Ask first.** Say that this takes Cloakroom's hooks, and the setting it added for files attached with `@`,
   out of their Claude Code settings, and that Cloakroom then no longer masks anything in Claude Code. Ask whether to go on. If the answer is not yes, stop.

2. **Remove the hooks.** Ask them to open their own terminal (on Windows: PowerShell, cmd or Windows Terminal) and
   run:

   ```
   cloakroom uninstall claude
   ```

   Wait until they say it worked. If it failed, help with the message they paste, and do not go on to step 3.

3. **Remove the package.** In the same terminal:

   ```
   uv tool uninstall cloakroom
   ```

   This comes after step 2, so that no hook is left pointing at a program that is gone.

4. **Finish.** Tell them to restart Claude Code. This plugin can then be removed from `/plugin`. Cloakroom's own data
   stays in `~/.cloakroom`; for removing that and the rest, point them to https://cloakroom.sh/install.
