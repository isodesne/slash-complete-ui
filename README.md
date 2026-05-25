# SlashComplete UI

A Notion-style slash menu for Obsidian with Lucide icons, readable labels, and a pinned **Close menu** row.

This is a **UI redesign fork** of [SlashComplete](https://github.com/Spiderpig86/slash-complete) by [Spiderpig86](https://github.com/Spiderpig86). Slash behavior, search, and markdown insertion are unchanged from the original plugin.

## Features

- Lucide icon on every command (stroke width 2)
- Title-case labels (e.g. **Italics**, **Heading 1**)
- Markdown shortcut hints on the right where applicable (`#`, `##`, `[]`, …)
- Rounded menu, hover/selection highlight
- **Close menu** fixed at the bottom with `esc` hint

## Install

### Manual (recommended)

1. Download the latest **Release** (`main.js`, `manifest.json`, `styles.css`) or clone this repo and run `npm run build`.
2. Create a folder in your vault: `.obsidian/plugins/slash-complete-ui/`
3. Copy `main.js`, `manifest.json`, and `styles.css` into that folder.
4. In Obsidian: **Settings → Community plugins** → reload → enable **SlashComplete UI**.

If you use the original **SlashComplete** from the community store, disable it first (this fork uses a different plugin id: `slash-complete-ui`).

### Build from source

```bash
npm install
npm run build
```

Copy `main.js`, `manifest.json`, and `styles.css` into `.obsidian/plugins/slash-complete-ui/`.

## Development

Symlink the plugin folder into your vault for faster iteration:

```bash
ln -sf "/path/to/this/repo" "/path/to/vault/.obsidian/plugins/slash-complete-ui"
```

Then run `npm run build` and reload Obsidian after changes.

## License and attribution

This project is based on **SlashComplete** by Stanley Lim ([@Spiderpig86](https://github.com/Spiderpig86)).

- Licensed under the [GNU General Public License v3.0](LICENSE) (same as the upstream project).
- You may use, modify, and share this fork under the GPL terms.
- Please keep the `LICENSE` file and credit the original author when redistributing.

UI redesign maintained by [@isodesne](https://github.com/isodesne).

## Upstream

- Original repository: https://github.com/Spiderpig86/slash-complete  
- To contribute UI changes back to the official plugin, open a pull request there.
