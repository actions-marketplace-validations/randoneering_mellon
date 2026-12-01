<p align="center">
  <img src="media/mellon.png" alt="mellon logo" width="240">
</p>

<h1 align="center">mellon</h1>

> “Speak, friend, and enter.”
>
> J. R. R. Tolkien, *The Fellowship of the Ring*

mellon means “friend” in Sindarin.

mellon is a GitHub Action that reviews new issue and pull request descriptions.
AI-assisted code is welcome, but contributors should describe their work in their own words.
mellon scores the title and description after removing fenced code and blockquotes.

mellon uses [aicomment](https://git.sr.ht/~kqr/aicomment), created by [Christoffer Stjernlöf (kqr)](https://xkqr.org/profile), for its classifier and model.
Thanks to Christoffer for making this work available.
You can try the [aicomment detector](https://xkqr.org/aicomment/) and read his posts on [Claude comment detection](https://entropicthoughts.com/ai-comment-classifier) and the [improved AI code comment detector](https://entropicthoughts.com/better-ai-comment-classifier).

The score is a fallible signal, not proof of AI authorship.
The current model was trained on code comments and has not been calibrated for issues or pull requests.
I plan to train and tune the model using pull requests and comments to better fit the submissions mellon reviews.
The fixed cutoff is **0.80**, including scores equal to 0.80.

## Set up the Action

1. Make sure your repository can access mellon and allows GitHub Actions to run.
2. Add the workflow below as `.github/workflows/mellon.yml` in your repository.
3. Replace `REPLACE_WITH_REVIEWED_40_CHARACTER_COMMIT_SHA` with a reviewed mellon commit SHA.
4. Start with `mode: observe` and review the results before enabling enforcement.

```yaml
name: mellon
on:
  issues:
    types: [opened]
  pull_request_target:
    types: [opened]
permissions:
  issues: write
  pull-requests: write
concurrency:
  group: mellon-${{ github.repository }}-${{ github.event.issue.number || github.event.pull_request.number }}
  cancel-in-progress: false
jobs:
  moderate:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Review submission
        uses: randoneering/mellon@REPLACE_WITH_REVIEWED_40_CHARACTER_COMMIT_SHA
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          mode: observe
          allowlist: '["dependabot[bot]"]'
          review-label: 'true'
```

Replace the example allowlist with the exact GitHub logins you want to skip, or omit it to review every author.
For forked pull requests, `pull_request_target` runs the trusted base-repository workflow.
Do not check out or run pull request code in this job.
mellon runs on Node 24 and requires a non-root runner.

### Modes and inputs

| Input | Default | What it does |
| --- | --- | --- |
| `token` | None | GitHub token with issue and pull request write permissions. |
| `mode` | `enforce` | `observe` labels flagged submissions; `enforce` responds and closes them after confirming each step. |
| `allowlist` | `[]` | JSON array of exact account logins to skip. |
| `response` | Packaged message | Literal comment text used in enforcement mode. |
| `auto-close` | `'true'` | `'false'` posts the enforcement response without closing the issue or pull request. |
| `review-label` | `'true'` | Shared across modes. `'false'` disables automatic review labeling. |

Both modes apply only `mellon: review` to eligible submissions at or above the cutoff by default.
Observation mode does not comment or close submissions.
With automatic labeling enabled, mellon also attempts to create the three outcome labels so they appear in the label picker.
Existing labels keep their color and description; newly created outcome labels have distinct colors and short descriptions.
Outcome-label setup failures do not block moderation.
The job summary reports incomplete setup and asks maintainers to create missing outcome labels manually.

### Review labels

| Label | Applied by | Meaning |
| --- | --- | --- |
| `mellon: review` | mellon | Flagged and waiting for maintainer review. |
| `mellon: reviewed-human` | Maintainer | Assesses the description as human-like. |
| `mellon: reviewed-ai` | Maintainer | Assesses the description as AI-like. |
| `mellon: reviewed-unsure` | Maintainer | Cannot confidently assess the description. |

After review, remove `mellon: review` and add exactly one outcome label.
Labels describe the maintainer's fallible assessment of the text, not the contributor or verified authorship.
They are visible to anyone who can see the issue or PR.
mellon never applies outcome labels, reacts to label changes, or swaps labels automatically.
Any outcome label prevents a rerun from reapplying `mellon: review` or closing the item, including with `review-label: 'false'`.
Outcome-label checks ignore capitalization and preserve existing label names.
It does not suppress an enforcement response if no matching bot response exists.

Find pending reviews in both states:

| Search | Typical use |
| --- | --- |
| `is:open label:"mellon: review"` | Observe mode or enforce with `auto-close: 'false'`. |
| `is:closed label:"mellon: review"` | Default enforce mode. |
| `label:"mellon: review"` | All pending items; remove the default `is:open` filter. |

Manual closes and reopens can change state, so check both queues.
Set `review-label: 'false'` to disable automatic label creation and application in either mode, and therefore automatic label-based metrics.
Observe mode with labeling disabled still reports flagged submissions without GitHub reads or writes.
Existing labels and past items are not migrated.
Maintainers can replace retired labels manually after reviewing each item.

### Review metrics

Count items across open and closed states: `P` = pending `review`, `H` = `reviewed-human`, `A` = `reviewed-ai`, and `U` = `reviewed-unsure`.

| Metric | Formula |
| --- | --- |
| Pending | `P` |
| Total flagged | `P + H + A + U` |
| Reviewer-assessed precision | `A / (A + H)`; report `U` separately. |
| Unsure-inclusive lower bound | `A / (A + H + U)`; counts every unsure as a miss. |

A zero denominator means unavailable, not zero precision.
Counts assume each flagged item has exactly one pending or outcome label; overlapping, removed, or manually added labels distort results.
These estimates cover reviewed flagged submissions, not recall or missed detections below the fixed `0.80` cutoff.
Reviewer error and selection bias limit interpretation; label names record neither mode nor score.
See [metric limits and an example](docs/moderation.md#review-metrics).

### Enforcement and reruns

Enforcement mode confirms a response first, applies `mellon: review` by default, then follows the existing auto-close setting.
Set `review-label: 'false'` to disable automatic labeling in either mode.
If the pending review label cannot be created or applied, the confirmed response remains partial work and mellon does not close the item; a later run reconciles GitHub state before retrying, without blindly reposting the response.
Optional outcome-label provisioning does not gate closure.
Unreadable current outcome labels prevent pending-label writes and closure.
The Action reports `commented` when it confirms the response but does not close the submission.
It reuses a matching bot response on reruns rather than posting a duplicate.
Changing `auto-close` affects later runs: turning it off does not reopen a closed item, and turning it on can close an eligible open item without an outcome label after reusing its response.
mellon appends the score and detector details to the response.
An empty `response` uses the packaged message.
The cutoff is fixed and cannot be configured through an Action input.

mellon only handles opening events; it does not scan existing submissions.
See [workflow configuration](docs/configuration.md) for input limits and [moderation and reruns](docs/moderation.md) for failure and retry behavior.
A separate guided CLI can select issues and PRs from a repository with configurable counts, or accept individual URLs and URL-list files, then train and evaluate a personalized classifier locally.
It does not change this Action.
See [personalized detection experiments](docs/personalized-detection.md).

## Build and test

### Prerequisites

Run from the root of a trusted Git checkout with its committed `dist/` files present.
Use Linux x86-64, Node 24, npm, and Git; the root dependencies explicitly include the platform-specific `@esbuild/linux-x64` package, so the locked install is not promised to work on other platforms.
The clean-output comparison below also needs Bash, GNU diffutils, and coreutils (`mktemp`, `mv`, and `sha256sum`).
You need writable checkout and temporary storage, plus npm registry access or enough cached packages for both installs.
Install development dependencies too: do not use production-only installs or an environment that omits dev dependencies.
No moderation token or live GitHub writes are needed.

Record the starting revision, tool versions, and working-tree status:

```bash
git rev-parse HEAD
node --version
npm --version
git status --short --untracked-files=all
```

Node patch and npm versions are not pinned by this repository; include the actual versions in your evidence.
Both `package-lock.json` and `detector/package-lock.json` are required.
In particular, `scripts/build.mjs` reads dependency licenses from the detector installation, even though some dependencies also exist at the root.

### Release checks

Run this fail-fast Bash block in CI order, retaining the transcript and exit status:

```bash
(
  set -eu
  node -e 'if (process.versions.node.split(".")[0] !== "24") process.exit(1)'
  npm ci --ignore-scripts
  npm ci --prefix detector --ignore-scripts
  npm run verify:assets
  npm run test:build
  npm test
  npm run test:parity
  npm run build
  test -z "$(git status --porcelain --untracked-files=all -- dist)"
  npm run validate:release
)
```

Keep the suites sequential and do not delete the committed distribution before this sequence.
The test runners serialize files because build-safety tests rewrite `dist/` while other tests read it.
The Git status guard detects staged, unstaged, deleted, and untracked distribution changes; if it fails, record `git status --short --untracked-files=all -- dist` for diagnosis.
The build produces the bundled Action, scorer, detector assets, metadata, and third-party notices in `dist/`.
Include those files in a release commit when required by a source change; the Action does not install packages or download models at runtime.

### Reproduce from an empty output path

The normal build overlays `dist/`, so an obsolete committed file can survive and leave Git status clean.
Check separately that the entire distribution can be rebuilt from an absent output path.
Use the explicit intended trusted commit, including its committed distribution, not an unspecified branch head or a source-only candidate awaiting generated files.
This procedure checks that selected commit, not uncommitted edits in your current checkout.

Capture a terminal transcript for the whole procedure. Replace the placeholder below with the intended revision before running it from the repository root in Bash:

```bash
revision='REPLACE_WITH_INTENDED_COMMIT'
(
  set -eu
  sha=$(git rev-parse --verify --end-of-options "${revision:?supply a revision}^{commit}")
  node -e 'if (process.versions.node.split(".")[0] !== "24") process.exit(1)'
  run=$(mktemp -d)
  echo "Evidence directory: $run"
  echo "Revision: $sha"
  node --version
  npm --version
  git worktree add --quiet --detach "$run/checkout" "$sha"
  cd "$run/checkout"
  mv dist "$run/committed-dist"
  npm ci --ignore-scripts
  npm ci --prefix detector --ignore-scripts
  npm run build
  test -f dist/index.mjs
  test -f dist/scorer.mjs
  test -f dist/detector/provenance.json
  sha256sum "$run/committed-dist/index.mjs" dist/index.mjs
  sha256sum "$run/committed-dist/scorer.mjs" dist/scorer.mjs
  diff -qr --no-dereference "$run/committed-dist" dist > "$run/dist.diff" || {
    result=$?
    cat "$run/dist.diff"
    exit "$result"
  }
  echo "PASS: rebuilt dist matches committed dist"
)
```

Record the subshell's exit status immediately (for example, `echo "$?"` in the calling shell), before running another command.
Retain the transcript, resolved full SHA, versions, exit status, entrypoint hashes, and `dist.diff` in the printed evidence directory.
A passing comparison requires a successful build, matching hashes for each entrypoint pair, and an empty whole-directory diff.
GNU diff exit status 1 means changed, missing, or extra paths; record each path. Other errors leave verification incomplete.
If failure occurs before a diff or evidence directory exists, record that stopping point rather than claiming a comparison result.

After recording the result, return to the original repository root and remove only the newly created disposable checkout with `git worktree remove --force /printed/evidence/directory/checkout`, substituting its actual printed path.
Keep the sibling `committed-dist`, transcript, and comparison evidence; do not remove other worktrees or the evidence directory.

`verify:assets` checks detector asset integrity; `test:parity` checks source scoring against reference fixtures.
`validate:release` checks Action/template metadata and selected distributable files.
Neither parity nor release validation establishes byte-for-byte distribution equality: the Git status guard and the separate empty-output, whole-directory comparison serve that purpose.

### Report results and stopping points

Stop at the first failure; do not continue and imply the sequence passed.
The execution report must include:

- The revision and environment, initial working-tree status, commands actually run, their exit statuses, and sanitized evidence for any missing prerequisite or first failed command.
- Any human intervention, or explicitly “none.”
- Each retry command, what changed before retrying, and its result, or “not attempted.”
- Every changed, missing, or extra generated path when comparison fails.
- Qodo review evidence (review ID, covered patch or commit, result, and finding dispositions), or the precise stopping point if review is unavailable or incomplete. Report review separately from build reproducibility.

Distinguish observed results from proposed commands, mocked test coverage, and unverified live behavior.
Do not include credentials, private submission text, or raw API responses in shared evidence.
Do not hand-edit generated output, update lockfiles, or regenerate parity fixtures to force checks to pass.
A distribution mismatch is an investigation result, not permission to expand a documentation-only task.
These instructions are not evidence of execution or publication readiness; final publication still needs the applicable build, artifact, signature, and head checks.

Repository maintainers can use the [isolated n8n build runner](docs/n8n-build-runner.md) to test approved source commits and export generated bundles without giving the runner publication credentials.
The experimental [offline T3 Code worker bootstrap](docs/factory-worker.md) documents a separate, restricted T3 Code/Pi environment; it does not enable the issue factory.

## Security and operations

The Action and its dependencies share a process and can access its token.
Use only the permissions the workflow needs, and review the source and release files before updating the pinned SHA.
See [dependency trust](docs/dependencies.md) and [classification limits](docs/classification.md) for details.

Concurrent runs serialize per repository and item, but they do not guarantee exactly-once execution.
A comment can remain if a later closure fails.
Reopening an item alone does not exempt it from a rerun of its original event; an outcome label prevents renewed pending labeling and closure.
To roll back, pin a previously reviewed commit or disable the workflow; existing comments and closures remain.
