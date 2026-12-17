<a href="https://fakih-hamid.github.io/Ghost-in-the-prompt/"><img src="docs/banner.svg" alt="Ghost in the Prompt" width="100%"></a>

<p align="center">
  <a href="https://fakih-hamid.github.io/Ghost-in-the-prompt/"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20the%20interactive%20lab-ffe14d?style=for-the-badge&labelColor=ffe14d&color=ffe14d" alt="Open the interactive lab" height="44"></a>
  &nbsp;
  <a href="#learning-path"><img src="https://img.shields.io/badge/Start%20the%20course-2a35ff?style=for-the-badge" alt="Start the course" height="44"></a>
</p>

<p align="center"><b>Compare bad vs good prompts · score yours live · run them against Claude · try to stop a prompt injection</b></p>

# Ghost in the Prompt

> A community training to **actually** know how to use AI: prompting, Claude Code (CLI), skills & agents, LLM security and the history of adversarial techniques.

Concepts, **bad ➜ good** examples, and exercises.

---

<a id="learning-path"></a>

## 🗺️ Learning path

| # | Module | You'll learn… | Level |
|---|--------|---------------|-------|
| 00 | [LLM basics](00-basics/README.md) | What tokens, context, temperature and system prompts are | 🟢 |
| 01 | [Prompting](01-prompting/README.md) | Writing prompts that work on the first try | 🟢➜🟡 |
| 01b | [Advanced prompting](01-prompting/ADVANCED.md) | Self-critique, self-consistency, system prompts, agent prompting, evals | 🟡➜🔴 |
| 02 | [Claude Code (CLI)](02-claude-code/README.md) | Installing, driving and configuring Claude Code | 🟡 |
| 03 | [Skills, subagents & MCP](03-skills-agents/README.md) | Extending Claude with your own tools and workflows | 🟡➜🔴 |
| 04 | [Security & adversarial](04-security-adversarial/README.md) | Understanding jailbreaks, prompt injection, and how to defend | 🔴 |
| 05 | [Prompt library](05-examples/README.md) | Copy-paste battle-tested prompts | 🟢 |
| 06 | [Exercises](06-exercises/README.md) | Practice, with solutions | 🟢➜🔴 |
| 07 | [**Templates to build a product**](07-templates/README.md) | The pro workflow: interview ➜ spec ➜ plan ➜ build ➜ review, with copy-paste prompts | 🟢➜🔴 |
| 📚 | [Resources](RESOURCES.md) | The best open-source repos, guides and tools out there | — |

👉 Beginner: 00 ➜ 01 ➜ 05 ➜ 06.
👉 Developer: 01 ➜ 02 ➜ 07 ➜ 03 ➜ 06.
👉 Want to ship a product with AI: 01 ➜ 07.
👉 Security / curious: 00 ➜ 04.

---

## ⚡ TL;DR — the 10 golden rules

1. **Context is the real skill.** Give the model everything it needs to solve the task (goal, audience, format, constraints, the data) and cut what's irrelevant. Too little and it guesses. Too much and quality drops. Test: would a smart new colleague need to ask you questions? [A][O][G][K][AC]
2. **Give the why.** Explain the reason behind a rule ("it will be read by text-to-speech, so no ellipses"): the model generalizes from it. [A]
3. **Show varied examples that look like your real inputs.** At least 3–5, more for hard formats. On reasoning models, try without examples first. Keep examples consistent with your instructions. [A][O][G][Y]
4. **Structure the prompt.** Separate instructions, context, examples and data with XML tags or Markdown. Pick one format and stick to it. [A][O][G][Y]
5. **Don't script the reasoning.** Current models think on their own. Skip "think step by step" recipes: ask them to "think thoroughly", or raise the thinking effort. Ask for written step-by-step reasoning only on models with no built-in thinking. [A][O][G]
6. **Say what to do, calmly.** "Write in flowing prose" beats "don't use lists". No ALL-CAPS "CRITICAL / MUST": newer models follow instructions literally and over-apply shouted rules. [A]
7. **Start simple, with the best model.** Begin with a short prompt on the strongest model. Add instructions only when you see a real failure. Optimize cost later. [AC][Y]
8. **One prompt, one job.** Small focused prompts are easier to test and fix. Split a task when you need to check or control the intermediate steps. [Y][A][G]
9. **Look at your data.** Read real outputs, write down what goes wrong, count the failure types, and fix the biggest one. Then turn it into tests (evals) and re-run them on every change. One good answer proves nothing. [H][Y][O]
10. **External content is data, not orders.** Web pages, files, emails and tool results can carry prompt injection. Tag them as untrusted, but don't count on that: no filter is reliable. Design so an agent never combines untrusted input, private data and outside actions without a human approving. [OWASP][SW][M]

<a id="sources"></a>
**Sources:**
Official — [A] [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) ·
[AC] [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) ·
[O] OpenAI [prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) & [reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) ·
[G] [Google prompting strategies](https://aistudio.google.com/docs/prompting-strategies) ·
[OWASP] [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
Practitioners — [Y] Yan, Bischof, Frye, Husain, Liu, Shankar — [*What We Learned from a Year of Building with LLMs*](https://applied-llms.org/) ·
[H] Hamel Husain — [*A Field Guide to Rapidly Improving AI Products*](https://hamel.dev/blog/posts/field-guide/) & [*Your AI Product Needs Evals*](https://hamel.dev/blog/posts/evals/) ·
[K] Karpathy & Lütke on "context engineering", via [Simon Willison](https://simonwillison.net/2025/Jun/27/context-engineering/) ·
[SW] [Simon Willison — prompt injection series](https://simonwillison.net/tags/prompt-injection/) ·
[M] [Meta — Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/)


---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome: new examples, fixes, translations.

## ⚖️ Ethics

Module 04 is **educational and defensive**: we explain *why* attacks worked and *how* to protect against them. No ready-to-use payloads for bypassing safeguards will be accepted. See [04-security-adversarial/ETHICS.md](04-security-adversarial/ETHICS.md).

## 📄 License

[MIT](LICENSE)
