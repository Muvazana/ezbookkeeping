
## Problem

<!-- One or two sentences: what is wrong or missing, and why it matters. -->

## Issue

<!-- `Closes #n`, or say why there is no issue. -->

## Change

<!-- What this pull request does. One topic per pull request. -->

## Upstream impact

<!-- Upstream-owned files changed (target: none), upstream views shadowed, and any schema change (target: none).
Merging an upstream release instead? Say which tag and list the conflicts you resolved. -->

## Verification

<!-- Commands you ran and their result. Say plainly what you did NOT test.
UI changes: before and after images (video for motion), uploaded to GitHub, never committed.
Bundle size change (gzip) per entry, if the build output changed. -->

## Checklist

- [ ] No schema change, or the change is additive and uses the `mvz_` prefix
- [ ] No file outside the revamp allowlist changed, or the reason is stated above
- [ ] Stock build (`npm run build`) and revamp build both pass
- [ ] Docs updated in the same change
- [ ] No secrets, personal paths or server details
- [ ] Squash merge only (merge commits only for upstream syncs into `main-revamp`)

<!-- If an agent did the work, end with the attribution line from the harness. -->
