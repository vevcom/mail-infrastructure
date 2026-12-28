# Releasing

**Nothing on `main` reaches production until a release names it.** Nothing is built either: Stalwart and Bulwark run
from their own images, pinned in `deploy/base`.

1. Publish a GitHub release of this repository.
2. `.github/workflows/release.yml` opens a pull request on vivat that moves two lines to the release:
   - the `ref` in `clusters/prod/mail/kustomization.yaml`, which is what runs
   - `mail=` in `clusters/prod/docs/kustomization.yaml`, which is the version of these docs that the docs server shows
3. Merging that pull request is the deploy.

The docs server is run by vivat: it holds the `docs/` of each repository at a ref, and the website shows them at `/docs`.
**The docs move with the release**, so a change to them on `main` is shown from the next release on. If vivat has no
`clusters/prod/docs/kustomization.yaml`, the workflow says so in its log and moves only the overlay.

The tag may hold only letters, digits, `.`, `_` and `-`. With any other character the workflow fails and opens no pull
request.

A release marked as a pre-release opens no pull request. It is for trying by hand.

**A new version of the `stalwartlabs/cli` image has to be written in vivat's overlay as well**, since the workflow moves
only the `ref` there, see [The images](what-runs.md#the-images).

What happens after the merge, and how to roll back, is in vivat's
[Releasing a service](https://github.com/vevcom/vivat/blob/main/docs/developers/releasing.md).

## What the workflow needs

The pull request is opened with the same GitHub App as omegaweb-next's, since a workflow's own token cannot write to
another repository. The app has to be installed on vivat, and this repository needs the variable `DEPLOY_APP_ID` and the
secret `DEPLOY_APP_PRIVATE_KEY` too.

## In development

omegaweb-next has this repository as a git submodule, and the submodule's commit is the version of the mail server in
development. It is bumped there like any dependency, and a release does not move it.

## Checks

`.github/workflows/validate.yml` runs on every pull request to `main` and on every push to it. It checks the built
manifests against their schemas, that every line of the two [plans](plans.md) is JSON, and that `dev/compose.yaml` is a
valid compose file.
`.github/workflows/docs.yml` checks these pages.
