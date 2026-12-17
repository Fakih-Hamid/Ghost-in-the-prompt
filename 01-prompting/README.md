# 01 — Prompting

Each technique: **concept ➜ ❌ bad ➜ ✅ good ➜ why.**

---

## 1. Be clear and direct

Imagine briefing a brilliant intern who knows **nothing** about your context.

❌
```
Write an email to the customer.
```

✅
```
Write an email to Mrs. Durand, a customer for 3 years, informing her that her
delivery (order #4821) will be 5 days late due to a supplier shortage.
Tone: professional, empathetic, not groveling. 120 words max.
Offer her a 10% promo code (DELAY10) as compensation.
End with my signature: "Karim — Customer Service".
```

**Why**: recipient, context, tone, length, mandatory content, format. Zero guessing.

> 🧪 **Colleague test**: if you gave this prompt to a competent human, would they need to ask questions? If yes, add that info.

---

## 2. Give the *why*

❌
```
Never use ellipses.
```

✅
```
Your response will be read aloud by a text-to-speech engine, so never use
ellipses: it won't know how to pronounce them.
```

**Why**: the model generalizes from the reason (it will also avoid other unpronounceable things).

---

## 3. Role (persona)

✅
```
You are a French employment lawyer with 15 years of experience.
Analyze this contract and identify clauses that may be abusive toward the employee.
```

**Why**: the role activates the right vocabulary, rigor and reflexes. The more **specific**, the better ("expert" < "French employment lawyer, 15 years").

---

## 4. Examples (few-shot / multishot)

❌
```
Classify these customer reviews as positive / negative / neutral.
```

✅
```
Classify each review as POSITIVE, NEGATIVE or NEUTRAL. Answer with the label only.

<examples>
Review: "Fast delivery, product is perfect." ➜ POSITIVE
Review: "Arrived broken, support unreachable." ➜ NEGATIVE
Review: "Matches the description." ➜ NEUTRAL
Review: "Great product but delivery was 2 weeks late." ➜ NEUTRAL
</examples>

<review>
{{REVIEW}}
</review>
```

**Why**: examples lock in the format **and** settle ambiguous cases (the 4th example shows how to handle mixed reviews).
**Tip**: 3 to 5 **diverse** examples covering edge cases. Avoid examples that all look alike (the model would copy the style).

---

## 5. Structure with XML tags

Separate **instructions**, **data**, **examples**, **expected format**.

✅
```
<context>
We're a B2B SaaS startup, 40 employees. The board meets on Thursday.
</context>

<data>
{{PASTE Q3 SALES CSV}}
</data>

<instructions>
1. Identify the 3 main trends.
2. Compare with Q2.
3. Suggest 2 concrete actions.
</instructions>

<format>
An executive summary of 200 words max, then a Markdown table of key figures.
</format>
```

**Why**: the model no longer confuses your instructions with the content to analyze. Essential when pasting documents (and also a **basic defense against prompt injection**, see module 04).

---

## 6. Reasoning: let the model think, don't script it

Current models (Claude, GPT reasoning models, Gemini) **think internally** before they answer. The official guides agree: on these models, a hand-written "think step by step" recipe is unnecessary and can even make results worse. Describe the problem well and let the model reason.

❌ (on a model with built-in thinking)
```
Which plan is cheapest for me? Think step by step: first list the plans,
then compute the monthly price, then multiply by 12, then compare...
```

✅
```
Which plan is cheapest for my actual usage over a year, hidden fees included?
Think it through carefully, and double-check the numbers before answering.

<my_usage>{{USAGE}}</my_usage>
<plans>{{PLANS}}</plans>
```

**Why**: the model's own reasoning is often better than the steps a human would write. Give it the goal and the data, and ask it to **check its work**.

- **Harder problem?** Raise the thinking effort in the app or API settings rather than writing reasoning steps.
- **Model without built-in thinking** (small or older models)? Then explicit reasoning still helps: "reason through the problem first, then give the final answer in `<answer>` tags."
- **Claude Code**: phrases like "think hard" ask for more reasoning on a task.

Sources: [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) · [OpenAI reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · [Google](https://aistudio.google.com/docs/prompting-strategies)

---

## 7. Enforce the output format

✅
```
Extract the info from this invoice. Answer ONLY with this JSON, no surrounding text:

{
  "supplier": string,
  "date": "YYYY-MM-DD",
  "total_incl_tax": number,
  "vat": number
}
```

Tips:
- Give the **exact schema**.
- For guaranteed JSON in production: use the API's **structured outputs** (a JSON schema the response must follow). The old *prefill* trick (starting the answer yourself with `{`) no longer works on recent Claude models.

---

## 8. Say what to do, not what to avoid

❌ `Don't use bullet points.`
✅ `Write in flowing paragraphs, like a blog post.`

**Why**: mentioning something primes it. Describing the target works better than describing the forbidden.

---

## 9. Prompt chaining

One giant task = lots of errors. Break it down:

```
Prompt 1: "Extract all relevant quotes from this report about <topic>." ➜ <quotes>
Prompt 2: "From these <quotes>, write a 300-word summary."               ➜ <summary>
Prompt 3: "Review this <summary>. Rate clarity and accuracy from 1 to 10
           against the <quotes>. Fix whatever needs fixing."
```

**Why**: each step is simple, verifiable, and you can debug the one that fails.

---

## 10. Ground in sources (anti-hallucination)

✅
```
Answer the question ONLY from the document below.
First, quote the relevant passages word for word in <quotes>.
Then answer in <answer>, relying only on those quotes.
If the document doesn't contain the answer, say "I can't find this in the document."
```

**Why**: you give it **permission to say "I don't know"** and force it to prove its answer.

---

## 11. Long context: documents on top, question at the bottom

When pasting large documents (more than a few pages):
- Put the **documents first**, the **question last**.
- Tag each doc: `<document index="1"><source>report.pdf</source><content>…</content></document>`.

---

## 12. Iterate like an engineer

1. Write a v1.
2. Test it on **5-10 varied cases**, including nasty ones.
3. Note where it breaks.
4. Fix the prompt (add an example, clarify a rule, give the why).
5. Re-test **all** cases (one fix can break another).

> Prompt engineering is development: **tests + iterations**.

---

## 13. Meta-prompting: let the AI write the prompt

```
I want a prompt for <goal>. First ask me every question you need to fully
understand it (audience, format, constraints, examples of good output).
Then write the prompt using XML tags, examples and clear instructions.
```

---

## 🧩 Universal template

```
<role>You are [specific role].</role>

<context>
[Situation, for whom, why it matters]
</context>

<task>
[What to do, step by step if needed]
</task>

<constraints>
- [Length, tone, language]
- [What is mandatory]
</constraints>

<examples>
[1 to 5 input ➜ output examples]
</examples>

<data>
[The content to process]
</data>

<format>
[Exact output format]
</format>
```

---
➡️ Next: [01b — Advanced prompting](ADVANCED.md) · 📚 [Prompt library](../05-examples/README.md)
