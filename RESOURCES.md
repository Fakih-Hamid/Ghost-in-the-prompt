# 📚 Resources — the best of what already exists

Repos, guides and tools that inspired this training. Star counts change: check the repos directly.

---

## 🎯 Prompting — guides & courses

| Resource | What it is |
|---|---|
| [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Anthropic's official step-by-step course (Jupyter notebooks): structure, roles, XML, formatting, chaining. Written for Claude 3: some advice (prefill, manual step-by-step reasoning) is outdated, so check the current docs where they differ. |
| [anthropics/courses](https://github.com/anthropics/courses) | Anthropic courses: API fundamentals, real-world prompting, prompt evaluations (with promptfoo), tool use. |
| [Claude prompting best practices](https://platform.claude.com/en/docs/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Official, regularly updated guide: clarity, XML, thinking, agentic systems. |
| [Claude prompt library](https://platform.claude.com/docs/en/prompt-library/library) | Official collection of example prompts. |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | The most-cited open-source guide: techniques, papers, RAG, agents. Many languages. |
| [promptslab/Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) | Curated list of papers, tools and courses, with a suggested learning path. |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 21-lesson beginner course on building with generative AI. |
| [Google — Prompt Engineering whitepaper](https://services.google.com/fh/files/misc/promptengineeringwhitepaper.pdf) | 68-page whitepaper (Lee Boonstra): zero-shot to CoT and ReAct. |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | Official recipes and notebooks: tool use, RAG, agents, skills. |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | OpenAI's official examples and guides — useful to compare vendor advice. |
| [google-gemini/cookbook](https://github.com/google-gemini/cookbook) | Google's official Gemini examples and guides. |
| [f/prompts.chat](https://github.com/f/prompts.chat) | Huge open-source prompt library (formerly "Awesome ChatGPT Prompts"). Good for inspiration, quality varies. |

---

## 🧑‍🔧 Practitioners worth reading

People who ship LLM products and write about it honestly.

| Who | Read this |
|---|---|
| Eugene Yan, Bryan Bischof, Charles Frye, Hamel Husain, Jason Liu, Shreya Shankar | [What We Learned from a Year of Building with LLMs](https://applied-llms.org/) — the best practical guide: prompting, RAG, workflows, evals. |
| Hamel Husain | [A Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) and [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) — "look at your data", error analysis, evals. |
| Simon Willison | [Blog](https://simonwillison.net/) — daily, hands-on notes on LLMs, [context engineering](https://simonwillison.net/2025/Jun/27/context-engineering/) and [prompt injection](https://simonwillison.net/tags/prompt-injection/). |
| Andrej Karpathy | Coined the popular framing of "context engineering": filling the context window with just the right information for the next step. |
| Lilian Weng | [Prompt Engineering](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) — research survey of techniques (2023, some parts dated). |
| Anthropic engineering | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). |

---

## 🤖 Claude Code

| Resource | What it is |
|---|---|
| [Claude Code docs](https://code.claude.com/docs) | Official documentation. |
| [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | Official workflow guide, centered on managing the context window. |
| [Anthropic — Claude Code best practices (blog)](https://www.anthropic.com/engineering/claude-code-best-practices) | CLAUDE.md, explore-plan-code, TDD, multi-Claude workflows. |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | Official repo: changelog, issues, examples. |
| [anthropics/skills](https://github.com/anthropics/skills) | Official Agent Skills (docx, pdf, pptx, xlsx…). Install in Claude Code with `/plugin marketplace add anthropics/skills`. |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Reference MCP servers (filesystem, git, fetch…). |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | The main curated hub: skills, hooks, slash commands, orchestrators, plugins. |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | Large collection of ready-made subagents. |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Curated list of Claude skills. |
| [ComposioHQ/awesome-claude-plugins](https://github.com/ComposioHQ/awesome-claude-plugins) | Plugins bundling commands, agents, hooks and MCP. |

---

## 🧠 Agents

| Resource | What it is |
|---|---|
| [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Workflows vs agents, patterns (chaining, routing, orchestrator-workers…). Must-read. |
| [Anthropic — Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | How to design tools that agents use well. |

---

## 🛡️ Security & adversarial

| Resource | What it is |
|---|---|
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | The reference list of LLM app risks. LLM01 = prompt injection. |
| [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | Released Dec 2025: goal hijack, tool misuse, identity & privilege abuse, agentic supply chain… |
| [MITRE ATLAS](https://atlas.mitre.org/) | Matrix of adversarial tactics against AI systems. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | LLM vulnerability scanner: dozens of probes (injection, jailbreaks, leakage, encodings). [Paper](https://arxiv.org/abs/2406.11036). |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Microsoft's framework for orchestrated, multi-turn red teaming. |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Evals + red teaming CLI, CI-friendly. Also great for regular prompt testing. |
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | Framework to red team LLMs and AI agents. |
| [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | UK AI Security Institute's evaluation framework. |
| [protectai/llm-guard](https://github.com/protectai/llm-guard) | Input/output scanners to protect LLM apps (injection, secrets, PII). |
| [liu00222/Open-Prompt-Injection](https://github.com/liu00222/Open-Prompt-Injection) | Research benchmark for prompt injection attacks and defenses. |
| [corca-ai/awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) | Curated list of LLM security tools, papers and projects. |
| [yueliu1999/Awesome-Jailbreak-on-LLMs](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) | Academic survey list of jailbreak research: papers, datasets, evaluations. For understanding and defense. |
| [Arcanum-Sec/arc_pi_taxonomy](https://github.com/Arcanum-Sec/arc_pi_taxonomy) | Jason Haddix's open prompt injection taxonomy: intents, techniques, evasions. |
| [google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection) | Code for CaMeL, *Defeating Prompt Injections by Design*. |
| [ReversecLabs/spikee](https://github.com/ReversecLabs/spikee) | Simple prompt injection kit to test your own apps. |
| [Embrace The Red](https://embracethered.com/blog/) | Johann Rehberger's blog: real prompt injection and exfiltration findings in AI products. |
| [Meta — Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) | Practical design rule for agent security. |
| [Gandalf (Lakera)](https://gandalf.lakera.ai/) | Game to learn prompt injection, level by level. |
| [Simon Willison — prompt injection series](https://simonwillison.net/tags/prompt-injection/) | The best ongoing blog on the topic, including "the lethal trifecta". |

### Papers
- Wei et al., 2023 — *Jailbroken: How Does LLM Safety Training Fail?* — [arXiv:2307.02483](https://arxiv.org/abs/2307.02483)
- Zou et al., 2023 — *Universal and Transferable Adversarial Attacks on Aligned Language Models* — [arXiv:2307.15043](https://arxiv.org/abs/2307.15043)
- Greshake et al., 2023 — *Not what you've signed up for* (indirect prompt injection) — [arXiv:2302.12173](https://arxiv.org/abs/2302.12173)
- Anthropic, 2024 — [*Many-shot jailbreaking*](https://www.anthropic.com/research/many-shot-jailbreaking)
- Russinovich et al., 2024 — *The Crescendo Multi-Turn LLM Jailbreak Attack* — [arXiv:2404.01833](https://arxiv.org/abs/2404.01833)
- Anthropic, 2025 — [*Constitutional Classifiers*](https://www.anthropic.com/research/constitutional-classifiers)

---

Know a great resource? [Open a PR](CONTRIBUTING.md).
