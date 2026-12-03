# workflow-check

A reusable GitHub Actions workflow that checks pull requests and pushes of
flakeyard repositories and of projects generated from flakeyard templates. A
repository calls it as the last job of its check workflow. It builds the checks
of the repository's flake on every system the flake declares, after checking its
`flake.lock`, checks what only the event and the GitHub API can tell, such as
the title of a pull request, and ends with one job whose check,
`check / required`, is the only required status check of the repository.

## Usage

Call it from the check workflow, here `test.yaml`, as the last job, with the id
`check` and no `name:`, so that its final check is `check / required`:

```yaml
# .github/workflows/test.yaml
name: test

on:
  pull_request:
    types: [opened, synchronize, reopened, edited] # edited: the title check
  push:
    branches: [main, "release/v*"]
  schedule:
    - cron: "23 4 * * 1"
  workflow_dispatch: # dispatched checks of release pull requests
  merge_group: # the merge queue

permissions: {}

concurrency:
  group: test-${{ github.ref }}
  # A title or description edit must not cancel a long run, and a run of the
  # merge queue is never cancelled.
  cancel-in-progress: >-
    ${{ github.event_name == 'pull_request'
        && github.event.action != 'edited' }}

jobs:
  install: # the repository's own jobs, as many as it needs
    name: install
    runs-on: ubuntu-24.04
    permissions:
      contents: read
    steps: [...]

  check:
    needs: [install] # every other job of the workflow
    # Dispatched runs post their final status on every outcome.
    if: ${{ !cancelled() || github.event_name == 'workflow_dispatch' }}
    uses: flakeyard/workflow-check/.github/workflows/check.yaml@<commit> # v0.1.0
    permissions:
      actions: read # own job name and the jobs of the run
      contents: read # repository files through the contents API, checkout
      pull-requests: read # the title of the pull request
      statuses: write # commit statuses of dispatched runs
    with:
      needs: ${{ toJSON(needs) }}
```

The caller must:

- list every other job of the workflow in the `needs` of `check` and pass
  `needs: ${{ toJSON(needs) }}`, also without other jobs, when it is `{}`; a job
  that is missing there is still running when `required` reads the jobs of the
  run, and fails it;
- let no job depend on `check`;
- run `check` with
  `if: ${{ !cancelled() || github.event_name == 'workflow_dispatch' }}`: a pull
  request run cancelled by a newer push leaves no result, and a dispatched run
  reports one on every outcome;
- trigger on `merge_group` and not cancel a `merge_group` run in progress
  ([FY-0041][fy-0041]);
- not cancel a run in progress for the `pull_request` action `edited`.

Require the check `check / required` with GitHub Actions as its source in the
rulesets of the repository. Reference the workflow by full commit SHA, as above.

An atom tests its checks against the current branches of its upstreams in the
runs of its `schedule`
([FY-0038](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0038-roll-out-the-atoms.md)):
it passes `override-inputs` in those runs and `{}` in every other one.

```yaml
check:
  # needs, if, uses and permissions as above
  with:
    needs: ${{ toJSON(needs) }}
    override-inputs: >-
      ${{ github.event_name == 'schedule'
          && '{"nixpkgs": "github:NixOS/nixpkgs/nixos-26.05"}'
          || '{}' }}
```

## Checks

- **Flake lock.** In every flake job, right after Nix is installed and before
  the flake is evaluated, [action-flake-lock][action-flake-lock] checks
  `<flake>/flake.lock`, and also the root `flake.lock` when the flake is below
  the root, such as `./dev`, and the root has one: every flakeyard input is
  locked to the commit of a release `vX.Y.Z` of the major version its `ref`
  names, no source is locked twice unless it is in `allow-duplicates`, and every
  input of the root is pinned as
  `git+https://github.com/<owner>/<repo>?ref=<ref>&rev=<commit>&shallow=1`.
  Unless `nixpkgs-eol` is `false`, it also checks the end of life of the nixpkgs
  branch of every input of the root: it warns from 30 days before it, and after
  it fails runs of the caller's `schedule` event and warns in every other run.
  The action builds its own tools and evaluates only its own flake. It reports
  every problem in the job summary and as annotations, once per system, and
  fails the job; the flake checks still run. With `flake-lock: false` or
  `flake: ""`, which also leave out the end of life, or `nixpkgs-eol: false`,
  the job `meta` emits a notice instead.
- **Flake checks.** On every system of `systems`, the job
  `flake (<system>, <runner>)` checks out the repository, installs Nix with
  [action-setup-nix](https://github.com/flakeyard/action-setup-nix), checks that
  Nix builds for the runner's own system, that the systems the flake declares in
  `checks`, `packages`, `apps`, `devShells` and `formatter` are exactly those of
  `systems`, that the flake evaluates (`nix flake check --no-build`) and that it
  has the checks of `expect-checks`. Nix reads `flake.lock` as committed and
  never updates it: a lock file that is missing or lacks an input fails. It then
  builds every check of its system and lists the result of each in the job
  summary. Every Nix command that reads the flake overrides the inputs of
  `override-inputs`, and the job lists them in a notice and above the table of
  its job summary; `flake.lock` stays as committed and is checked as in every
  other run. With `flake: ""` there are no such jobs.
- **Flake apps.** After the checks, also when they failed, each flake job runs
  the apps of `apps` of its system in their order, each with `nix run` from the
  root of the checkout, so that an app of `./dev` checks the files of the whole
  repository, and lists the result of each in the job summary. They run with the
  committed `flake.lock` and without `override-inputs`, with `GH_TOKEN` and
  `GITHUB_TOKEN` set to the token of the job, which can only read the
  repository, such as for the rate limits of lychee. An app that the flake does
  not have fails the job before any app runs; an app that fails fails it after
  the others ran. An empty `apps`, the default, runs none and emits a notice;
  apps with `flake: ""` fail the job `meta`, since no flake job would run them.
- **Pull request title.** It follows Conventional Commits:
  `<type>[(<scope>)][!]: <description>`, with a type of `pr-title-types` and a
  scope of lower-case letters, digits and `._/-`. The title is read from the
  API, so a rerun after a fix of the title passes. A dispatched run checks every
  open pull request of its branch; pushes and scheduled runs have no title to
  check.
- **Renovate configuration.** `renovate.json` exists at the root, no other
  Renovate configuration does (`renovate.json5`, `.renovaterc*`,
  `.github/renovate.json*`, `.gitlab/renovate.json*`, the key `renovate` of
  `package.json`), and its `extends` lists a preset of a repository of
  `renovate-presets`.
- **Release tags.** Every preset in an `extends` of `renovate.json` and the
  template of every `.copier-answers*.yml` at the root is pinned to a tag
  `vX.Y.Z` of an immutable GitHub release: `github>owner/repo#vX.Y.Z`, and
  `_src_path` on GitHub with `_commit: vX.Y.Z`. Presets of other sources and
  templates outside GitHub fail, unless their repository is in `allow-unpinned`.
  Built-in presets of Renovate are versioned with Renovate and are not checked.
- **Configuration files of atom tools.** With `forbid-tool-configs: true`, no
  entry exists at a standard root path of the configuration of an atom tool,
  such as `.github/actionlint.yaml` or `.github/zizmor.yml`, or of its ignore
  file, such as `.prettierignore`: the default configuration of the atom
  applies, and an exception is an inline comment of the tool, such as
  `# zizmor: ignore[<audit>]`. The paths are listed, grouped by atom, in
  [`tool-configs/scripts/step/paths.txt`](.github/actions/tool-configs/scripts/step/paths.txt).

Repository files are read through the contents API at the checked commit; only
the jobs that build the flake check out the repository, and only the check of
`flake.lock` reads files of that checkout: the lock that Nix then uses, and the
root lock. A check that is switched off by its input succeeds with a notice.

## Inputs

- `needs` (required): `toJSON(needs)` of the calling job.
- `caller-may-skip` (default `[]`): JSON array of the ids of the caller's jobs
  that may be skipped; any other skipped job fails `required`. The jobs of the
  run are matched to these ids by name, so a job that may be skipped has no
  `name:` or a name equal to its id.
- `flake` (default `.`): the flake whose checks are built, `.` or a path below
  the repository, such as `./dev`. `""` builds none.
- `systems` (default x86_64-linux on `ubuntu-24.04` and aarch64-linux on
  `ubuntu-24.04-arm`): JSON array of `{"system": ..., "runner": ...}`, a runner
  for every system the flake declares.
- `expect-checks` (default `[]`): JSON array of the checks the flake must have.
- `override-inputs` (default `{}`): JSON object of the inputs of the root of the
  flake to override in the flake jobs and their flake references, such as
  `{"nixpkgs": "git+https://github.com/NixOS/nixpkgs?ref=nixos-26.05&shallow=1"}`.
  A name has the form `^[A-Za-z_][A-Za-z0-9_-]*$`, and a reference starts with
  `git+https://` or `github:` and has no whitespace or control characters;
  anything else fails the flake jobs before Nix runs. The caller chooses the
  runs that override, such as those of its `schedule`.
- `apps` (default `[]`): JSON array of the names of apps of the flake to run in
  the flake jobs, such as `["markdown-links"]`. A name has the form
  `^[A-Za-z0-9_][A-Za-z0-9_.+-]*$`; anything else fails the flake jobs before
  Nix runs. The caller chooses the runs that run them, such as those of its
  `schedule`:
  `${{ github.event_name == 'schedule' && '["markdown-links"]' || '[]' }}`.
- `extra-substituters`, `extra-trusted-public-keys` (default `""`): binary
  caches besides `cache.nixos.org`, passed to action-setup-nix.
- `timeout-minutes` (default `60`): timeout of each flake job.
- `pr-title` (default `true`): check pull request titles.
- `pr-title-types` (default
  `feat fix docs chore ci refactor test build perf revert`): the allowed types,
  lower-case words separated by single spaces.
- `renovate-config` (default `true`): check `renovate.json`.
- `renovate-presets` (default `[]`): JSON array of `owner/repo` whose presets
  `renovate.json` must extend; empty allows any preset.
- `release-tags` (default `true`): check that presets and templates are pinned
  to immutable releases.
- `allow-unpinned` (default `[]`): JSON array of `owner/repo` whose presets and
  templates are not checked.
- `flake-lock` (default `true`): check `flake.lock` with action-flake-lock.
- `allow-duplicates` (default `[]`): JSON array of the normalized sources that
  each checked `flake.lock` may lock more than once, such as
  `github.com/nixos/nixpkgs` or `github.com/<owner>/<repo>?dir=<dir>`, for
  example a second nixpkgs for a broken tool. The root lock of a flake below the
  root, which an atom ships to projects, needs none: a source that its inputs
  lock twice becomes one node with `follows` in the root `flake.nix`.
- `nixpkgs-eol` (default `true`): check the end of life of the nixpkgs branches
  of `flake.lock` with action-flake-lock.
- `forbid-tool-configs` (default `false`): fail on configuration files of atom
  tools at their standard root paths. flakeyard's own repositories switch it on
  ([FY-0037](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0037-atoms-ship-default-configs-that-projects-replace.md));
  other projects may replace the default configurations of the atoms and leave
  it off.

The workflow takes no secrets and has no outputs.

## Permissions

The calling job must grant `actions: read`, `contents: read`,
`pull-requests: read` and `statuses: write`:

- `actions`: the name of the job that reports the result and the jobs of the
  run;
- `contents`: repository files through the contents API, and the checkout of the
  flake jobs;
- `pull-requests`: titles of pull requests;
- `statuses`: commit statuses of dispatched runs. In pull requests from forks,
  the token is read-only; statuses are posted only on `workflow_dispatch`.

The checks of release tags and of `flake.lock` read releases with the same
token, so they see only the repositories the token can read: a release of a
private repository of another owner reads as missing.

## Behaviour

- **Events.** `pull_request`, `push`, `schedule`, `workflow_dispatch` and
  `merge_group`; any other event, such as `pull_request_target`, fails. On
  `merge_group`, the title check reads the number of the queued pull request
  from the merge queue branch, `gh-readonly-queue/<base>/pr-<number>-<sha>`, and
  checks the title that pull request has now, since the queue squashes with the
  title at merge time; a branch of another form fails.
- **Required.** The job `required` fails unless every job in `needs` and every
  job of the workflow succeeded, or was skipped and may be. Jobs of the caller
  and of the workflow are told apart (`caller.<id>` and `check.<id>`), so a
  caller job may have the id of a job of the workflow. It also reads the jobs of
  the run attempt, which must list `required` itself: a job other than those of
  the workflow that has not completed is missing from `needs`, and one that
  failed, or was skipped and may not be, fails `required`, listed or not. A
  caller job named like `check / lint` is checked as any other. After **Re-run
  failed jobs**, the attempt lists every job, the reused ones with their earlier
  result.
- **Dispatched runs.** Check runs of runs started by `workflow_dispatch` do not
  count for the required checks of a pull request, so such runs post the result
  as a commit status of the same name on the checked commit: `check / pending`
  posts `pending`, and `required` posts `success` or `failure`, also when the
  run was cancelled. The context is the name of the job, read through
  `job.check_run_id`, with its last part replaced by `required`. Other runs post
  no status.
- **Order.** The checks start only after the caller's own jobs, and a dispatched
  run shows `pending` only when `check` starts; a run that never reaches `check`
  posts no status, which leaves the pull request blocked. An edit of a pull
  request runs the whole check workflow again, since the title is checked on
  `edited`.

## Requirements

GitHub-hosted Ubuntu runners, x86_64 and arm64: the steps that call the API use
their `bash`, `gh`, `jq` and GNU coreutils (`base64`, `mktemp`). Every job
starts [lib-actions][lib-actions], which fails the job on any other runner.

## Development

Open the repository in its dev container,
[`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json), with
"Reopen in Container" in VS Code or `devcontainer up --workspace-folder .`.
`direnv` loads the development shell of [`flake.nix`](flake.nix) through
[`.envrc`](.envrc) ([FY-0012][fy-0012]): [atom-workspace][atom-workspace] joins
the tools of the atoms and `jq` and mikefarah `yq` for `tests/run.sh`, and
installs the git hooks each time the shell starts. The container runs
`devcontainer-setup` when it is created ([FY-0042][fy-0042]): it allows the
shell, fails when the shell or its git hooks are broken, and makes git record
worktrees by relative paths. Create worktrees inside the workspace with
`git worktree add .worktrees/<name>` and work in them from the same container;
git on the host must be 2.48 or newer to use them. Run `direnv allow` once in
every worktree, and run `direnv block` before you check out a branch you do not
trust, since entering the directory runs that branch's shell hook. Commit inside
the container, whose Nix store has the tools of the hooks. The checks below,
such as `nix flake check`, run in it as in CI; tools that the shell does not
have come from nixpkgs, such as `nix run nixpkgs#reuse`. Nix on the host works
as well: `direnv allow` or `nix develop` gives the same shell.

The workflow in [`.github/workflows/check.yaml`](.github/workflows/check.yaml)
only composes steps. Each step's logic is a small composite action in
[`.github/actions`](.github/actions), released together with the workflow and
referenced with `$/`:

- `preflight`: the event of the caller, from a list of supported events;
- `pr-title`: the title of the pull request, of the queued pull request of a
  merge group, or of every open pull request of a dispatched branch, read from
  the API;
- `renovate-config`: `renovate.json`, the only Renovate configuration, extends a
  preset of the given repositories;
- `release-tags`: every Renovate preset and Copier template is pinned to the tag
  of an immutable GitHub release;
- `tool-configs`: no configuration file of an atom tool exists at a path of its
  `paths.txt`;
- `flake-lock-notice`: a notice in `meta` when the check of `flake.lock` or its
  check of the end of life of nixpkgs is switched off, or there is no flake;
- `flake-lock-inputs`: the lock file of the flake, the root lock file of a flake
  below the root, and `allow-duplicates` as the newline list of
  action-flake-lock;
- `flake-checks`: the flake evaluates and its checks build natively, on runners
  for exactly the systems it declares;
- `flake-apps-input`: `apps` is a list of app names, and empty when there is no
  flake;
- `flake-apps`: the apps of `apps` exist and succeed, run from the root of the
  checkout;
- `context`: the context of the commit status, from the name of the job that
  runs it, read through `job.check_run_id`;
- `commit-status`: the commit status of a run started by `workflow_dispatch`;
- `required`: the verdict over the jobs of the caller and of the workflow,
  cross-checked against the jobs of the run attempt; its rules are the named
  `def`s of `required/verdict.jq`.

Each job that runs these actions calls [lib-actions][lib-actions] once, as its
first step after the checkout if it has one, and passes its output `path` to
each of them as the input `shell-lib`, which the action gives to its script as
`SHELL_LIB`; the actions do not call the library themselves
([ADR-0003](docs/adr/records/0003-shell-library-and-end-of-life.md)).

Each action has one step, which runs its script `scripts/step/<action>.sh`
through `run-step.sh` of the library, with only the variables that its run line
names ([ADR-0004][adr-0004]): earlier steps of the job cannot run code in it
through `BASH_ENV`, exported functions or `BASH_SOURCE`. The script runs the
tools of the runner, `SYSTEM_PATH` of `env.sh`; `flake-checks` and `flake-apps`
run the `nix` that `job_tool` of `env.sh` finds on the `PATH` of the job.

The scripts of the actions source modules of the library from `SHELL_LIB`:
`report.sh` reports errors, notices and lines of the job summary, escaping the
text it is given, `github/api.sh` calls the GitHub API and tells a missing
resource from an error, `github/contents.sh` reads repository files at the
checked commit and `github/forms.sh` holds the form of repository names and
lists of them. Helpers that only this repository uses are in `lib`:
`lib/github/jobs.sh` reads the name of a job and the jobs of a run attempt,
`lib/github/directory.sh` lists a directory at the checked commit,
`lib/flake.sh` holds the form of the input `flake`, `lib/apps.sh` that of the
input `apps`, `lib/outputs.sh` the forms of systems and output names, the `nix`
of the job and the names of an output of the flake, for `flake-checks` and
`flake-apps`, and `lib/renovate.sh` reads presets of a Renovate configuration.

`tests/run.sh` tests the scripts with the harness and the stubs of `gh`, `date`
and `sleep` in `internal/testing/` of the library, and the stub of `nix` in
`tests/bin`; the suites in `tests/unit` mirror the actions and the helpers and
share the helpers of this repository in `tests/lib`. The static tests of the
workflows and actions run on `workflow.sh` of `internal/testing/`.
`tests/unit/workflows/check.sh` checks the jobs of the workflow: their
permissions, references, conditions, which of them may be skipped and how they
pass the library to the actions; `tests/unit/workflows/check-self.sh` checks
that the repository's own CI calls the workflow as every caller must. They read
the workflows with mikefarah `yq` v4, which GitHub-hosted runners have, and fail
without it. The tests need the library at the commit that `check.yaml` pins:
`checks.unit` of the flake fetches it, and a direct run takes it from
`SHELL_LIB`, such as `SHELL_LIB=<checkout> tests/run.sh`.

The tests run each script as its step does, with `run_step` of
`internal/testing/consumer/step.sh` of the library: through `run-step.sh` of a
copy of the library with only the variables of its run line, which they read
from its `action.yml`. `run_hostile` runs it once more with `BASH_ENV`, exported
functions and `BASH_SOURCE` that must run nothing.

The repository checks itself with
[`check-self.yaml`](.github/workflows/check-self.yaml), which calls the workflow
of the same commit through `$/`, so a pull request is checked by its own
version. Its job `fixtures` runs `flake-checks` and `flake-apps` on the flakes
in `tests/fixtures/flakes`, one of them with an input overridden by a revision
of this repository on GitHub; the step may fail, and the next step checks that
it failed exactly for the fixtures that must fail, so the run stays green. The
flake of the repository runs the tests as `checks.unit`, and the checks of the
atoms: [atom-nix][atom-nix] lints the Nix files with statix, deadnix and its
relative paths hook (`checks.nix`), [atom-shell][atom-shell] lints the scripts
with shellcheck (`checks.shell`), [atom-markdown][atom-markdown] lints the
Markdown files with markdownlint and checks their links inside the repository
with lychee (`checks.markdown`), [atom-text][atom-text] checks the spelling of
every file with typos and its line endings, final newline and trailing
whitespace with editorconfig-checker (`checks.text`),
[atom-data-formats][atom-data-formats] lints the YAML, JSON and TOML files with
yamllint, biome and taplo and the metadata of the actions and of Renovate with
check-jsonschema (`checks.data-formats`), nixfmt, shfmt, prettier and taplo
check the formatting through treefmt (`checks.treefmt`),
[atom-workflows][atom-workflows] lints the workflows and actions with actionlint
and zizmor (`checks.workflows`), and [atom-workspace][atom-workspace] checks
that no forbidden tool configuration files are committed
(`checks.workspace-tool-configs`, [FY-0044][fy-0044]). The weekly run of
`check-self.yaml` also checks every link of the Markdown files and runs the
audits of zizmor that need the network, with the apps `markdown-links` and
`workflows-online`. Before a pull request, run `nix flake check` and
`reuse lint`. The repository releases itself with
[workflow-release](https://github.com/flakeyard/workflow-release) through
[`release.yaml`](.github/workflows/release.yaml), whose release pull requests
are checked by a dispatched run of `check-self.yaml`. The end of life of the
nixpkgs branch is checked by the weekly run of `check-self.yaml`, as in every
caller. The design of the workflow is recorded in
[ADR-0001](docs/adr/records/0001-check-pull-requests-and-pushes.md), the check
of `flake.lock` in [ADR-0002](docs/adr/records/0002-check-flake-lock.md) and the
overridden inputs and the check of configuration files of atom tools in
[ADR-0005](docs/adr/records/0005-override-inputs-on-a-schedule-and-forbid-configuration-files.md)
and the apps in
[ADR-0006](docs/adr/records/0006-run-apps-of-the-flake-on-request.md), under
[`docs/adr`](docs/adr); the rules for callers are those of
[FY-0034](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0034-check-every-repository-with-workflow-check.md);
both follow
[FY-0009](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0009-ci-on-runners.md)
and
[FY-0030](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0030-actions-workflows-and-release-bot.md).

## Bootstrap

Following
[FY-0022](https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0022-bootstrap.md),
this repository checks itself with its own workflow, but some of its checks are
not released yet. Until they are:

- REUSE runs locally before every pull request; an atom will provide it.

## License

[MIT](LICENSE).

[action-flake-lock]: https://github.com/flakeyard/action-flake-lock
[lib-actions]: https://github.com/flakeyard/lib-actions
[atom-data-formats]: https://github.com/flakeyard/atom-data-formats
[atom-markdown]: https://github.com/flakeyard/atom-markdown
[atom-nix]: https://github.com/flakeyard/atom-nix
[atom-shell]: https://github.com/flakeyard/atom-shell
[atom-text]: https://github.com/flakeyard/atom-text
[atom-workflows]: https://github.com/flakeyard/atom-workflows
[adr-0004]:
  docs/adr/records/0004-run-the-steps-of-internal-actions-through-run-step-sh.md
[atom-workspace]: https://github.com/flakeyard/atom-workspace
[fy-0012]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0012-develop-in-container.md
[fy-0042]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0042-set-up-the-dev-container-with-one-command-and-keep-worktrees-inside-it.md
[fy-0044]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0044-forbid-tool-configs-in-atom-workspace.md
[fy-0041]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0041-merge-through-the-merge-queue.md
