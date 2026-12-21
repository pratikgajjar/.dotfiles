---
name: blog-md2html
description: "Render one Markdown file as a single self-contained HTML page in the backend.how blog theme (CSS, fonts and images inside the file, no header/footer/analytics), for sharing on Slack or mail. Use for any request to share, preview or export a draft, post or note as a themed HTML file."
---

# Markdown -> one themed HTML file

`md2html` builds a throwaway Hugo site against `~/ambitious/go-backend.how`,
so the page matches a published post. The repo and `hugo` must be present.
Output is one file: no server, no network, no site chrome.

```bash
cd ~/ambitious/go-backend.how
make html file=draft.md theme=jade     # builds bin/md2html, writes draft.html
bin/md2html -watch -open draft.md      # rebuild on save
export MD2HTML_ROOT=~/ambitious/go-backend.how   # to run from elsewhere
```

Flags: `-theme` `-o` (`-` = stdout) `-fonts=false` (140 KB -> 20 KB) `-full`
(keep header/footer/share) `-toc=false` `-meta=false` `-raw` `-watch` `-open`
`-v` `-keep`. Run `bin/md2html -h`; details in `tools/md2html/README.md`.

Front matter is optional. Missing `title` comes from the first H1 (removed
from the body), `date` from the file, `theme` defaults to `sand`, `math` turns
on when the body holds `$$` or `\(`. Sibling files travel with the page.

## Rules

- One theme per article: check `data/themes.yaml` and the table in `AGENTS.md`
  before reusing a theme a post already owns.
- Never hand-write preview HTML — the theme stays the single source of truth.
- Mermaid and math load from a CDN, so they need network at view time. Say so
  when you hand over the file.
- Check the result: `cdp open file:///path.html` (`cdp nav` refuses `file://`),
  and use a new file name per rebuild or the browser shows the cached page.
- `no hugo.toml above <dir>` -> pass `-root`. Build error -> rerun with `-v`.
  Unthemed output -> the theme name is not a key in `data/themes.yaml`.
