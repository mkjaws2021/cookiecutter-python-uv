---
name: setup-git-hooks
description: Analyzes a repository in any language and creates or updates its git hook configuration, prek.toml or .pre-commit-config.yaml, to match the tools and CI it already uses. Use when adding, updating, reviewing, or converting prek or pre-commit hooks.
argument-hint: "[prek | pre-commit] [check]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Edit
  - Write
  - Bash
---

# Setting Up Git Hooks

Write a hook configuration that runs the checks this repository already relies on. Arguments:
$ARGUMENTS

- `prek` or `pre-commit` picks the tool. Without it, follow "Choose the file".
- `check` reports what is missing or wrong and changes nothing.

Every hook must trace back to something in the repository: a config file, a declared dependency,
a script, or a CI step. Suggest other tools in the report; do not add them unasked.

## 1. Analyze the repository

Start with `git status --short`, `git ls-files`, and the contributor docs (`AGENTS.md`,
`CLAUDE.md`, `CONTRIBUTING.md`, `README.md`). Then find:

- **Existing hooks:** `prek.toml`, `.pre-commit-config.yaml`, `.pre-commit-config.yml`,
  `.husky/`, `lefthook.yml`, a `lint-staged` key in `package.json`, and
  `git config core.hooksPath`.
- **CI checks:** `.github/workflows/`, `.gitlab-ci.yml`, and similar. CI is the best evidence of
  which checks matter and the exact command for each.
- **Task runners:** `package.json` scripts, `Makefile`, `justfile`, `noxfile.py`, `tox.ini`.
  Prefer the project's own command over one you compose.
- **Languages and tools:** use the table as a starting point, not a limit.

| Found | Look for | Runner |
| --- | --- | --- |
| `pyproject.toml`, `setup.cfg` | ruff, black, isort, flake8, mypy, pyright, ty, pytest | `uv run`, `poetry run`, or none, by lock file |
| `package.json` | prettier, eslint, biome, tsc, vitest, jest | `npx --no-install`, `pnpm exec`, `yarn`, or `bunx`, by lock file |
| `Cargo.toml` | `cargo fmt`, `cargo clippy`, `cargo test` | `cargo` |
| `go.mod` | `gofmt`, `go vet`, `golangci-lint`, `go test` | `go` |
| `pom.xml`, `build.gradle*` | spotless, checkstyle, tests | `./mvnw` or `./gradlew` if present |
| `Gemfile` | rubocop, rspec | `bundle exec` |
| `*.tf` | `terraform fmt`, `tflint` | `terraform` |
| `*.sh`, `Dockerfile`, `*.md` | shellcheck, shfmt, hadolint, a markdown linter with a config file | the tool |

A language being present does not mean its tools are in use. Confirm each one is configured,
declared, or run in CI.

In a monorepo, note the directory each tool runs from.

## 2. Choose the file

Take the first rule that applies:

1. The user named a tool: use it.
2. One config already exists: update it in place, in its current format.
3. Both exist: ask which to keep. prek reads `prek.toml` and pre-commit reads the YAML, so the
   two drift apart.
4. Another hook manager is in use (Husky, Lefthook): ask before replacing it.
5. CI, docs, or dependencies mention one: use that one.
6. Otherwise: `prek.toml`.

Converting YAML to TOML has a command, `prek util yaml-to-toml`. Converting TOML to YAML is by
hand; see "Differences between the formats". Delete the old file only once the new one passes and
the user agrees.

## 3. Choose the hooks

**File checks**, cheap and useful in any repository: `trailing-whitespace`, `end-of-file-fixer`,
and `check-merge-conflict`, plus `check-yaml`, `check-toml`, or `check-json` when such files are
tracked. These are the one exception to the evidence rule.

**Project checks**, each assigned a stage by cost:

| Check | Stage |
| --- | --- |
| Formatters, linters, lock file checks | commit and push |
| Type checkers | commit and push; push only if slow |
| Unit tests | push only |
| Integration tests, builds, anything needing a network or secrets | CI only |

Time a check when unsure. Commit hooks should finish within a few seconds or people skip them.

Order them so that each sees the final files: file checks, then formatters, then linters, then
type checkers, then tests.

When updating:

- Keep existing hooks, versions, `exclude` patterns, arguments, and comments. Change only what the
  analysis shows is missing, broken, or out of step with CI.
- Ask before removing a hook or weakening one.
- Do not bump versions unless asked.

## 4. Write the configuration

Run project tools as `local` hooks with `language = "system"`, so hooks, CI, and developers share
the version the project pins.

```toml
#:schema https://www.schemastore.org/prek.json
default_install_hook_types = ["pre-commit", "pre-push"]
default_stages = ["pre-commit", "pre-push"]

[[repos]]
repo = "builtin"
hooks = [
    { id = "trailing-whitespace", priority = 0 },
    { id = "end-of-file-fixer", priority = 1 },
    { id = "check-merge-conflict", priority = 2 },
    { id = "check-toml", priority = 2 },
]

[[repos]]
repo = "local"

[[repos.hooks]]
id = "ruff-format"
name = "ruff format"
language = "system"
entry = "uv run ruff format"
types_or = ["python", "pyi"]
require_serial = true
priority = 10

[[repos.hooks]]
id = "pytest"
name = "pytest"
language = "system"
entry = "uv run pytest"
always_run = true
pass_filenames = false
stages = ["pre-push"]
priority = 20
```

The same in `.pre-commit-config.yaml`:

```yaml
default_install_hook_types: [pre-commit, pre-push]
default_stages: [pre-commit, pre-push]

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-merge-conflict
      - id: check-toml

  - repo: local
    hooks:
      - id: ruff-format
        name: ruff format
        language: system
        entry: uv run ruff format
        types_or: [python, pyi]
        require_serial: true
      - id: pytest
        name: pytest
        language: system
        entry: uv run pytest
        always_run: true
        pass_filenames: false
        stages: [pre-push]
```

Points that are easy to get wrong:

- **File names:** by default the matching files are appended to `entry`. Set
  `pass_filenames = false` for commands that take a whole project, such as `cargo clippy`, `tsc`,
  and most type checkers and test runners, or that already name a path such as `.`.
- **Filters:** a hook is skipped when no changed file matches `types`, `types_or`, or `files`.
  `types` needs every tag to match, `types_or` needs any. List a file's tags with
  `prek util identify <file>`. Use `always_run = true` for tests.
- **Shell syntax:** `entry` does not run in a shell, so `&&`, pipes, and `cd` do not work. Use the
  tool's own directory option, or a script tracked in the repository.
- **Platforms:** hooks run on every contributor's machine, Windows included. Avoid `bash -c`.
- **Regex:** quote `files` and `exclude` with single quotes in both formats, so backslashes
  survive. Exclude generated, vendored, and snapshot files.
- **Fixers:** a hook that changes files fails the run, so the user can review and stage the result.
- **Remote hooks:** pin `rev` to a tag that exists; check with `git ls-remote --tags <url>`.
  Never guess a version.

### Differences between the formats

- `repo = "builtin"` is prek only. In YAML for pre-commit, use
  `https://github.com/pre-commit/pre-commit-hooks` with a `rev`, and check that each hook exists
  there.
- `priority` is prek only. Lower numbers run first, and equal numbers run at the same time. Never
  give the same number to two hooks that change the same files. Without `priority`, hooks run in
  the order listed, as they always do in pre-commit.

## 5. Verify

Use the project's runner, for example `uv run prek`. If the tool is not installed, try
`uvx prek` or `uvx pre-commit`; ask before adding a dependency.

1. Validate: `prek validate-config prek.toml` or
   `pre-commit validate-config .pre-commit-config.yaml`. Name the file, because without it nothing
   is checked and the command still succeeds. Read the output as well as the exit code: prek only
   warns about an unknown key, so a misspelled setting still passes.

2. Check for uncommitted work with `git status --short`. Fixers rewrite files across the whole
   repository, so if there is any besides this configuration, ask before the next step.

3. Run every hook, once per stage:

   ```bash
   prek run --all-files --stage pre-commit
   prek run --all-files --stage pre-push
   ```

   With pre-commit, the option is `--hook-stage`. Only tracked files are checked, so untracked
   ones are missed.

4. Check that each hook ran. "no files to check" means a filter is wrong or the hook is not
   needed.

5. If fixers changed files, run again; the second run must be clean. A hook that still changes
   files is fighting another one, often a formatter and a linter.

When a check fails on existing code, report it. Do not disable the rule, exclude the file, or drop
the hook to get a passing run.

## 6. Report

- The file created or changed, and why that format.
- Each hook, its stage, and the evidence for it.
- Files the fixers rewrote, and failures that remain.
- CI checks with no hook and hooks with no CI check. Do not edit the CI workflow unasked.
- The install command, `prek install` or `pre-commit install`. Every clone needs it once. Run it
  only if the user agrees: it changes their `.git/hooks`.

Leave the changes uncommitted unless asked to commit.
