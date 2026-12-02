# Release notes

Newest first. `CHANGELOG.md` carries the page history; this file records what
went live.

## v1.0.0 — 2026-12-02

First tagged release of the current documentation site.

- **Content:** the develop line through the protected-branch and develop-workflow
  notes, plus the deployed user documentation.
- **Production deploy:** Cloudflare Pages run `46922575216`, from `main` at
  `d6623c4`; the workflow built `dist/`, checked the sidebar and uploaded
  `https://a71c1b0d.kiomon-docs.pages.dev`.
- **Live:** `https://docs.kiomon.com` (200).
- **Rollback:** redeploy the previous Pages deployment, or revert the change on
  `main` through a PR.
