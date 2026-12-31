# Release Guide

How a new version of `@softwarity/geojson-editor` reaches npm.

## Releasing

1. Describe every change under `## NEXT RELEASE` in `RELEASE_NOTES.md`. Never write a version heading or bump `package.json` by hand.
2. Push to `main`. The `main.yml` workflow builds, tests and packs the package, then waits on the job **Release (approve to publish)**.
3. Open that run in the **Actions** tab, **Review deployments**, tick `release` and approve. The comment says the bump:

| Comment | Bump | For |
|---------|------|-----|
| *(empty)* or `patch` | 1.0.0 → 1.0.1 | Bug fixes |
| `minor` | 1.0.0 → 1.1.0 | New features, backwards compatible |
| `major` | 1.0.0 → 2.0.0 | Breaking changes |

Not approving costs nothing: the next push to `main` replaces the waiting run. A commit whose message contains `[skip release]` offers no release. To get a run without a push: **Actions → Build softwarity/geojson-editor → Run workflow** on `main`.

## What the release job does

1. Checks that `main` is still the tested commit (documentation aside) and that npm trusts this workflow, before anything is tagged.
2. Bumps `package.json`, renames `## NEXT RELEASE` to the new version, reopens an empty one, commits and tags `v<version>` ([`softwarity/release-flow`](https://github.com/softwarity/release-flow)).
3. Publishes to npm the very package the run tested, with its provenance.
4. Creates the GitHub Release from the notes.

Only this job can create a `v*` tag.

## No npm token

npm trusts this repository's `main.yml`, in the `release` environment: npmjs.com → package → Settings → Trusted publishing. No secret has to be renewed.

## Troubleshooting

- **"has no trusted publisher"**: the trust is missing on npmjs.com, or it expired before its first use. Create it again with repository `softwarity/geojson-editor`, workflow `main.yml`, environment `release`, then re-run the job. Nothing was tagged.
- **"main is at … but this run tested …"**: `main` moved since. Approve the run of the latest commit.
- **The tag exists but npm does not have the version**: publish by hand from a checkout of the tag. Do not approve another release.

## Checking

```bash
npm view @softwarity/geojson-editor version
```

Right after a release, npm can take a few minutes to serve the new version.
