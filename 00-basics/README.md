# 00 — LLM basics

Before prompting well, understand **what you're talking to**.

## 1. What is an LLM?

A *Large Language Model* predicts **the next most likely piece of text** (token), over and over. That's it. "Reasoning", "code", "personality" all emerge from that.

Practical consequences:
- It **continues** what you give it ➜ your prompt strongly steers the output.
- It has **no memory** between conversations (unless explicit memory tools are used).
- It can produce **plausible but wrong** text (= hallucination).

## 2. Tokens

A token ≈ ¾ of an English word. `"antidisestablishmentarianism"` = several tokens.

Why it matters:
- **Limits** (context, output) and **pricing** are counted in tokens.
- Models sometimes struggle with character-level tasks (counting letters, reversing a word) because they see tokens, not letters.

## 3. Context window

Everything the model "sees" at a given moment: system prompt + history + files + your question.
- Too full ➜ it forgets / compresses the beginning.
- Important info ➜ put it **clearly**, ideally at the start or end, tagged.
- In Claude Code: `/clear` to start fresh, `/compact` to summarize.

## 4. System prompt vs user prompt

| | System prompt | User prompt |
|---|---|---|
| Role | Global frame, persona, rules | The request at hand |
| Written by | The app developer | The user |
| Example | "You are a support assistant for X. Answer in English." | "How do I reset my password?" |

In Claude Code, your `CLAUDE.md` plays a role similar to a system prompt for your project.

## 5. Parameters

- **Temperature**: 0 = deterministic and conservative, 1 = creative and varied. Code/extraction ➜ low. Brainstorming/writing ➜ higher.
- **max_tokens**: maximum response length.
- **Stop sequences**: text that stops generation.

## 6. What LLMs do well / poorly

✅ Rephrasing, summarizing, translating, coding, explaining, structuring, brainstorming, classifying.
⚠️ Long exact calculations, very recent facts, precise quotes, counting, tasks needing data it doesn't have.
➜ For the ⚠️: give it **tools** (code execution, web search, files) or the **data**.

## 7. Agents

An **agent** = an LLM in a loop that can **use tools** (read/write files, run commands, search the web) and decide the next step based on results. Claude Code is an agent. This is where prompting becomes **steering**.

---
➡️ Next: [01 — Prompting](../01-prompting/README.md)
