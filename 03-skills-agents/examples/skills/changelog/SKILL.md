---
name: changelog
description: Generates a CHANGELOG entry from git commits since the last tag. Use when the user asks for a changelog, release notes, "what changed since the last version", or is preparing a release.
---

# Changelog

## Steps

1. Find the latest tag: `git describe --tags --abbrev=0`
2. List commits since then: `git log <tag>..HEAD --pretty=format:"%s (%h)"`
3. Classify each commit:
   - `feat:` ➜ **Added**
   - `fix:` ➜ **Fixed**
   - `perf:` / `refactor:` ➜ **Improved**
   - `chore:` / `ci:` / `docs:` ➜ skip unless relevant to users
4. Rewrite each line for an **end user** (not a developer): what changes for them.
5. Add the entry at the top of `CHANGELOG.md` using the format below.

## Format

```markdown
## [X.Y.Z] — YYYY-MM-DD

### Added
- Export invoices as PDF from the dashboard.

### Fixed
- The cart total no longer shows NaN when the cart is empty.
```

## Rules
- Suggest the version number (semver) but **ask for confirmation** before writing.
- No commit hashes in the final text.
- If a commit is unclear, ask rather than make things up.
