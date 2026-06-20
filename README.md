# Game of Life 2.0

A Conway's Game of Life variant for reflecting on the philosophies you live by.
You set six "life dials," place your starting cells, choose how many rival
societies share the grid, and watch how your philosophy plays out over a fixed
lifespan. At the end you can download a shareable snapshot with the archetype
("icon") your settings earned.

It is a single self-contained HTML file: no build step, no dependencies, no
server, no network calls. It runs by double-clicking `index.html` or from any
static host.

## Run it locally

Just open `index.html` in a browser. That's the whole thing.

(If your browser blocks the snapshot download from a `file://` page, serve it
instead: `python3 -m http.server` from this folder, then visit
`http://localhost:8000`.)

## Deploy to GitHub Pages

1. Create a new repository on GitHub (public).
2. Push this folder to it (commands below).
3. In the repo: **Settings -> Pages**.
4. Under **Build and deployment -> Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Save.
6. Wait a minute, then open `https://<your-username>.github.io/<repo-name>/`.

Pushing from your machine:

```bash
git init
git add .
git commit -m "Game of Life 2.0"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Deploy to Cloudflare Pages (pages.dev)

1. Cloudflare dashboard -> **Workers & Pages -> Create -> Pages**.
2. Connect the same GitHub repo.
3. Leave **Build command** empty and **Build output directory** as `/`.
4. Deploy. It serves at `https://<project>.pages.dev`.

You only need one host; both serve the identical static file.

## Editing the rules

Every rule constant lives in the `MODEL` object near the top of the `<script>`
in `index.html`, with comments. The in-page "How the model works" panel explains
each dial in plain language. Change a constant, refresh, done.

Notable defaults you may want to revisit:

- **Edges are hard** (no wrap-around); off-grid counts as dead.
- The all-50 baseline is intentionally *not* classic Conway, because Stoicism
  and Legacy add grace and ghost-weight at their midpoints. Set Stoicism and
  Legacy to 0 for the recognisable Conway behaviour.
- Other societies' cells count as neighbours on a sliding weight from -1 to +1
  set by Altruism, rather than an instant kill at the low end.

## Notes

- `.nojekyll` is present so GitHub Pages serves files as-is.
- No license is set. Add one (e.g. an `MIT` `LICENSE` file) if you want others
  to reuse the code, or leave it off to keep all rights reserved.

Feedback: yashkamathkem@gmail.com
