# Hyprland Config

Gl00ria's Hyprland desktop configuration: keybinds, custom scripts, and the wiring to the `end4-pC` quickshell shell.

## Language

### Launchers & lookup

**Cheatsheet**:
The quickshell module that lists, fuzzy-searches, and executes Hyprland and TUI-tool keybinds. Toggled by the `cheatsheetToggle` global shortcut.
_Avoid_: keybind menu, keybind popup, keybind launcher

**Search Launcher**:
The quickshell search widget toggled with `SUPER` (app, clipboard, emoji, action search). A separate feature from the Cheatsheet; fuzzel is only its fallback, not its engine.
_Avoid_: fuzzel, app launcher (when meaning the Cheatsheet)

**Keybind Entry**:
One row of Cheatsheet data: a key sequence hint, a description, and an optional action. Sourced from the Keybind Data File.
_Avoid_: keybind row, hint line

**Action**:
The shell command a Keybind Entry runs when activated. An entry without an Action is display-only; activating it copies the key hint to the clipboard instead.
_Avoid_: command, dispatcher (when meaning the user-facing command)

### Keybind source

**Keybind Data File**:
The single source of truth for Cheatsheet entries: sections, key hints, descriptions, and Actions. Replaces the retired rofi script's hardcoded hint list and case block.
_Avoid_: hint string, keymap

**Keybinds Lua**:
The Hyprland-side keybind configuration (`keybinds.lua`), which also carries the descriptions the Cheatsheet displays. It is the authority for what keys do; the Keybind Data File is the authority for what the Cheatsheet shows and runs.
_Avoid_: hyprland conf, binds file

**Shell Theme**:
The wallpaper-derived Material palette (light/dark aware) that all quickshell widgets, including the Cheatsheet, inherit automatically.
_Avoid_: rofi theme, wallust colors
