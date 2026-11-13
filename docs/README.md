# Site build

This folder is what GitHub Pages serves (Settings → Pages → `main` / `/docs`).

- `index.html` — page shell (top bar, sidebar, article, quiz host)
- `styles.css` — bright, kid-friendly theme (light by default, dark toggle) with big
  pictures and big tap targets
- `app.js` — navigation, search, theme, quiz engine, progress store
- `assets/` — the 21 illustrations (JPEG)
- `content.js` — **generated** by `build.py`; every page pre-rendered to HTML
- `build.py` — reads `../course/*.md` and `../course/quizzes.json`

## Rebuild after editing the pages

```bash
cd docs && python3 build.py
```

Requires the `markdown` Python package.

## Adding a quiz

Add an entry to `../course/quizzes.json` keyed by the section id
(`body-01`, `safe-words`, `guard`, `mount`, …):

```json
{
  "title": "The Guard",
  "questions": [
    { "q": "In the guard, where are you?", "options": ["On the bottom", "On top"], "answer": 0, "why": "Your legs are a fence." }
  ]
}
```

`answer` is a **0-based** index into `options`. `why` is shown after answering.

## Pictures inside a page

Single picture:

```html
<div class="pic-frame">
<figure>
<img src="assets/guard.jpg" alt="...">
<figcaption>The guard 🦵</figcaption>
</figure>
</div>
```

Four-picture sequence:

```html
<div class="panel-grid">
<figure><img src="assets/seq1.jpg" alt="..."><figcaption>1. Inside the guard</figcaption></figure>
<!-- ... four figures ... -->
</div>
```

## Progress store

Saved in `localStorage` under `bjj-kids.progress.v2`:

```js
{ v:2, name, done:{sid:true}, doneAt:{sid:iso}, updated,
  quiz:{ sid:{ answers:{qi:optionIndex}, best, last, total, attempts, sig, lastAt } } }
```

Imported files are validated and normalised, so a wrong file can never wipe a
child's stars.

## Audit test

`tests/progress-audit.mjs` drives a real headless Chrome over the DevTools Protocol
using real user paths (button clicks, `DOM.setFileInputFiles`). It checks the
dashboard maths against the raw store, export/import round-tripping, reload
persistence, bad-file rejection, reset behaviour, page responsiveness, and that
**every picture on every page actually loads**.

```bash
node tests/progress-audit.mjs                                     # live site
node tests/progress-audit.mjs http://127.0.0.1:8922/index.html    # local server
```

Exits non-zero on any failure. Needs Chrome (`CHROME_BIN` to override).
