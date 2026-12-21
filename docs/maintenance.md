# Automated Maintenance

MaintainedMost is maintained by
[vibeci-freehand](https://github.com/vibeci/vibeci-freehand), with no human in
the loop. Nothing in this repository runs the maintenance agent; an external
host does, using the configuration in vibeci-freehand's
`examples/maintainedmost.env`. This page describes what the repository
provides for it and what it may change.

## Maintenance Loop

Every hour the host:

1. Runs `scripts/check-upstream.sh` for server, Calls and transcriber in a
   clean container. If every component reports `unchanged` or `held`, the pass
   ends with no agent run.
2. Otherwise starts a Freehand agent in a credential-free container, with the
   task "update this to latest and push to prod". For this fork, *latest* means
   the pins in [`upstream.env`](../upstream.env), not an upstream branch. The
   agent moves the pins with `scripts/bump-pins.sh` to the newest releases the
   holds and caps allow, and rebases each `patches/` series onto its new pin.
3. Re-runs the offline gate (the Python and Node suites under `scripts/tests/`)
   on the result in a shallow single-commit clone, as CI checks it out.
4. Pushes the result to `vibeci/update` and opens a PR as `vibeci-viber[bot]`.
   The branch ruleset requires a PR and the three Build contexts, with zero
   approving reviews. The host merges the PR once those checks pass. If they
   fail, the next pass resumes from the PR branch with the failing checks
   named.

Unfinished work carries over between passes, so a large rebase can take more
than one pass.

## Release Automation

When pin changes, or changes to shipped content (`patches/`, the
Containerfile, `config/`, `brand/`), land on `main`, the Tag Release workflow
tags the next version and the Release workflow builds, publishes and promotes from the tag.
`scripts/next-version.sh` computes the version: a server major bump rolls our
major, a server/Calls minor bump rolls our minor, and anything else, including
patch-only changes, rolls patch.

The tag push uses a GitHub App installation token, because tags pushed with
`GITHUB_TOKEN` deliberately do not trigger other workflows. One-time setup:
add `VIBECI_APP_ID` (the App's numeric id) and `VIBECI_APP_PRIVATE_KEY` (its
PEM) as repository secrets. Until both exist, the tag step skips with an
annotation instead of failing. To tag a custom version, dispatch Tag Release
with an explicit version. The first time a brand-new package name is
published, its visibility still has to be set by hand in the package settings
UI; there is no API for it.

## Automatic Scope

- Server updates stay within the pinned major release. Major upgrades need a
  baseline, including database migrations and compatible toolchains.
- Calls follows the newest release in the major line allowed by
  `CALLS_MAJOR` that is compatible with the pinned server. Missing or
  malformed compatibility metadata fails rather than counting as approval.
  Calls v2 (LiveKit) is out of scope until this stack deploys LiveKit.
- The recorder version follows the selected Calls manifest, and its image is
  digest-pinned.
- The transcriber stays pinned while `TRANSCRIBER_HOLD=1`. See `upstream.env`.
- Every update advances the Calls bundle version (`CALLS_VERSION`)
  monotonically.
- Patches are never dropped silently. A patch that is obsolete because
  upstream now does the same thing is removed in its own commit, which says why.
- Go and Node versions move only when a new pin requires it.
