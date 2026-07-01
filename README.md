# Untitled TBD

Working-title site for a roleplay (RP) game. Static HTML/CSS — no build step,
ready for **GitHub Pages**.

## Structure

```
untitledfish/
├── index.html      # Home — title "Untitled TBD", description TBD
├── rules.html      # Rules sub-site  (inherits the main theme)
├── lore.html       # Lore  sub-site  (its OWN custom theme)
├── css/
│   ├── main.css    # Shared theme — Fallout-style GREEN CRT terminal
│   └── lore.css    # Standalone theme — AMBER CRT terminal (for lore.html)
└── README.md
```

## How sub-sites work

- The **sidebar** (left) links every sub-site and is duplicated in each page's
  markup so navigation is identical everywhere.
- A sub-page can **inherit the main theme** by linking `css/main.css`
  (see `rules.html`), **or** ship a **fully custom look** by linking its own
  stylesheet instead (see `lore.html` → `css/lore.css`).

## Add a new sub-site

1. Copy `rules.html` to `yourpage.html`.
2. Add a link in the `<nav class="nav">` block of **every** page:
   `<a href="yourpage.html">your page</a>`.
3. To give it a unique look, create `css/yourpage.css` and link that instead of
   `css/main.css`.

## Publish on GitHub Pages

1. Create a repo and push these files (`index.html` must be at the repo root).
2. Repo **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**, Branch: **main** / **/ (root)**, Save.
4. Site goes live at `https://<user>.github.io/<repo>/` in a minute or two.

## Local preview

Just open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```
