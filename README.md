# Markdown Reader

A local VS Code extension that restyles the built-in Markdown preview (⇧⌘V, ⌘K V) for long reading: Roboto body, Montserrat headings, Menlo (Consolas on Windows) in always-dark code blocks, task-list checkboxes, a preview-only light/dark switch and a paper-page layout. Plain CSS and JS, no build, no dependencies. Fonts are bundled (OFL 1.1, `fonts/OFL-*.txt`).

## Use

| Command palette: "Markdown Reader: …" | Key |
|---|---|
| Toggle Light/Dark | ⌥⌘L / Ctrl+Alt+L |
| Toggle Paper Layout | ⌥⌘P / Ctrl+Alt+P |

- Keys work while the preview tab is focused. Light/Dark changes only the preview. Toggling back to the editor theme's own mode returns to following the VS Code theme. The choice persists.
- Column (default): text about 79 characters wide; tables, code and diagrams grow past it when they need to, then scroll sideways. Paper: everything inside a 64ch page on a darker surround.
- Works in Restricted Mode (untrusted folders).

## Settings

Changes apply to an open preview straight away.

| Setting | Default | Range | Controls |
|---|---|---|---|
| `mdReader.textWidth` | 64 | 40-200 | Text width in the column layout, in `ch`. One `ch` holds about 1.2 characters |
| `mdReader.columnWidth` | 80 | 40-200 | How wide tables, code and diagrams may grow in the column layout, in `ch` |
| `mdReader.fontSize` | 17 | 10-40 | Text size in px, both layouts. Headings, code and widths scale with it |

VS Code's own `markdown.preview.fontSize`, `lineHeight` and `fontFamily` have no effect on the text here.

## Install / reinstall

```bash
pnpm dlx @vscode/vsce@4.0.0 package --no-dependencies --skip-license --allow-missing-repository
code --install-extension md-reader-0.2.0.vsix --force
```

Then **Developer: Reload Window**: the preview loads markdown-it plugins once per window.

On another machine, download the `.vsix` from the repo's Releases page and run only the second command. On Windows with WSL, run it twice: in PowerShell for Windows folders, and in the WSL terminal for WSL folders. Settings Sync carries the settings, not the extension.

## Edit

Colours, fonts and the paper width are custom properties at the top of `reader.css`; the defaults and ranges of the three settings live in `package.json` and `extension.js`.

After a change, or on a new machine, open `checks.md` with ⇧⌘V: each section says what you should see. `specimen.md` is long prose, for judging size and width.

## Relies on

- The built-in preview and VS Code's built-in Mermaid support (1.136+).
- Markdown Preview Enhanced not being installed: it takes ⇧⌘V and ⌘K V.
