# 02 — Claude Code (the CLI)

Claude Code = a **coding agent** in your terminal. It reads your project, edits files, runs commands, makes commits. You **steer** it in natural language.

> ⚠️ Commands evolve fast. Official reference: https://docs.claude.com/en/docs/claude-code

---

## 1. Installation

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex

# Alternative via npm (Node 18+)
npm install -g @anthropic-ai/claude-code
```

Then, inside your project:
```bash
cd my-project
claude
```

---

## 2. First steps

```
> /init
```
Generates a `CLAUDE.md`: the project's "memory" (stack, commands, conventions). **Read it and fix it.**

Then talk to it like a developer:
```
> explain the architecture of this project
> where is authentication handled?
> add a GET /health endpoint that returns {status: "ok"}, with a test
```

---

## 3. Shortcuts & syntax to know

| Thing | Effect |
|---|---|
| `@path/file` | Mention a file in the prompt |
| `!command` | Run a shell command directly (bash mode) |
| `Esc` | Interrupt Claude |
| `Esc` `Esc` | Go back in the conversation (rewind) |
| `Shift+Tab` | Cycle modes: normal ➜ auto-accept ➜ **plan mode** |
| `Ctrl+C` (x2) | Quit |
| Drag an image | Bug screenshot / mockup to reproduce |

## 4. Useful slash commands

| Command | Use |
|---|---|
| `/init` | Create the `CLAUDE.md` |
| `/clear` | Clear the context (new task = `/clear`!) |
| `/compact` | Summarize the conversation to free context |
| `/model` | Switch model |
| `/memory` | Edit memory files |
| `/permissions` | Manage what Claude can do without asking |
| `/agents` | Manage subagents |
| `/mcp` | Manage MCP servers |
| `/hooks` | Configure hooks |
| `/resume` | Resume an old session |
| `/cost` | Session cost / usage |
| `/help` | Everything else |

From the command line:
```bash
claude -c                 # continue the last conversation
claude -r                 # pick a session to resume
claude -p "explain this bug" < error.log   # headless mode (scripts, CI)
```

---

## 5. The workflow that works: Explore ➜ Plan ➜ Code ➜ Verify ➜ Commit

❌
```
> add Stripe payments
```

✅
```
> read the files related to checkout and order management. Don't write code yet.
> [Shift+Tab ➜ plan mode] propose a plan to integrate Stripe Checkout.
  List the files to change, the risks, and how we'll test it.
> plan approved, except: use webhooks to confirm payment. Go.
> run the tests and fix whatever breaks
> make a commit with a clear message
```

**Why**: without exploring and planning, the agent rushes and makes things up. The plan lets you course-correct **before** 300 lines of code.

---

## 6. Give it a way to verify itself

The agent is **much** better when it can check its own work:
- Tests (TDD: "write the failing tests first, then the code")
- Linter / type-check
- Screenshot / browser for UI
- A bug reproduction script

✅
```
> write a test that reproduces this bug: when the cart is empty, the total is NaN.
  Check that it fails. Then fix the code until it passes. Don't modify the test.
```

---

## 7. CLAUDE.md — project memory

Loaded automatically on every session. Locations:
- `./CLAUDE.md` — shared with the team (commit it)
- `./CLAUDE.local.md` — personal, not committed
- `~/.claude/CLAUDE.md` — global, all your projects

Example: [examples/CLAUDE.md](examples/CLAUDE.md)

Rules:
- **Short and actionable.** Not a novel.
- Commands (build, test, lint), conventions, known pitfalls.
- When Claude repeats a mistake ➜ add a rule.

---

## 8. Permissions & security

- By default, Claude **asks** before editing files or running commands.
- `/permissions` or `.claude/settings.json` to allow safe commands (`npm test`, `git status`…).
- **Don't** grant broad access to destructive commands.
- Work on a **git branch**: you can always roll back.
- `--dangerously-skip-permissions`: only in an isolated container/VM, never on your personal machine with secrets.

Example: [examples/settings.json](examples/settings.json)

---

## 9. Custom slash commands

One Markdown file = one command. `.claude/commands/review.md` ➜ `/review`.

Example: [examples/commands/fix-issue.md](examples/commands/fix-issue.md)

---

## 10. Hooks

Scripts run **automatically** at specific moments (before/after a tool, at the end of a response…). Unlike an instruction in CLAUDE.md, a hook **always runs**.

Common events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SessionStart`, `Notification`.

Use cases:
- Auto-format after every edit (`PostToolUse` on `Edit|Write`)
- Block edits to `.env` (`PreToolUse`, exit code 2 = block)
- Notify you when Claude is done

Example: [examples/settings.json](examples/settings.json)

---

## 11. Pro tips

- **One task = one session.** `/clear` between unrelated topics.
- **Be precise about files**: `@src/api/user.ts` rather than "the user file".
- **Correct early.** Hit `Esc` as soon as it goes off track, instead of letting it finish.
- **Several Claudes in parallel** with `git worktree` (one per feature).
- **Headless in CI**: `claude -p "…" --output-format json`.
- **Ask it to think**: "think hard about edge cases before coding".
- **Images**: paste a Figma mockup ➜ "reproduce this UI".

---
➡️ Next: [03 — Skills, subagents & MCP](../03-skills-agents/README.md)
