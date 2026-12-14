---
name: new-project
description: Scaffold a web or Apple app project: trunk repo, CLAUDE.md, CODING_STANDARDS.md, headless `verify`, GitHub issue config.
disable-model-invocation: true
---

# New project

Scaffold a repo that works with the Matt Pocock engineering skills out of the box. This replaces running `/mattpocock-skills:setup-matt-pocock-skills`: it writes the same files, with this answer set pre-chosen:

- **Issue tracker:** GitHub Issues
- **Triage labels:** the five canonical names
- **Domain docs:** single-context

The workflow is one PR per GitHub issue, merged into `trunk`. Agents verify their work headlessly, so the user's machine stays free while they build.

## 1. Gather

Ask one question at a time, leading with the recommended answer:

- **Name and location.** Default: `~/Projects/<name>`.
- **Stack.** Web, Apple app, or other.
- **Web:** the framework. No default; ask.
- **Apple app:** platforms (iPhone, Mac, or both; recommended: both) and the bundle identifier prefix (default `com.<github-owner>`). The app is SwiftUI.
- **GitHub remote.** Recommended: private repo via `gh`. If declined, the tracker becomes local markdown and no labels are created.

Done when all are answered.

## 2. Scaffold

In the new directory:

1. `git init -b trunk`.
2. `.gitignore` for the stack, plus `.DS_Store`. Apple adds `*.xcodeproj`, `.build/`, `.swiftpm/`, `build/`, `DerivedData/`, `xcuserdata/`, `Config/Local.xcconfig` and `*.p8`, since XcodeGen generates the project and signing overrides stay local.
3. `README.md` with the name and a one-line description.
4. `CLAUDE.md` with these sections (code rules live in `CODING_STANDARDS.md`, step 3):
   - **Overview**
   - **Common Commands**, led by `verify` (step 4)
   - **Commit Conventions**, copied from `~/.dotfiles/CLAUDE.md`
   - **Workflow**: every GitHub issue gets its own branch and PR, the PR body says `Closes #<n>`, and PRs merge into `trunk`
   - **Verification**: agents prove their work with `verify` and headless tests, so the user's machine stays free.
5. `commitlint.config.js` copied from `~/.dotfiles/commitlint.config.js`. The stack file in step 4 wires it to a commit hook.

Done when `git status` lists only these files.

## 3. Coding standards

Create `CODING_STANDARDS.md` at the repo root, where `/code-review` looks for it. Write this:

```markdown
# Coding standards

Judgement-call rules, enforced at review by `/code-review`.

Mechanical rules (a banned API, an import shape, a formatting pattern) belong in the linter, typechecker or CI config, where a check enforces them. Add a rule here only when no check could.

## Rules

- Match the surrounding style in the file you are editing.
- Name domain concepts with the terms in `GLOSSARY.md`.
```

Done when the file exists and `CLAUDE.md` contains no code rules.

## 4. Headless verification

Give the project one command, `verify`, that exits non-zero on any failure and needs no display, prompt or open window. Read the file for the chosen stack and follow it:

- **Web:** [web.md](./web.md)
- **Apple app:** [apple.md](./apple.md)
- **Other:** no file; tell the user in the report that no `verify` exists.

Add `.github/workflows/verify.yml` running `verify` on `pull_request` and on pushes to `trunk` (`macos-latest` for Apple). Set `permissions: contents: read` and a `timeout-minutes` (15 for Apple) so a hung run can't burn minutes.

Done when `verify` exits 0 on the fresh scaffold, run from a shell where no window opens, and the message `bad message` is rejected by the commit hook.

## 5. Agent config

Find the setup skill's templates:

```bash
ls -d ~/.claude/plugins/cache/*/mattpocock-skills/*/skills/engineering/setup-matt-pocock-skills | sort -V | tail -1
```

If nothing is found, stop and tell the user to install the `mattpocock-skills` plugin.

Copy into `docs/agents/` from that folder:

| Template | Written as |
| --- | --- |
| `issue-tracker-github.md` (`issue-tracker-local.md` when no remote) | `issue-tracker.md` |
| `triage-labels.md` | `triage-labels.md` |
| `domain.md` | `domain.md` |

Leave the templates' defaults as they are, including "PRs as a request surface: no".

Add this block to the end of `CLAUDE.md`, with the one-line summaries matching what was written:

```markdown
## Agent skills

### Issue tracker

Issues live in GitHub Issues for `<owner>/<name>`, using the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
```

`GLOSSARY.md` and `docs/adr/` stay uncreated; `/domain-modeling` creates them when terms or decisions get resolved.

Done when the three files exist and `CLAUDE.md` contains exactly one `## Agent skills` block.

## 6. First commit

Commit everything to `trunk` as `build: scaffold project`.

Done when `git log` shows that one commit and the tree is clean.

## 7. Remote and labels

Skip for local-only. Otherwise show the user the exact command and run it after they confirm:

```bash
gh repo create <name> --private --source . --push
```

Then create each triage label the repo lacks with `gh label create <label>`.

Done when `gh repo view` shows the repo, `trunk` is its default branch, and `gh label list` includes all five labels.

## 8. Report

Tell the user the project is ready, name the directory, and say `/mattpocock-skills:setup-matt-pocock-skills` does not need running.
