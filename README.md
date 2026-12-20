# The ECB Digital Euro Informer

One key takeaway on the ECB digital euro, every weekday.

Takeaways are written by bot Lagarde. Not legal advice.

`posts/YYYY-MM-DD/post.md` is the source of truth. `scripts/build_site.py` regenerates the HTML, `posts/posts.json`, and `posts/featured.json` from those files. The front page shows the newest takeaway first; Next steps through every older archived takeaway in a stable pseudo-random order.

The weekly True/False test lives at `test/`. `test/questions.json` holds the 10 claims. Running `scripts/build_site.py` keeps the **Take a Test!** button on the front page and rebuilds `test/index.html` from that JSON.

Saturday 3 October 2026 is a one-off first takeaway (`posts/2026-10-03/post.md`). Ongoing weekday posts start on Monday 5 October 2026.

If `posts/` has no `post.md` files, the homepage and archive say that weekday posts start on Monday. That note is not a takeaway.

## Daily update

1. Add `posts/YYYY-MM-DD/post.md` with front matter and a body:

```markdown
---
date: YYYY-MM-DD
lens: Banks
headline: Headline of the takeaway
source: ""
---

Body of the takeaway, in markdown.
```

`lens` is the audience. Use one of:

- Banks
- Payment service providers
- Corporate treasurers
- Credit institutions

The 3 October 2026 post uses Credit institutions.

Leave `source` as `""` when there is no source. The body may use paragraphs, **bold**, *italic*, and [links](https://example.com).

2. Rebuild:

```bash
python3 scripts/build_site.py
```

3. Commit the new `post.md` and the generated files: `index.html`, `archive/index.html`, `posts/YYYY-MM-DD/index.html`, `posts/posts.json`, `posts/featured.json`, and `test/index.html`.

## Weekly test update

1. Replace the 10 claims in `test/questions.json`. Keep this schema:

```json
{
  "updated": "YYYY-MM-DD",
  "credit": "bot Lagarde",
  "questions": [
    { "claim": "...", "answer": true, "explanation": "..." }
  ]
}
```

Each `answer` is `true` or `false`. Each question also needs a brief `explanation` shown after the test when that claim is answered wrong. There must be exactly 10 questions.

2. Rebuild with `python3 scripts/build_site.py`.

3. Commit `test/questions.json` and the generated `test/index.html`. Daily post rebuilds also refresh `test/index.html`, so the weekly file stays in the same build.

Links are relative so the site works at `https://arttuahola-beep.github.io/ecb-digital-euro-informer/`.

## GitHub Pages

The site is published from the `main` branch, folder `/` (repository root). `.nojekyll` is included so GitHub Pages serves the generated HTML as static files.
