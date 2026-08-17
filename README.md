# Robust keybinds menu

> [!IMPORTANT]
> This takes the place of the built-in `omarchy.menu`, so updates to Omarchy's own menu do not flow here automatically.

Omarchy's command menu with readline-style navigation added:

| Key      | Action                               |
| -------- | ------------------------------------ |
| `Ctrl+N` | Move selection down (same as `Down`) |
| `Ctrl+P` | Move selection up (same as `Up`)     |

Everything else behaves exactly like the stock menu. Arrow keys still work in addition to the new shortcuts.

## Install

```bash
omarchy plugin add https://github.com/jacob-fm/omarchy-robust-keybinds.git --enable
```

Installing disables the built-in `omarchy.menu` and takes its place. **All your existing
menu keybindings keep working** — `Super+Space`, `Super+Escape`, `Super+Ctrl+C`, the theme
and background pickers, and the rest all route here automatically. There is nothing to
rebind.

## Uninstall

```bash
omarchy plugin remove robust-keybinds.menu
```

This restores the built-in menu and puts it back in your bar.

## Attribution

This is a fork of Omarchy's first-party `omarchy.menu` plugin. `MenuModel.js` and
`BarWidget.qml` are unmodified; `Menu.qml` differs by two lines, folding `Ctrl+P` and
`Ctrl+N` into the existing `Key_Up` / `Key_Down` branches of the key handler. All
remaining code is the work of the Omarchy project.

The manifest keeps its `omarchy.clonedFrom` field. That is deliberate and load-bearing:
the shell uses it to route `omarchy-menu` calls to this plugin, which is what lets the
stock keybindings keep working and what restores the built-in on uninstall.

## Notes

- Requires a restart of the shell (`omarchy restart shell`) after editing this plugin's
  QML, because the manifest sets `keepLoaded: true` — `rescanPlugins` alone is not enough.
- Tracks a snapshot of the upstream menu. Improvements to Omarchy's own `Menu.qml` do not
  flow here automatically.
