---
name: changelog-generator
description: "Generates user-facing changelogs from git commit history by categorizing changes and rewriting technical messages into clear release notes. Use when the user asks for a changelog, release notes, version summary, CHANGELOG.md, version notes, what's new, release summary, or diff summary."
---

# Changelog Generator

Generate structured, user-facing changelogs from git commit history. The skill retrieves commits, categorizes them by type, filters out noise, and rewrites technical messages into clear release notes.

## Workflow

Follow these steps in order:

### 1. Retrieve Commits

Determine the commit range from the user's request and run the appropriate git command:

```bash
# Commits since a date
git log --oneline --since='2024-03-01'

# Commits between two tags/versions
git log v1.0.0..v2.0.0 --oneline

# Commits in the last 7 days
git log --oneline --since='7 days ago'

# All commits since last tag
git log $(git describe --tags --abbrev=0)..HEAD --oneline
```

### 2. Parse and Categorize

Map each commit to a changelog category using the conventional commit prefix:

| Prefix | Category |
|--------|----------|
| `feat:` | New Features |
| `fix:` | Bug Fixes |
| `perf:` | Performance Improvements |
| `docs:` | Documentation |
| `BREAKING CHANGE:` or `!:` | Breaking Changes |
| `refactor:`, `test:`, `ci:`, `chore:` | Internal (exclude by default) |

For commits without conventional prefixes, read the diff with `git show --stat <sha>` and categorize by the files changed and the nature of the modification.

### 3. Filter Noise

Remove commits that do not belong in a user-facing changelog:

- Merge commits (`Merge branch ...`, `Merge pull request ...`)
- CI-only changes (commits touching only `.github/`, `.circleci/`, `Jenkinsfile`)
- Pure refactors with no behavior change
- Dependency-only bumps (unless they fix a security vulnerability)
- Commits that were later reverted in the same range

For squashed commits, treat the squash message as the single entry; do not expand individual sub-commits.

### 4. Rewrite to User-Friendly Language

Transform each remaining commit into a concise, non-technical description:

- Replace jargon with plain language (e.g., "hydration mismatch" → "page loading error")
- Lead with the user benefit, not the implementation detail
- Collapse related commits into a single entry when they address the same feature or fix

### 5. Format Output

Structure the final changelog in Markdown using the category headings from step 2. Include the version or date range at the top.

## Worked Example

**Raw git log output:**

```
a1b2c3d feat: add team workspace support
d4e5f6a feat: add keyboard shortcut overlay
7g8h9i0 fix: handle oversized image uploads gracefully
b1c2d3e fix: use UTC for scheduled post timestamps
e4f5g6h fix: correct notification badge counter
i7j8k9l perf: batch file sync operations
m0n1o2p refactor: extract sync module
q3r4s5t ci: add lint step to pipeline
u6v7w8x docs: update API reference
```

**Generated changelog:**

```markdown
# Updates - Week of March 10, 2024

## ✨ New Features

- **Team Workspaces**: Create separate workspaces for different
  projects. Invite team members and keep everything organized.
- **Keyboard Shortcuts**: Press ? to see all available shortcuts.
  Navigate faster without touching your mouse.

## 🔧 Improvements

- **Faster Sync**: Files now sync 2x faster across devices

## 🐛 Fixes

- Fixed issue where large images wouldn't upload
- Resolved timezone confusion in scheduled posts
- Corrected notification badge count
```

Note: the `refactor:`, `ci:`, and `docs:` commits were excluded from the user-facing output. The `perf:` commit was placed under Improvements.

## Edge Cases

- **No conventional prefixes in the repo**: Fall back to diff analysis. Group by area of the codebase (e.g., "API", "UI", "Backend") instead of commit type.
- **Squash-merge workflow**: Use the PR title and body (via `gh pr list --state merged`) as the primary source instead of individual commits.
- **Monorepo**: Scope the log to the relevant package path: `git log -- packages/foo/`.

