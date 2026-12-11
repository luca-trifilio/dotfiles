---
name: herdr-app-setup
description: Use when customizing the Herdr GUI app (herdr-app, ~/.config/herdr-app): layouts, themes, mods, skins like the Super Mario one, option_as_alt and accent typing, or tracking its files in dotfiles. For the Herdr TUI and sessions use herdr-setup.
---

# Herdr app setup

The Herdr GUI is configured by files in `~/.config/herdr-app`. Read its `AGENTS.md` first: it is the installed manual and always matches the running version.

## Workflow

- Shipped layouts and mods are read-only and replaced on every start. Clone before editing: `herdr-app do mod.clone '{"name":"changes","as":"my-changes"}'`, then point the layout block at the clone.
- Check every edit: `herdr-app check <mod folder>`, then `herdr-app status` (the `errors` field), then `herdr-app shot file.png` to see the window.
- Do not switch the user's active space or panel to test. Ask them to try it, or pick a moment they are not using the app.

## Dotfiles tracking

- Track layouts, themes, fonts, backgrounds, `settings.json` and `keys.json` as file symlinks into `herdr-app/`.
- Do not symlink mod files: relative imports resolve outside the app directory and the mod fails to load. Mods stay local (see ADR-0006).
- `~/.config/herdr-app/settings.json` is a symlink: edit its target in dotfiles.
- Never leave the checkout while a tracked layout or theme is in use. Switching to a branch without those files drops the theme from Herdr's registry and the error survives file restores. Fix with `herdr-app do app.restart` (terminals keep running).

## Gotchas

- **Accents on a US layout:** the default `option_as_alt: auto` turns Option into Alt, so Option dead keys (and keyboard combos that emit them) stop composing. Set `"option_as_alt": "off"` in `settings.json`, or `left`/`right` to keep Alt on one key.
- **Theme named like its layout** (`themes/mario.json` for `layouts/mario.json`) is offered only inside that layout. Copy it under another name to make it available in the theme picker everywhere.
- **Virtual list scrolling:** `scroll_to_item(i, "top")` puts the item at the nearest edge, so jumping down leaves it at the bottom. Aim a page past the target when the target is below the current top.
- Layout `options` only show for the active layout; saved choices live in `settings.json` under `layouts.<name>`.

## Resources

- `~/.config/herdr-app/AGENTS.md`: the full manual for layouts, mods, keys and commands; read it before inventing an API.
- `~/.config/herdr-app/herdr.d.ts` and `gpui-kit.d.ts`: the exact types for the app data and UI elements.
- `docs/adr/ADR-0006-herdr-mods-out-of-git.md`: why mods are not tracked and what that costs on another Mac.
- `../herdr-setup/SKILL.md`: the Herdr TUI, sessions and LaunchAgents.
