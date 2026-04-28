# Welcome

You're reading this in **markdown-reader** — a single-file HTML viewer for your local markdown files. Drop your `.md` files into a folder, list them in `reader.html`, serve the folder with a local web server, and you have a clean browser-rendered library of your writing.

## What this is good for

- Reviewing drafts in a typography-friendly format without committing to Obsidian or Bear or Notion
- Sharing a folder of notes with someone who just wants to read them rendered
- Hosting a small set of essays on GitHub Pages for friends
- Keeping math, code, tables, and prose in one rendered view

## How to add your own documents

Open `reader.html` in a text editor, find the section marked **CONFIGURATION** near the top of the `<script>` block, and edit the `documents` array. Each entry looks like this:

```js
{
  slug: "my-doc",
  file: "path/to/my-doc.md",
  title: "My Document",
  desc: "A short description shown under the title"
}
```

Group entries under categories — `category` becomes the section heading on the index page.

## How to run it

You can't open `reader.html` directly via `file://` — browsers block `fetch()` of local files for security reasons. You need a tiny local web server. Easy options:

```bash
# Python (built into macOS / most Linux)
python3 -m http.server 8000

# Then open http://localhost:8000/reader.html
```

Or use any other static file server (Node's `http-server`, Caddy, nginx). Once the server is running, you're done.

## Customizing

Look at the **CONFIGURATION** block in `reader.html`:

- `siteTitle` and `siteSubtitle` — the hero text on the index page
- `tabTitle` — the browser tab title
- `storageKey` — change this if you want to host multiple separate readers on the same domain

The styling lives in CSS variables at the top of the `<style>` block (`--bg`, `--fg`, `--link`, etc.). Tweak those and the entire color palette updates, including dark mode.

## Sharing on GitHub Pages

1. Put `reader.html`, your `.md` files, and the example folder in a public GitHub repo.
2. Enable GitHub Pages in the repo settings (Source: `main` branch, `/` root).
3. Open `https://your-username.github.io/your-repo/reader.html`.

That's it.

---

The "Markdown Showcase" doc on the index demonstrates what the typography looks like with various markdown features. Take a look to see what renders nicely.
