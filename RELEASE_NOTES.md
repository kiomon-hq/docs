# Release notes

Newest first. `CHANGELOG.md` carries the page history; this file records what
went live.

## v1.0.0 — 2026-12-02

First tagged release of the current documentation site.

- **Content:** the develop line through the protected-branch and develop-workflow
  notes, plus the deployed user documentation.
- **Production deploy:** Cloudflare Pages run `45441879838`, from `main` at
  `0ff41d5`; the workflow builds `dist/`, checks the sidebar and uploads to the
  Pages project.
- **Live:** `https://docs.kiomon.com` (200).
- **Rollback:** redeploy the previous Pages deployment, or revert the change on
  `main` through a PR.
