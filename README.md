# Bilingual MD Reader

A portable, single-file reader for Markdown, built for bilingual documents where each paragraph is followed by its translation (English and Chinese, in either order). It pairs the blocks and shows them in aligned rows, English on the left and 中文 on the right.

![Bilingual MD Reader showing the sample document side by side, English on the left and Chinese on the right](docs/screenshot.png)

The whole app is `mdreader.html`. There is nothing to install or build, and it works offline.

## Use it

1. Download `mdreader.html` (or clone this repo).
2. Open it in a browser.
3. Open a Markdown file with **File › Open File…**, drag files or a folder onto the window, or paste Markdown text.

Try it with [`examples/sample-bilingual.md`](examples/sample-bilingual.md).

## File format

Separate blocks with a blank line and put each translation right after its original:

```markdown
The quick brown fox jumps over the lazy dog.

敏捷的棕色狐狸跳过了那只懒狗。
```

Headings, lists, quotes and tables pair the same way. Code blocks, images and horizontal rules span both columns. A block with no partner keeps its row, with an empty slot on the other side. Files in a single language open as an ordinary Markdown reader.

## Features

- Four views: side by side, stacked, English only, 中文 only
- Find in document, outline, breadcrumbs, reading position and word counts
- Print or save as PDF (always dark text on white)
- Eight colour themes, plus font, colour, spacing and line-height settings
- Code highlighting with a copy button
- Open tabs and settings are restored on the next visit
- Phone-width layout

With a folder open (Chrome or Edge):

- Folder browser in the sidebar
- Local images and links between `.md` files
- Live reload when a file changes on disk
- Recent files

## Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open file |
| `Ctrl+F` | Find in document |
| `Ctrl+P` | Print or save as PDF |
| `Alt+1` – `Alt+4` | Side by side / Stacked / English / 中文 |
| `Alt+W` | Close tab |
| `Alt+,` / `Alt+.` | Previous / next tab |
| `Ctrl+B` | Toggle sidebar |
| `Ctrl+,` | Appearance settings |
| `Ctrl+=` / `Ctrl+-` | Text size |

On a Mac, use `⌘` for `Ctrl` and `⌥` for `Alt`.

## Privacy

Everything runs in the browser and documents are never uploaded. A content security policy blocks the page from contacting any server; the only network requests are for images that a document itself links to.

## Browser support

Reading, find, themes and printing work in current Chrome, Edge, Firefox and Safari. Folder browsing, local images, live reload and recent files need the File System Access API, which only Chrome and Edge provide.

## License

Apache License 2.0. See [LICENSE](LICENSE).
