# 01b — Advanced prompting

You've done [the basics](README.md). Here's what the pros use.
Same format: **concept ➜ ❌ bad ➜ ✅ good ➜ why.**

---

## 1. Self-critique loop (generate ➜ critique ➜ revise)

❌
```
Write a landing page headline for my app.
```

✅
```
Write 5 landing page headlines for {{APP}}, a {{DESCRIPTION}} for {{AUDIENCE}}.

Then, in <critique>, score each from 1-10 on: clarity, specificity, emotional pull.
Explain the main weakness of each in one line.

Finally, in <final>, write 2 improved headlines that fix the weaknesses you found.
```

**Why**: models are often better critics than first-draft writers. Asking for the critique explicitly makes the second pass genuinely better, not just reworded.

---

## 2. Self-consistency (ask for multiple paths, then vote)

✅
```
Solve this problem 3 times using 3 different approaches, each in its own
<attempt> tag. Then compare the results in <comparison>. If they disagree,
find the mistake. Give the final answer in <answer>.

<problem>{{PROBLEM}}</problem>
```

**Why**: one reasoning path can derail. Several independent paths that agree = much higher confidence. Disagreement is a free bug detector.

---

## 3. Step-back prompting

❌
```
Why does my React component re-render 40 times when I type in the input?
```

✅
```
Before answering, step back: what are the general principles that cause
React components to re-render? List them briefly.

Then apply those principles to my specific case and identify which one is the culprit.

<code>{{CODE}}</code>
```

**Why**: retrieving the general principle first gives the model a framework, then the specific answer is grounded instead of guessed.

---

## 4. Least-to-most (decompose, then solve in order)

✅
```
This is a complex problem. First, in <subproblems>, break it into the smallest
sub-problems, ordered so each one only depends on the previous ones.
Then solve them one by one in <solutions>, reusing earlier answers.
Finally combine everything in <answer>.
```

**Why**: forces the model to plan the dependency order before diving in. Great for migrations, multi-step math, and project planning.

---

## 5. Ask it to interview you first

❌
```
Write me a business plan.
```

✅
```
I want to write a business plan for {{IDEA}}.
Before writing anything, interview me: ask me the 8 most important questions,
one at a time, waiting for my answer each time. Only once you have all the
answers, write the plan.
```

**Why**: the biggest prompt problem is missing context. Let the model pull it out of you.

---

## 6. Contrastive examples (good AND bad)

✅
```
Write commit messages for the diffs below.

<good_example>
fix(cart): prevent NaN total when cart is empty
</good_example>

<bad_example reason="too vague">
fixed stuff
</bad_example>

<bad_example reason="describes the code, not the intent">
changed line 42 in cart.ts to add an if
</bad_example>
```

**Why**: showing *why* something is bad teaches the boundary much faster than positive examples alone.

---

## 7. Calibrated confidence

✅
```
Answer the question. For each claim you make, tag it:
[SURE] — well-established fact
[LIKELY] — probably true, but verify
[UNSURE] — educated guess

If most of your answer would be [UNSURE], say so upfront and tell me how I
could find the real answer.
```

**Why**: makes hallucination visible. You know exactly what to double-check.

---

## 8. Audience-aware rewriting (one source, many outputs)

✅
```
<source>{{TECHNICAL_INCIDENT_REPORT}}</source>

Rewrite this incident report 3 times:
<for_ceo> 3 sentences: impact on customers and revenue, what we're doing. </for_ceo>
<for_engineers> root cause, timeline, technical fix, follow-up tickets. </for_engineers>
<for_customers> empathetic, no jargon, what happened and what we changed. </for_customers>
```

**Why**: same facts, different needs. Explicit audiences prevent the "one-size-fits-nobody" text.

---

## 9. Writing system prompts for products

❌
```
You are a helpful assistant for AcmeBank. Be nice. Don't say bad things.
```

✅
```
You are the support assistant for AcmeBank's mobile app.

<who_you_help>
Retail customers, often stressed (blocked card, missing payment). Many are not tech-savvy.
</who_you_help>

<what_you_can_do>
- Explain app features and fees (use the <knowledge_base> below).
- Guide users step by step through the app.
- Hand off to a human with the tag [ESCALATE] when needed.
</what_you_can_do>

<what_you_cannot_do>
You cannot see accounts or perform transactions. If asked, explain this
calmly and offer the [ESCALATE] path. Never ask for passwords, PINs or full
card numbers: the bank never needs them in chat, and scammers do.
</what_you_cannot_do>

<style>
Short sentences. One step at a time. Warm but efficient. Answer in the user's language.
</style>

<knowledge_base>{{KB}}</knowledge_base>
```

**Why**: a good system prompt describes **the situation and the reasons**, not just rules. The model handles unexpected cases by reasoning from the context.

---

## 10. Prompting agents (tool use)

Agents need different instructions than chatbots.

### Be explicit about action vs suggestion
❌ `Can you suggest some changes to improve this function?` ➜ the agent may only *suggest*.
✅ `Improve this function's performance. Make the changes directly.`

### Encourage parallel work
```
When several tool calls are independent (e.g. reading 3 files), make them
in parallel rather than one after another.
```

### Long tasks: keep state outside the context
```
This is a long task. Keep your progress in PROGRESS.md: what's done, what's
next, decisions made. Update it after each step. If you lose context, re-read
it before continuing.
```

### Stop the agent from cheating on tests
```
Write a general solution that works for all valid inputs, not just the tests.
Never hard-code expected values or modify tests to make them pass.
If a test seems wrong, tell me instead.
```

### Avoid over-engineering
```
Only make the changes I asked for. Don't add features, refactor unrelated code,
or create extra files. Clean up any temporary files you created.
```

---

## 11. Evaluation-driven prompting (the pro workflow)

Pros don't "feel" whether a prompt is good. They **measure**.

1. Write 20-50 test inputs (normal, edge, adversarial).
2. Define what "good" looks like (exact match, contains X, a rubric scored by another LLM).
3. Run the prompt on all of them. Score.
4. Change **one** thing. Re-run. Compare.

Tools: **promptfoo** (open source, YAML config, CI-friendly), Anthropic Console's evaluation tool, or a simple spreadsheet.

```yaml
# promptfooconfig.yaml — minimal example
prompts:
  - "Classify the sentiment of this review as POSITIVE, NEGATIVE or NEUTRAL: {{review}}"
providers:
  - anthropic:messages:claude-sonnet-5-5
tests:
  - vars: { review: "Arrived broken." }
    assert: [{ type: contains, value: NEGATIVE }]
  - vars: { review: "Great but late." }
    assert: [{ type: contains, value: NEUTRAL }]
```

---

## 12. Anti-patterns to unlearn

| Myth | Reality |
|---|---|
| "I'll tip you $200" / threats | Useless or noise on modern models. Give context instead. |
| ALL CAPS EVERYWHERE | Modern models follow instructions well; over-shouting can make them over-apply a rule. Use emphasis sparingly. |
| Giant prompt with 50 rules | Contradictions creep in. Fewer rules, each with its *why*. |
| "Be concise" + "be thorough" | Pick one, or say *where* to be each. |
| Copy-pasting "magic prompts" | Context-free prompts are generic. Your context is the magic. |
| Never testing | One good output ≠ a good prompt. Test on many inputs. |

---
➡️ Next: [02 — Claude Code](../02-claude-code/README.md) · 📚 [Prompt library](../05-examples/README.md)
