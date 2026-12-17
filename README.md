# Simple Text Editor

A simple, single-page online text editor that works in older web browsers and lets you save your text to your device.

**Live site:** https://sbitland.github.io/simple-text-editor/

## Features

- Plain HTML, CSS, and JavaScript (no frameworks or build step)
- Large text area for typing or pasting text
- Simple Markdown formatting helpers: **bold**, *italic*, headings, links, lists, inline code, and quotes
- Save text to your device in different formats (plain text `.txt`, Markdown `.md`, HTML `.html`, CSV `.csv`, JSON `.json`, or a custom extension)
- Custom file name field
- New, Select all, and Copy text buttons
- Character, word, and line count
- Unsaved-changes warning before leaving the page
- Designed to work in older browsers, with multiple save fallbacks:
  - Modern download via `Blob` / download link
  - Internet Explorer support via `msSaveOrOpenBlob` / `msSaveBlob`
  - Older fallback via `execCommand('SaveAs')`
  - Last-resort fallback that opens the text in a new window for manual saving

## How to use

1. Open the website.
2. Type or paste your text into the editor.
3. (Optional) Use the Markdown buttons to add formatting like **bold** or *italic*.
4. (Optional) Enter a file name and choose a format.
5. Click **Save file** to download the file.

If your browser does not support direct downloads, the site will open your text in a new window so you can use your browser's **Save As** option.

## Run locally

Because this is a static site, you can run it locally in either of these ways:

- Open `index.html` directly in a web browser, or
- Serve the folder with a simple local web server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Files

- `index.html` - the editor website (all HTML, CSS, and JavaScript in one file)
- `README.md` - this documentation

## Notes

- Saving happens in your browser; your text is not uploaded to a server by this page.
- The `.txt` download behavior depends on what your browser supports, which is why the page includes several fallback methods.
