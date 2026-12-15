# mbar

**mbar** is a lightweight status bar for [MangoWM](https://github.com/mangowm/mango),
written in C on top of Wayland layer-shell. It talks to MangoWM over its IPC
socket, so it shows real compositor state and needs no GUI toolkit (only
cairo, pango, gdk-pixbuf and libdbus at runtime).

![screenshot](https://raw.githubusercontent.com/Vanielsosu/mbar/main/docs/screenshot.png)

## Features

- **Widget-based bars**: `taglist`, `taskbar`, `clock`, `date`, `weather`,
  `sysmon`, `caffeine`, `keyboard`, `tray`, `notifications`, and custom
  `lua:<name>` widgets.
- **Multiple bars** (`[bar-N]`), each with its own monitor, position, height,
  layer, colours and widget set. Run a bar on every output or one per monitor.
- **Tag list** reads tag count/state from the compositor (no `count` option),
  supports tag subsets, left/right click and scroll.
- **Taskbar** for the current monitor or all monitors, icons/text/both,
  click to focus the window, right-click for a window preview menu
  (Close/Hide) or `preview = "hover"` to open it on hover, middle-click to
  minimise. Application icons resolve through icon themes, `.desktop` entries
  and Steam library artwork.
- **System tray** (StatusNotifierItem host), with icon and menu activation.
- **Notifications**: optional built-in notification server, popup toasts and a
  notification-centre drop-down.
- **Wallpaper engine** with per-monitor folders and frame-synced transitions.
- **Autohide** per bar.
- **Custom icon files**: `[general] icons-path` points at a folder of PNG/SVG
  icons; every widget icon (`caffeine`, `keyboard`, `notifications`, taskbar
  fallback, ...) and Lua `M.icon()` can use `icon = "name"` from it. A default
  icon set ships in `icons/` and `/usr/share/mbar/icons/`.
- **Lua widgets** for anything else — text, `panel.exec` shell calls and
  interactive drop-down menus with per-item callbacks (bundled examples cover
  audio and NetworkManager control).

## Documentation pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Widgets](Widgets)
- [Lua Widgets](Lua-Widgets)
- [Toasts](Toasts)
- [Notifications](Notifications)
- [Tray](Tray)
- [Wallpaper](Wallpaper)
- [Troubleshooting](Troubleshooting)
- [Development](Development)
- [Architecture](Architecture)
- [Credits and licenses](Credits)

## Quick start

```sh
git clone https://github.com/Vanielsosu/mbar.git
cd mbar
makepkg -si                 # Arch Linux
mbar -c ~/.config/mbar/config.toml
```

See **[Installation](Installation)** for other distributions and
`exec-once` integration with MangoWM.

## Documentation

| Page | Contents |
|---|---|
| [Installation](Installation) | dependencies, building, packaging, autostart |
| [Configuration](Configuration) | config file location, `[general]`, `[bar-N]` |
| [Widgets](Widgets) | every built-in widget and its options |
| [Lua Widgets](Lua-Widgets) | writing `lua:<name>` widgets |
| [Toasts](Toasts) | notification popups: position, monitor, size |
| [Notifications](Notifications) | notification server, history, centre |
| [Tray](Tray) | StatusNotifierItem support and troubleshooting |
| [Wallpaper](Wallpaper) | folder cycling, effects, per-monitor config |
| [Troubleshooting](Troubleshooting) | common issues and debug logging |
| [Development](Development) | source layout, tests, packaging |
| [Credits](Credits) | third-party code, licenses, GPL compatibility |

## License

GPL-3.0-or-later.
