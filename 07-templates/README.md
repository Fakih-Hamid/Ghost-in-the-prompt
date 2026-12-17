# 07 — Templates to build a product with AI

Copy, fill the `{{blanks}}`, paste. Each template says **when** to use it and **where it comes from**.

---

## The truth about "one prompt that builds everything"

The people who build the most with AI don't start with a giant "build me the app" prompt. They split the work into a few short documents and let the AI do one step at a time:

```
Idea ──▶ Interview ──▶ SPEC.md ──▶ PLAN.md + TODO.md ──▶ Build step by step ──▶ Review against the spec
          (T1)          (T2)          (T4)                  (T5)                   (T6)
```

- **Harper Reed** (engineer, *My LLM codegen workflow*): idea honing ➜ spec ➜ step-by-step plan ➜ execution, one small step at a time.
- **Claude Code official best practices**: have Claude **interview you until it can write the spec**, then start a **fresh session** to build from `SPEC.md`, and always give it a way to **check its work**.
- **GitHub Spec Kit** (spec-driven development): constitution ➜ specify ➜ plan ➜ tasks ➜ implement. The spec says **what and why**, never how. Unclear points are marked `[NEEDS CLARIFICATION]` instead of guessed.

So the most powerful "first prompt" is the one that **makes the AI ask you questions** (T1). For a throwaway prototype, a one-shot prompt is fine: use T9.

Sources: [Harper Reed](https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/) · [Claude Code best practices](https://code.claude.com/docs/en/best-practices) · [GitHub Spec Kit](https://github.com/github/spec-kit)

---

## T1 — The interview (the real first prompt)

**When:** you have an idea, not a spec. Use it in chat or in Claude Code.

```
I want to build {{ONE-SENTENCE IDEA}}.

Interview me until you could write a complete spec for it. Ask one question
at a time and wait for my answer. When it helps, offer 2–4 options to choose
from. Cover: who the users are and what problem it solves, the core features,
what is out of scope, data and accounts, edge cases and errors, platforms and
tech constraints, and how we'll know it works.

Don't write any code. When you have enough, tell me and summarize what you learned.
```

Why it works: missing context is the #1 reason AI builds the wrong thing. Here the AI pulls it out of you.

---

## T2 — Turn the interview into SPEC.md

**When:** right after T1.

```
Compile everything we discussed into a developer-ready specification and save
it as SPEC.md with these sections:

1. Problem and goal: one paragraph.
2. Users: who they are and what they need.
3. User stories, each with acceptance criteria ("Given / When / Then").
4. Scope: what's in v1, and explicitly what's out.
5. Data: entities, fields, where it is stored.
6. Errors and edge cases: what happens when things go wrong.
7. Non-functional needs: performance, security, accessibility, privacy.
8. Testing plan: how each story will be verified.
9. Open questions: mark anything unclear as [NEEDS CLARIFICATION: ...].
   Don't guess.

Describe WHAT and WHY. Leave HOW (frameworks, code) for the plan.
```

---

## T3 — Project rules (CLAUDE.md / constitution)

**When:** once per project, before building. Keep it short: the official guidance is to include only what the AI can't learn by reading the code.

```markdown
# {{PROJECT NAME}}

{{One sentence: what it is.}} Spec: SPEC.md. Plan: PLAN.md. Progress: TODO.md.

## Commands
- Install: {{...}}
- Dev server: {{...}}
- Test (all / one file): {{...}} / {{...}}
- Typecheck + lint: {{...}}

## Rules
- Write the test first, see it fail, then write the code.
- After every change, run typecheck and the related tests. Show the command and its output.
- Keep it simple: no new dependency or abstraction without a reason written in PLAN.md.
- Never edit {{generated or frozen paths}}. Never commit secrets; .env is off limits.

## Gotchas
- {{Things the code doesn't make obvious, e.g. "amounts are in cents"}}
```

---

## T4 — The plan (PLAN.md + TODO.md)

**When:** after SPEC.md, before any code. Best with a strong reasoning model.

```
Read SPEC.md. Draft a step-by-step blueprint to build it.

Then break the blueprint into small steps that build on each other. Review the
steps: if one is too big to finish and test in one go, split it; if it's too
small to matter, merge it. Repeat until the size is right.

Rules for the steps:
- Each step ends with something working and tested. No code left unconnected.
- Write the tests for a step before its code.
- The first steps set up the project skeleton and test tooling.
- The last step wires everything together.

Save the blueprint and steps as PLAN.md (with the tech choices and why), and a
checklist of every step as TODO.md. List any spec gaps you found.
```

---

## T5 — Build kickoff (fresh session)

**When:** to start building. Open a **new** session so the context is clean.

```
Read CLAUDE.md, SPEC.md, PLAN.md and TODO.md.

Implement the next unchecked step in TODO.md, and only that step.
1. Write the tests for it first and run them: they should fail.
2. Write the code until they pass.
3. Run typecheck, lint and the full test suite. Show me the commands and output.
4. Tick the step in TODO.md and note any decision you made in PLAN.md.

If something in the spec is unclear or wrong, stop and ask me instead of guessing.
```

Then repeat: "Next step." When the context gets long, `/clear` and start again with this prompt: everything important lives in the files.

---

## T6 — Review against the spec

**When:** after a feature or before a release.

```
Use a subagent to review the current diff against SPEC.md.
Check that every requirement and acceptance criterion is implemented, and that
the edge cases listed in the spec have tests. Report only gaps that affect
correctness, with file:line. Skip style.
```

(Adapted from Claude Code's official best practices, which stress keeping "skip style".)

---

## T7 — Fix a bug

```
Bug: {{WHAT HAPPENS}}. Expected: {{WHAT SHOULD HAPPEN}}.
How to reproduce: {{STEPS}}. Where I think it is: {{FILES, if known}}.

First write a test that reproduces the bug and confirm it fails.
Then find the root cause and fix it. Don't change the test to make it pass.
Run the related tests and show the output. Explain the cause in two sentences.
```

---

## T8 — Add a feature to an existing codebase

```
I want to add {{FEATURE}} to this project.

1. Explore first: find the files and patterns related to {{AREA}}. Don't edit yet.
2. Interview me about anything unclear, one question at a time.
3. Propose a plan: files to change, approach, risks, how we'll test it.
   Wait for my OK.
4. Implement in small steps, following the existing patterns, with tests,
   running the checks after each step.
```

---

## T9 — One-shot prototype (when you DO want one prompt)

**When:** a demo, a mock-up, a landing page, a throwaway idea. Not for production.

```
Build a working prototype of {{PRODUCT}} as {{a single HTML file / a Next.js app / ...}}.

Who it's for: {{USERS}}. The one thing it must show: {{CORE FLOW}}.
Screens: {{LIST}}. Use realistic sample data, no lorem ipsum.
Style: {{MOOD, BRAND COLORS, REFERENCE}}. It must work on mobile.
Out of scope: login, payments, real backend; fake them convincingly.

When done, tell me how to run it and list what you faked.
```

---

## T10 — Run the agent alone (headless / overnight)

**When:** before launching an agent without watching it. Answer these first (from Claude Code's best practices):

```
Task: {{WHAT}}
Done means: {{CHECKABLE CONDITION, e.g. "all tests in tests/api pass"}}
How you check your work: {{COMMAND}}
You may touch: {{PATHS}}. You may not touch: {{PATHS}}.
Limits: stop after {{N}} turns or if {{CONDITION}}.
Deliver: {{a branch + PR / a report file}}, for {{WHO}} to review.
```

Tip from the same guide: try it on a few files first, see what goes wrong, fix the prompt, then run the rest.

---

## T11 — System prompt for an AI feature in your product

See [01b — Advanced prompting, §9](../01-prompting/ADVANCED.md): describe the situation, what it can and can't do, the style, and give it the knowledge base. Then read [module 04](../04-security-adversarial/README.md) before letting it touch user data or tools.

---
➡️ Back to the [learning path](../README.md#learning-path)
