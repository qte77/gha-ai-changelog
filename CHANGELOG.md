# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html), i.e. MAJOR.MINOR.PATCH (Breaking.Feature.Patch).

Types of changes:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

### Changed

- Dependabot opens version updates once a month, one PR per ecosystem, major versions included
- `codeql.yaml` runs on pull requests and on pushes to `main`, no longer on pushes to other branches
- CodeQL `init`, `autobuild` and `analyze` move together from codeql-action v4.39.3 to v4.39.5
  (`915412ff`). CodeQL refuses mixed versions across steps, so the three single-step Dependabot
  bumps each failed Analyze. Dependabot now groups `github/codeql-action*` into one PR
- `make setup` runs all of its steps (`setup_python`, `setup_tool TOOL=act`, `setup_tool TOOL=gh`)
  and then exits non-zero if any of them failed, following the polyforge host's `make setup`
  convention. This repo is not in the host's `config/repos.conf`, so run `make setup` by hand after
  cloning. `setup_python` installs `requirements.txt` only when that file exists
- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `publish-release.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump stops when the base branch moved after its checkout (qte77/.github#82); Release notes drop a trailing `---` separator (qte77/.github#84)
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000`
  ([env vars](https://code.claude.com/docs/en/env-vars))
- **Breaking:** GitHub Models was retired on 2026-07-30, so the action now calls a configurable LLM provider: an OpenAI-compatible API via `API_BASE` + `AI_TOKEN`, or Anthropic via `ANTHROPIC_API_KEY` (default model `claude-sonnet-5-5`). It fails fast with a clear error if neither is set.
- `MODEL` and `AI_TOKEN` are now optional and have no GitHub Models defaults
- `test-action.yaml` takes free-text `api_base`/`model` inputs and reads the `AI_API_KEY`/`ANTHROPIC_API_KEY` secrets; `models: read` permission dropped
- Release flow moved to the `qte77/.github` reusables, pinned to the v0.1.2 tag commit (`@aeef158f…  # v0.1.2`) (#42):
  `bump-my-version.yaml` calls `bump-version` (signed bump commit, bump PR), the new `tag-release.yaml` tags `vX.Y.Z`,
  publishes the Release and moves the floating major tag once the bump PR is merged to `main`, and the new
  `publish-release.yaml` re-publishes a given tag on dispatch. Tag and Release are no longer created on the unmerged bump
  branch, and a failed run no longer deletes tags.

### Fixed

- `make build_image` writes `IMAGE_TAG` to `$GITHUB_OUTPUT` also when it skips the build because
  the tag exists, so `push_image` no longer gets an empty tag (#71)
- The default `GH_USER_NAME` is the `gh` login only; it also contained the path of `gh`
- `.claude/settings.json` names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so `commit-helper` did not install
- `make` recipes stop at the first failing command (`.SHELLFLAGS := -ec`). Before, `make push_image` passed
  when the login or the push of the version tag failed, and `make build_image` passed when `docker build`
  failed
- `setup_python` and `setup_tool` (and so `make setup`) now fail when a step fails, for example when
  `python3` has no venv module or a download fails. They used to exit 0, because each recipe runs as
  one shell (`.ONESHELL`) whose status was that of its last line
- The floating `v<major>` tag moves only when the release tag is the highest `vMAJOR.Y.Z` tag, in both
  `tag-release` and `publish-release`. Re-publishing an older tag used to move it backward (since #54)
- `uv.lock` is back in step with `pyproject.toml` (`uv lock --check` passes). `requires-python =
  ">=3.13"` (the floor the committed lock already had) stops the lock from following the local
  Python, and the release workflow now relocks after each version bump (`sync_lockfile: true`)
  (qte77/.github#37).

### Removed

- `.devcontainer/`: the polyforge-orchestrator host devcontainer replaces per-repo devcontainers. A
  Codespace opened on this repo alone uses GitHub's default image and runs no setup; run `make setup`
  by hand there. Its `ACT_CONFIG=.actrc` variable is dropped: act's docs say it reads `.actrc` from
  the directory it is run in, which for `make act` is the repo root

### Security

- Pinned every remaining `uses:` ref in `.github/workflows/*` and `action.yaml` to its commit SHA (`actions/checkout@v7`, `docker/login-action@v4`, `callowayproject/bump-my-version@1.8.1`, `github/codeql-action/{init,autobuild,analyze}@v4`), required by the org's new SHA-pinning Actions policy; this also fixes the resulting `CodeQL` workflow `startup_failure`. No version changes.

---

## [1.1.0] - 2026-03-23

### Changed

- `callowayproject/bump-my-version` `@0.29.0` → `@1.2.7`
- `actions/checkout` `@v4` → `@v6` in `action.yaml`
- Bump workflow creates GitHub Release and updates floating major tag
- Cleanup script includes release deletion

### Removed

- Orphaned `summarize-jobs-reusable.yaml`

---

## [1.0.0] - 2026-03-17

### Added

- Composite action `action.yaml` with 9 inputs and branding for GitHub Marketplace
- BSD-3-Clause license (`LICENSE.md`)
- Cleanup script for failed runs (`.github/scripts/delete_branch_pr_tag.sh`)
- Bumpversion config in `pyproject.toml`
- Conventional commits template (`.gitmessage`)
- Self-test workflow `test-action.yaml` (replaces inline `generate-changelog-ai.yaml`)
- Bumpversion workflow `bump-my-version.yaml`
- Reusable job summary workflow `summarize-jobs-reusable.yaml`
- README with usage, inputs table, and permissions

### Fixed

- B1: `outputs.summary` case mismatch — use uppercase `SUMMARY`
- B2: `{{ env.PR_NUMBER }}` missing `$` — use `${{ inputs.PR_NUMBER }}`
- B3: `OUT_FILE` empty on PR trigger — inputs have defaults
- B4: `MODEL` empty on PR trigger — inputs have defaults
- B5: `PR_COMMITS` empty-check misses errors — validate with `jq -e '.[0].sha'`
- B6: Multi-line commits corrupt output — use `EOFCOMMITS` heredoc delimiter
- B7: Unescaped JSON payload — use `jq -n --arg` for safe construction
- B8: `git push` detached HEAD — push to named `BRANCH_NEW`
- B9: `test-action.yaml` missing checkout before `uses: ./` — action.yaml not found

### Changed

- Removed `languages: python` from CodeQL workflow (no Python source)
- Replaced inline workflow with `uses: ./` self-test pattern
- Removed `pip` ecosystem from dependabot (no Python dependencies)

<!-- INSERT_CHANGELOG_SUMMARY_HERE -->

---
