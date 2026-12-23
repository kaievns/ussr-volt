# USSR Volt website

From `web/`, run `zola serve` to preview changes. Run `zola check --skip-external-links` and `zola build` before publishing. CI uses Zola 0.23.6.

Add a file such as `content/log/test-fit.md` with this structure.

```markdown
+++
title = "Checking the drawer fit"
date = 2026-12-23
+++

Write the entry here.
```

The home page shows the latest three entries. The build log lists all entries, newest first. Edit `content/docs.md` to replace the documentation placeholder.

In GitHub Settings → Pages, choose GitHub Actions as the source. Push changes under `web/` or to the workflow on `main`, or run **Publish website** manually.
