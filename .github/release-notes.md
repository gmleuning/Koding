More fixes from the Obsidian plugin review.

- The AI tabs now build their standard Chrome user agent from Obsidian's `Platform` API instead of reading `navigator`.
- The settings tab redraws itself without calling the deprecated `display()`.
- Removed unnecessary type assertions.
