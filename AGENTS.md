# Repository development rules

These rules apply to every change in this repository. Keep the repository safe
for people who run its installers against real machines and real agent configs.

**Think like a maintainer.** You are responsible for the code you write and the decisions you make. Exercise independent engineering judgment. Make choices as if you will be the one maintaining, debugging, and evolving this project for years to come.

## Scope and design

- Keep the root installer language-independent. Language-specific tools belong
  under `languages/<name>/` with their own Brewfile, installer, and verifier.
- Prefer Bash, standard tools, and existing dependencies. Do not add a helper,
  abstraction, tap, or Action when the repository already has a sufficient path.
- Preserve macOS, Linux, and WSL2 behavior. A platform claim requires a runnable
  check on that platform.
- Homebrew installs must not upgrade existing formulae by default. Upgrades stay
  explicit through `--upgrade`; configuration-only work stays behind
  `--configure-only`.
- Release-binary installs (`install-binaries.sh`) must verify the GitHub SHA-256
  digest before unpacking, write only to the binary directory and the
  agent-ready state file, and send `GITHUB_TOKEN` only to `api.github.com`.
- Release-bundle installs (`install-codegraph.sh`) must verify the GitHub
  SHA-256 digest before unpacking, write only to the versioned bundle directory,
  the launcher symlink, and the agent-ready state file, and must not replace a
  `codegraph` installation they do not own.
- Archive bootstraps (`bootstrap.sh`) must verify a release archive against the
  GitHub SHA-256 digest before unpacking it, refuse a release that does not
  publish `agent-ready-vX.Y.Z.tar.gz`, and send `GITHUB_TOKEN` only to
  `api.github.com`.
- Release self-installs (`agent-ready --self-install`, passed only by
  `bootstrap.sh` for a verified release) must write only the versions directory,
  the launcher symlink, and the receipt, and must not replace a launcher they do
  not own.

## Protect user machines

- Treat changes to `install.sh`, `bootstrap.sh`, hooks, MCP configuration, and
  instruction files as security-sensitive migrations.
- CodeGraph MCP wiring stays delegated to `codegraph install`, non-interactive,
  with `--no-permissions`, and only after the managed instruction blocks have
  been validated.
- Never use `sudo`, delete unrelated user data, replace an entire existing
  config, or write outside the documented config paths.
- Preserve existing content, validate before replacing, use same-directory
  temporary files plus atomic moves, and fail closed on malformed input.
- `agent-ready update` repeats the receipt's agents, languages, and tool mode,
  and never adds agents the user did not select. Tools are upgraded only with
  `--upgrade-tools`, and an update downloads and verifies the target release
  through `bootstrap.sh` rather than reusing the tree it replaces.
- `agent-ready uninstall` removes only managed blocks, its own Cursor hook entry,
  and agent-ready's own state (receipt, languages, launcher, versions); never
  tool installs or third-party configuration. Tools are listed with their exact
  removal commands instead, and a file agent-ready created is left empty rather
  than deleted.
- Installer tests must use an isolated temporary `HOME` and fake executables.
  Never run a development test against real agent configuration.
- Keep repeated installation idempotent. Every new mutation path needs the
  smallest regression check in `test-install.sh`.
- Do not embed real or scanner-shaped credentials in tracked source. Construct
  synthetic scanner fixtures only at runtime. `.gitleaksignore` may contain
  exact reviewed fingerprints only; never add broad path, rule, or commit
  exclusions to make a scan pass.
- Security reports go through the private process in `SECURITY.md`, never a
  public issue before disclosure.

## Worktrees and branches

- Start with `rtk wt list` and confirm the current checkout is understood.
- Never develop directly on `main`. Create an isolated `codex/<short-slug>`
  worktree from the current protected `main`.
- Treat every worktree as a separate CodeGraph project. Check its status and
  initialize only that worktree when needed. This repository is mostly shell,
  YAML, and Markdown, so use `rg` directly when CodeGraph has no useful nodes.
- Preserve unrelated dirty work. Stage explicit paths, never a blind `git add -A`
  in a mixed worktree.
- Do not commit, push, merge, or release unless the task authorizes publication.

## Required local checks

Run the checks that apply to the exact candidate. The full acceptance ladder is:

```bash
rtk bash -c 'for f in ./*.sh languages/*/*.sh lib/*.sh agent-ready; do bash -n "$f"; done'
rtk shellcheck ./*.sh languages/*/*.sh lib/*.sh agent-ready
rtk actionlint
rtk gitleaks dir --redact .
rtk gitleaks git --redact .
rtk ./test-install.sh
rtk ./verify.sh
rtk env HOMEBREW_NO_AUTO_UPDATE=1 brew bundle check --file Brewfile
rtk env HOMEBREW_NO_AUTO_UPDATE=1 brew bundle check --file languages/go/Brewfile
rtk ./languages/go/verify.sh
rtk git diff --check
```

Do not claim success for a skipped, failing, or unrun applicable check. The Go
verifier may be omitted only when Go support is untouched and unavailable; say
so explicitly.

## GitHub and pull requests

- `main` is protected. Never push directly or use an administrator bypass.
- Pin every GitHub Action to a full commit SHA. Repository policy allows only
  GitHub-owned Actions; adding another publisher requires explicit approval and
  security review.
- Push the isolated branch and open a draft PR with the problem, user impact,
  exact diff scope, and validation results.
- Before merge, require terminal success for the current PR head from:
  `verify (macos-latest)`, `verify (ubuntu-latest)`, `wsl`, and
  `Analyze (actions)`.
- If `main` moves, update the branch and rerun the required checks. Never reuse
  receipts from another SHA.
- Mark the PR ready only after review of the final diff. Merge by GitHub squash
  so `main` receives one verified, signed commit with linear history.
- Feature-branch signatures are not an acceptance unit. The resulting squash
  commit on `main` must read back as GitHub `verified: true`.
- After merge, wait for the push CI on the exact new `main` SHA. Only then remove
  the remote branch and worktree.

## Releases

- Publishing a release always requires explicit user authorization.
- Use Semantic Versioning tags in the form `vX.Y.Z`. A release candidate must be
  the exact verified commit on protected `main`, with post-merge CI and CodeQL
  terminal-success for that SHA.
- Prepare a release PR that changes every public install URL and matching
  `AGENT_READY_REF` in `README.md` to the same new version. Moving `main` URLs
  are forbidden. Confirm with `rg` before merge. The same PR sets `VERSION` to
  the new version, so tag, `VERSION`, and the archive prefix agree.
- Before publishing, the draft release must carry the
  `agent-ready-vX.Y.Z.tar.gz` asset attached by the `release-asset` workflow;
  immutable releases cannot gain assets afterwards.
- Review release notes and the final tree before publishing. Do not release from
  a feature branch, dirty checkout, local-only commit, or merely green PR head.
- Immutable releases are mandatory. Publish `vX.Y.Z` against the exact accepted
  `main` SHA; never move, delete, or reuse a release tag.
- Immediately read back the release and tag through the GitHub API. The release
  must report `immutable: true`, its `agent-ready-vX.Y.Z.tar.gz` asset must be
  present with a `sha256:` digest, and the tag must resolve to the accepted SHA.
- Run the documented version-pinned `curl | AGENT_READY_REF=... bash` path in an
  isolated temporary `HOME` with fake agent executables. This validates the
  public bootstrap and archive, not just the local checkout.
- A release is complete only when the immutable tag, release readback, isolated
  install proof, and clean post-release repository state all agree.

## Stop conditions

Stop without merging or releasing when any applicable check is red or pending,
the candidate SHA changes, required GitHub protection is missing, unrelated
work is present, or the release/tag/readback identities disagree. Report the
exact blocker instead of weakening a guardrail.
