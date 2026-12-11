# ADR-0006: Keep Herdr mods out of git

**Date**: 2026-12-11
**Status**: Accepted

## Context

The Herdr GUI skin ("Super Mario") is made of a layout, a theme, a font, backgrounds and four mods (`mario-changes`, `mario-pane`, `mario-side`, `mario-tabs`) under `~/.config/herdr-app`. Layouts, themes, fonts, backgrounds, `settings.json` and `keys.json` are tracked in `herdr-app/` and linked as file symlinks into the live config. Mods are folders of JavaScript modules that import each other with relative paths.

## Decision

Only the symlink-friendly parts are tracked. The `mods/mario-*` folders stay local, outside git. A symlinked mod file resolves outside the application directory, and Herdr refuses to load the module (`module './agents.js' resolves outside the application directory`), which breaks the skin.

## Alternatives Considered

- **File-level symlinks into dotfiles (as for layouts):** tried. `mario-side` and `mario-tabs` failed to load; reverted.
- **Track a copy and sync it with a script or Ansible:** workable, but it adds a second source of truth that can drift, and was declined as not worth the upkeep for now.

## Consequences

- On another Mac the layout appears in Settings after a pull, but blocks that use the missing mods are unavailable until the mods are copied by hand.
- The mods have no history or backup. If that starts to hurt, revisit the copy + sync option.
- Tracked layout, theme and font files must not vanish from the checkout while Herdr uses them: switching to a branch without them makes Herdr drop the theme until `app.restart`.
