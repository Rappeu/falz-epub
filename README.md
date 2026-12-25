# Falz

A visual EPUB editor in a single HTML file. Edit your book right on the page, or switch to the code. Works offline, nothing to install, and your books never leave your device.

Inspired by the Book View that Sigil had up to version 0.9.14.

## Getting started

1. Download `falz-epub-editor.html`.
2. Open it in a desktop browser. Chrome or Edge work best, because they can save straight back to your file. Other browsers save a copy as a download.
3. Click **Open**, drop an EPUB onto the window, or start with **New**.

Keep a backup of your original file, especially while you are trying things out.

## Guide

- **Write and format:** Click into the page and type. The toolbar has headings, lists, links, images, footnotes and the CSS classes from your book.
- **Book or Code:** Press `F2` to switch between the page and its XHTML. If the code is broken, Falz shows the line and offers a repair.
- **Chapters:** Drag chapters in the sidebar to reorder them. The `⋯` menu lets you rename, merge or delete them. Links are updated when you rename, split or merge.
- **Contents:** Generate the table of contents from your headings, then adjust it by hand.
- **Metadata:** Edit title, authors, language, series and accessibility information.
- **Cover:** Open the `⋯` menu of an image and choose **Set as cover**.
- **Find:** Search and replace in one chapter or the whole book, with optional regex.
- **Check:** Find common problems such as broken links or missing alt text. Run [EPUBCheck](https://www.w3.org/publishing/epubcheck/) as well before you publish.
- **EPUB 2 books:** Falz offers to convert them to EPUB 3 when you open them.

## Shortcuts

On a Mac, use `Cmd` instead of `Ctrl`.

| Keys | Action |
| --- | --- |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save as |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+B`, `Ctrl+I`, `Ctrl+U` | Bold, italic, underline |
| `Ctrl+K` | Link |
| `Ctrl+F` | Find and replace |
| `Ctrl+Enter` | Split chapter at the cursor |
| `Ctrl+Shift+V` | Paste as plain text |
| `Alt+1` to `Alt+6`, `Alt+0` | Heading 1 to 6, paragraph |
| `Tab` / `Shift+Tab` | Indent / outdent list item |
| `F2` | Switch between Book and Code |
| `F3` / `Shift+F3` | Next / previous match |

## Good to know

- Books with copy protection (DRM) cannot be opened.
- Files you don't edit stay unchanged when you save.
- So far tested in Chrome on Linux. Reports from other systems and browsers are welcome.

## Built with

[JSZip](https://stuk.github.io/jszip/) and [CodeMirror 6](https://codemirror.net/), both available under the MIT license.

## License

[MIT](LICENSE). Do whatever you like with it, just keep the license text with any copies. The bundled libraries are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
