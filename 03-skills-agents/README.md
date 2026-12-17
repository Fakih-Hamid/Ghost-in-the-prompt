# 03 — Skills, subagents & MCP

How to **extend** Claude: teach it workflows (skills), delegate (subagents), plug it into your tools (MCP).

| Tool | What it is | When to use it |
|---|---|---|
| **CLAUDE.md** | Always-loaded context | Project rules that are always true |
| **Slash command** | Reusable prompt you trigger manually | Repeated task that *you* launch |
| **Skill** | Folder of instructions + scripts, loaded **when relevant** | Specialized know-how (e.g. generating a report in your company's format) |
| **Subagent** | A separate Claude with its own context and tools | Isolated task (research, review) without polluting your context |
| **Hook** | Script run automatically | A rule that must **always** apply |
| **MCP** | Connector to an external service | Access to GitHub, databases, Slack, Notion, a browser… |
| **Plugin** | Package bundling all of the above | Share a complete setup with your team / the community |

---

## 1. Skills

A skill = a folder with a `SKILL.md`. At startup Claude only reads the name + description, and loads the rest **only if the task matches** (*progressive disclosure* ➜ saves context).

```
.claude/skills/
└── changelog/
    ├── SKILL.md          ← instructions (required)
    ├── template.md       ← optional resources
    └── scripts/
        └── collect.sh    ← optional scripts
```

Full example: [examples/skills/changelog/SKILL.md](examples/skills/changelog/SKILL.md)

### Writing a good skill
- **The description is the trigger.** Say *what it does* AND *when to use it*, with the words a user would actually type.
- **Concise body.** Clear steps, input/output examples.
- **Scripts for deterministic work.** Anything that must be exact (parsing, math, formatting) ➜ a script, not prose.
- **Test it**: ask for things that should trigger it… and things that shouldn't.

Locations: `~/.claude/skills/` (personal) or `.claude/skills/` (project, shared).

---

## 2. Subagents

A subagent has **its own context**. It does the work and returns a summary ➜ your main context stays clean.

File: `.claude/agents/<name>.md`. Example: [examples/agents/code-reviewer.md](examples/agents/code-reviewer.md)

Usage:
```
> use the code-reviewer subagent on my changes
> launch 3 subagents in parallel: one on the frontend, one on the API, one on the DB,
  to find where we handle time zones
```

Good uses: broad codebase searches, independent reviews, parallel tasks.
Bad use: a small task you'd do in 2 commands (pointless overhead).

---

## 3. MCP (Model Context Protocol)

An open protocol to plug external tools into an LLM.

```bash
# Add an MCP server (example: GitHub)
claude mcp add github -- npx -y @modelcontextprotocol/server-github

# List
claude mcp list
```

Or in a project `.mcp.json` file shared with the team.

⚠️ **MCP security**:
- An MCP server = code running with **your** permissions. Only install trusted sources.
- Data returned by an MCP (GitHub issue, web page, email…) can contain **prompt injection** (see module 04).
- Grant minimal permissions (read-only token when possible).

---

## 4. Plugins

A plugin bundles commands + skills + agents + hooks + MCP into an installable package. Ideal to **share your setup** with the community. Command: `/plugin`.

---
➡️ Next: [04 — Security & adversarial](../04-security-adversarial/README.md)
