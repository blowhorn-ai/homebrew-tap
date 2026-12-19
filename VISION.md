# Vision

`homebrew-tap` exists so that a person can install Blowhorn's command-line tools with `brew` and get exactly the release Blowhorn published (e992be8, #4).
It serves people who install with Homebrew rather than npm or a download, and the release pipelines in blowhorn-ai/tells and blowhorn-ai/blowhorn that write into it (#4, #5, 6ec6683).
It owns exactly one thing: the `blowhorn-ai/tap` install path for the `tells` formula and the `blowhorn` CLI cask (e992be8, 6ec6683).

## A package copies a release and never forks it

Each package file is written by its source repo: `Formula/tells.rb` by the renderer in blowhorn-ai/tells, and `Casks/blowhorn.rb` by the desktop release in blowhorn-ai/blowhorn (e992be8, #5, 6ec6683).
Neither file is edited by hand, except to unblock an install while its source cannot publish, and that edit says why (#4).
A package pins a published release: a Git tag, an npm tarball checked against the registry's integrity hash, or a release tarball checked by its sha256 (#4, #5, 6ec6683).
The update workflow's source is `packaging/homebrew-tap/` in blowhorn-ai/tells, so a change to it starts there (e992be8).

## A version only moves forward

An npm release older than the formula, or npm's staged-publishing placeholder, leaves the formula as it is (#5).
An equal version still renders, so a re-render of the same release can replace a Git tag pin (#5).
A failed render never deletes a formula that installs (#4).

## No formula lands that brew has not installed

A formula change is committed only after `brew install`, `brew test` and `brew audit` pass on it (e992be8, #4).
Each formula's test runs the installed command, as `tells --help` printing its usage does (#4).

## No secrets and no reach into other repos

The tap's automation uses only this repo's own `GITHUB_TOKEN`, with no npm token, no personal token and no cross-repo secret (e992be8).
It reads only public sources: the npm registry and the public blowhorn-ai/tells repo (e992be8).

## Scope

The tap ships Blowhorn's own command-line tools, not other vendors' software and not the desktop app, which stays a DMG on the blowhorn-ai/blowhorn releases (e992be8, #4).
The README says what each install leaves out, such as a Homebrew `tells` that runs `--server-only` without Playwright (#4, #5).
npm stays a documented install path next to Homebrew (#5).
Repo housekeeping matches blowhorn-ai/tells, as the Slack workflow copied as is shows (#6).
Every commit carries a DCO sign-off (e992be8, #4, #5, #6).

A change aligns when it keeps a package identical to a published release, makes the workflow verify more before it commits, keeps a version from moving backwards, or makes the README say more plainly what each install does and leaves out.
A change should be resisted when it hand-edits a generated package without saying why, ships software Blowhorn does not publish, lets a version move backwards, commits a formula that brew has not installed and tested, or adds a token or a write into another repo.
