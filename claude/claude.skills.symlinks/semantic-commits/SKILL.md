---
name: semantic-commits
description: Groups all uncommitted or unpushed changes into logical semantic commits. Use when the user asks to "commit everything", "create semantic commits", "commit what's changed", or similar. Reads the full diff, groups changes by concern, and creates one well-scoped commit per group.
---

# Semantic Commits

Group the working tree into one commit per concern.

## Process

### 1. Survey

Run in parallel:

```bash
git status --short
git diff --stat HEAD
git log --oneline -10
```

Read the full diff of every file whose change isn't obvious from its name (`git diff HEAD -- <file>`). Treat already-staged files as part of the working tree: unstage them (`git reset -q`) so each group is staged by you.

### 2. Learn the repo's commit vocabulary

Allowed types come from the repo, not from this skill. Check `commitlint.config.*` (and the extended preset's `type-enum`), then `CLAUDE.md`, then `git log` for the scopes in use. Without any of these, use the Angular types: `build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.

### 3. Group by concern

One concern, one commit. Generated or derived files (lock files, regenerated project files) get their own commit. A file touching two concerns goes with the more significant one, and the body names both.

Done when every changed file belongs to exactly one group.

### 4. Write each message

```
<type>(<scope>): <imperative summary, under 72 chars>

<body: why this change exists, what was broken or decided. 2–5 lines.>

<attribution line, if the session supplies one>
```

- Body explains the why ("fixes X by doing Y"), never a list of files.
- Skip the body only when the change is self-evident.
- End with the attribution line the session's instructions specify, and omit it when none is given.

### 5. Commit each group by path

Name the paths on the commit itself so it contains exactly them, whatever else is staged:

```bash
git add <paths>
git commit -m "$(cat <<'EOF'
type(scope): summary

Body.
EOF
)" -- <paths>
```

If a hook rejects the message, fix the message and re-run the same command; the staged state is unchanged. If signing fails, report it and stop. Never bypass hooks or signing.

### 6. Verify

```bash
git log --oneline --stat -<n>
git status --short
```

Each commit lists only its group's files, and the tree is clean.

## Guardrails

- Create new commits; leave existing ones alone. Only your own unpushed commit from this run may be undone, to fix a grouping mistake.
- Warn the user about `.env`, secrets or credential files, and leave them uncommitted.
