# ACT continuous integration

This repository maintains the ACT CI router and verifier alongside ActionEngine CI.
The router runs every five minutes when ACT_CI_ENABLED is true. A manual probe only
checks App access. A forced PR number requests a retry. The verifier accepts an
exact same-repository PR head into main or the current main commit and first parent.
Only the default branch of this public repository can allocate the standard runner.

Keep the private checkout out of this repository. The scoped App token fetches
Git objects. The scanner reads changed blobs directly. Only tracked bytes enter
the test containers. Do not add public build logs, artifacts, caches or release keys.

When changing the private test recipe, review the complete diff, including all four
image digests, working directories, entrypoints and commands. Keep the hash pin in
act-verify.yml in sync with the SHA-256 of the reviewed JSON bytes. Run actionlint
on both workflows. Confirm a real private head passes before relying on the change.
On failure, use the run's check number to reproduce privately. Never print private
output to debug a public job.

To pause routing, set ACT_CI_ENABLED to false. Leave the required commit status in
place until the replacement gate has passed. Never enable private Actions as a fallback.
