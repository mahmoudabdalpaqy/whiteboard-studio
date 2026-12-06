# Behind the System video studio
Arabic whiteboard video tool. Status: Phase 1 in progress. See docs/IMPLEMENTATION_ROADMAP.md and docs/CHANGELOG.md for what is really built.
Run locally: `python server.py` (after `pip install -r requirements.txt`), page opens at http://127.0.0.1:8765. Tests: `python tests/test_studio.py`.
Gemini key (optional, free): put it in `gemini_key.txt` (git-ignored). Never commit keys.

## Engine source of truth (2026-12-05)

The only whiteboard engine is `site/wb-engine.js`. Do not keep another copy of it anywhere: older copies in `docs/` and in archived project folders are outdated and will bring back the old layouts.

What this version contains (checked by recording the horizontal v9 video and opening frames from the final file):
- list layout: icon above the title, centered Amiri title, red rule, centered bullets with a «•  » prefix
- every glyph/icon stroke falls back to #111111 when an op has no explicit colour

Lesson worth remembering: a scene icon can be invisible even when its ops exist and sit inside the frame. `drawScene` used to do `ctx.strokeStyle = o.color`; with `o.color` undefined the assignment is ignored and the canvas keeps the previous stroke colour, which on the page is the very light grid colour (rgba(0,0,0,0.035)). The icon was therefore painted almost white. Never rely on the canvas state: default the colour on every drawing path.

`vertical/wb-vertical.js` is the 9:16 and 1:1 renderer. Its `MODES` block holds the frame geometry for both shapes, including the subtitle baseline that keeps the last line above the bottom 20% of the frame.

## Deploy status: published (2026-12-06)

The live page https://mahmoudabdalpaqy.github.io/whiteboard-studio/ now serves the fixed build. Checked from the internet, not from a local folder:
- served size 43,778 bytes (raw `index.html` on main, same size), md5 `16eacec6a70a59178815afa4552b4634`
- contains `strokeStyle=o.color||'#111111'` once, and no trace of the old `circlePts(1170` list layout
- a frame rendered inside the published page itself shows the browser icon above the centered Amiri title, the red rule, centered bullets and the progress bar

The one difference from `site/index-single.html` (43,776 bytes, md5 `faf7396f76fde629f1130e6321d4df35`) is a single leading space the GitHub web editor added when the content was pasted. Nothing else differs.

How it was published, and why this route: no git remote and no credentials here, and the GitHub web upload page accepted the file without staging it. So the route was the web editor: open `index.html`, paste the whole `site/index-single.html` content, commit. GitHub refused that commit with "A file with the same name already exists", so the content went in under a temporary name `index-v9.html`, and a rename to `index.html` from the file's own page completed the change. The temporary copy was then deleted, so the public repo holds a single `index.html`. No token was created.

If this ever has to be redone: the paste step works by writing the file content into the editor's `.cm-content` element with `execCommand('insertText')`; a plain form fill does not reach CodeMirror.
