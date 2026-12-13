# Opener

Quick tools to open/close spaces on my mac. Each project, and each Obsidian vault, gets its own desktop.

[Hammerspoon](https://www.hammerspoon.org) runs everything and [Amethyst](https://ianyh.com/amethyst/) handles layout. Both tools are menus: press the shortcut, type to filter, press Enter.

| Shortcut | Tool | Enter | Shift + Enter |
| --- | --- | --- | --- |
| Option + Command + O | Projects | Open the project, or jump to it if it's open. A frozen project (❄️) comes back with its terminal tabs | Close it and remove its desktop (also discards a frozen state) |
| Option + Command + V | Obsidian vaults | Open the vault, or jump to it if it's open | Close it and remove its desktop |
| Option + Command + S | Obsidian scratch | Type a path (files and folders list as you type; Enter on a folder steps into it, Option + Enter links it) and open it, or open an existing link | Remove the link |

Open items show a `●` and sort first.

### Freezing

Press Tab in the Projects menu, then Enter on an open project, to freeze it: Opener saves its iTerm tabs (each tab's directory, plus the command it was running) and closes the project. It shows ❄️ afterwards. Opening it with Enter brings the tabs back, each in its directory with the old command typed at the prompt but not run. Running processes, scrollback and split panes aren't restored (only tabs). Saved in `~/.local/state/opener/frozen.json`. If an open project has lost its terminal, Enter restores it into the same desktop.

## Setup

1. Install Hammerspoon, VS Code (with the `code` command) and iTerm2. Obsidian is only needed for `obsidian.lua`.
2. Copy `init.example.lua` into `~/.hammerspoon/init.lua` and adjust the paths. The options are documented in comments in that file.
3. Give Hammerspoon Accessibility permission. Reload its config.

Moving between desktops uses the Instant Space Switcher shortcuts, Option + `]` and Option + `\`. Set `switchKeys = false` to use Mission Control instead, which is slower.
