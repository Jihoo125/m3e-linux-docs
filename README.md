# Materialized Linux — documentation (Zensical)

This repository is the **documentation site** for
[Materialized Linux](https://github.com/Jihoo125/m3e-linux), built with
[Zensical](https://zensical.org) (the static site generator by the Material for
MkDocs team). It **replaces the GitHub wiki** as the canonical docs; the wiki and
the [project site](https://github.com/Jihoo125/m3e-linux-site) link here.

All content lives as plain Markdown under `docs/` so it can be read on GitHub,
edited in any editor, and built into a searchable site.

## Layout

```
zensical.toml        Zensical project config (nav, theme, markdown extensions)
docs/                Markdown sources (index.md + one page per topic)
.github/workflows/   GitHub Pages deploy (build with Zensical, publish site/)
```

## Build / preview locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install zensical
zensical serve        # live preview at http://127.0.0.1:8000
zensical build        # static site into site/
```

`zensical build --strict` fails on broken internal links (useful in CI).

## Deploy (Vercel)

This repo is configured for **Vercel** (not GitHub Pages):

- `vercel.json` sets `buildCommand: pip install -r requirements.txt && zensical build --strict`
  and `outputDirectory: site`.
- Import the repo in Vercel (Framework Preset: **Other**) and deploy; every push to
  `main` redeploys. Or via CLI: `vercel --prod`.
- Published URL: `https://docs.m3e.jihoo125.it.kr/` (custom domain on Vercel).

`zensical build --strict` fails on broken internal links, so CI catches link rot.

## Relationship to the other repos

- Distribution: https://github.com/Jihoo125/m3e-linux
- Project site: https://github.com/Jihoo125/m3e-linux-site
- Docs (this repo): https://github.com/Jihoo125/m3e-linux-docs

The wiki now points here; keep edits in `docs/` rather than the wiki.

## License

MIT, matching the distribution. See `docs/license.md`.
