# Changelog

nullwl's own changes are listed here. For dwl's history before the fork point
(49ca434), see https://codeberg.org/dwl/dwl.

## Unreleased
- Virtual outputs: IPC `output create [WxH]` adds a screen that exists only in the compositor (for remote desktop: Sunshine streams it while the physical screens are off), `output remove NAME` drops it, `output on|off NAME` turns any output on or off. `nullwlctl output ...`; `get monitors` reports `enabled` and `virtual`.
- XWayland: a child window mapped before its parent now joins the parent's monitor and tags once the parent maps (the Android emulator toolbar was invisible). Windows whose size hints fix their width or height at zero are no longer drawn (the emulator's idle virtual-scene controls showed as a black strip).
- Config: `include = file` reads another file (nesting up to 8); `~/`, absolute and relative-to-includer paths. IPC `version` reports `features`.
- `XDG_CURRENT_DESKTOP` now defaults to `nullwl:wlroots` (was `wlroots`): the portal still matches wlr, and `~/.config/xdg-desktop-portal/nullwl-portals.conf` is picked up.
- Programs started by nullwl no longer inherit a blocked SIGHUP.
- `config.h` is regenerated whenever `config.def.h` changes.
- The built-in bar and system tray are gone: they moved out to `null-statusbar` and `null-systray`, which talk to nullwl over the IPC. Removed: the `font`, `showbar`, `topbar`, `showsystray`, `status_cmd`, `systray_spacing` and `icon_theme` options, the `togglebar` and `tray*` actions, the `tag`/`ltsymbol`/`status`/`title`/`tray` mousebind contexts, IPC `get tray`, `popup`, `dump-tray` and the `tray` event. The `color.*` options stay (window borders). Dependencies on fcft, libdbus, cairo and librsvg are dropped.
- Forked from dwl 49ca434 (v0.8-12, wlroots 0.20) and renamed to nullwl.
