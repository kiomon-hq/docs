# Release standard

Production is `main`, published automatically by Cloudflare Pages. `develop` is
the integration branch; release candidates live on `release/1.<minor>`. There is
no staging environment, so the PR into `main` is the last review before publish.

## Versioning

- The site version is `package.json` (`1.0.0` today); tags are annotated
  `vMAJOR.MINOR.PATCH` on `main`.
- Feature releases are cut from `develop` as `release/1.<minor>`; patch releases
  stay on the existing release branch.
- Tags are immutable; never move or force-push one.

## Checklist

1. Cut `release/1.<minor>` from `develop`; only release fixes land on it.
2. Update `CHANGELOG.md` and `RELEASE_NOTES.md`; the notes include the pages
   changed and any URL/slug movement.
3. Open the PR from the release branch to `main`; CI must pass both the build and
   the sidebar check.
4. Merge; the Pages deploy runs automatically from `main`.
5. Tag `vX.Y.Z` on the merged commit and publish the GitHub Release from
   `RELEASE_NOTES.md`.
6. Verify `https://docs.kiomon.com` and the changed pages; record the deployment
   and the live URL in `RELEASE_NOTES.md`.
7. Merge `main` back into `develop`; remove the release worktree.

## Hotfix and rollback

A hotfix branches from the production tag, opens a PR to `main`, is tagged as a
patch, and is cherry-picked back to `develop`. For a bad deploy, use Cloudflare
Pages' previous deployment (or revert the commit on `main` through a PR) and
re-verify the live URL; there is no database migration in this repository.
