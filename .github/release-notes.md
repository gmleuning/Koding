Fixes from the Obsidian plugin review.

- Raised the minimum Obsidian version to 1.7.2 (the plugin uses `revealLeaf`).
- Removed the default hotkey for "Record a take"; set your own under Settings → Hotkeys.
- Removed `eslint-disable` comments and untyped `require()` calls; typed the Electron access.
- Use `window.setTimeout` / `window.clearTimeout` for popout-window compatibility.
- Failed process launches now reject with a proper `Error`.
- Replaced `:has()` selectors and `!important` in the stylesheet.
- Release assets now carry GitHub build-provenance attestations.
