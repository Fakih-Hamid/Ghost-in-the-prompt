# 05 — Prompt library

Ready-to-use prompts. Replace the `{{VARIABLES}}`.

---

## 🧑‍💻 Code

### Explain unfamiliar code
```
Explain this code to a junior developer who knows {{LANGUAGE}} but not this project.
1. What it does in one sentence.
2. The execution flow, step by step.
3. The pitfalls or non-obvious parts.

<code>
{{CODE}}
</code>
```

### Debug
```
I'm getting this error: <error>{{ERROR}}</error>
Context: {{WHAT I WAS DOING}}, expected: {{EXPECTED RESULT}}.
Relevant code: <code>{{CODE}}</code>

Before proposing a fix, list the 3 most likely causes and how to check each one.
Then propose the fix for the most likely one.
```

### Security review
```
Do a security review of this code. Look for: injections (SQL, command, XSS),
input validation, secrets handling, access control, deserialization.
For each issue: line, concrete risk, severity (high/medium/low), fix.
Don't invent issues if the code is safe.

<code>{{CODE}}</code>
```

### Tests
```
Write {{FRAMEWORK}} tests for this function.
Cover: nominal case, edge cases (empty, null, very large, negative), error cases.
One test = one behavior, explicit name.

<function>{{CODE}}</function>
```

---

## ✍️ Writing

### Rewrite more clearly
```
Rewrite this text to be clearer and shorter, without losing information.
Audience: {{AUDIENCE}}. Keep my tone ({{TONE}}).
Then show the 3 main changes and why.

<text>{{TEXT}}</text>
```

### Honest critique
```
You are a demanding reviewer. Critique this {{DOCUMENT TYPE}} without sugarcoating:
the 3 biggest weaknesses, what's missing, what a skeptical reader would object to.
Don't start with compliments.

<document>{{DOC}}</document>
```

---

## 📚 Learning

### Socratic tutor
```
I want to understand {{TOPIC}}. My level: {{LEVEL}}.
Don't give me everything at once. Ask me questions to see what I know,
explain one concept at a time with a concrete example, and check that I
understood before moving on.
```

### Feynman
```
Explain {{CONCEPT}} as if to a 14-year-old, with an everyday analogy.
Then give the precise version for a professional, and say where the analogy breaks down.
```

---

## 🧠 Thinking & decisions

### Devil's advocate
```
Here's my decision: {{DECISION}}. My reasons: {{REASONS}}.
Play devil's advocate: give the best arguments against it, the risks I'm
underestimating, and what should make me change my mind.
```

### Pre-mortem
```
It's 6 months from now and the project {{PROJECT}} has failed. Write the 5 most
likely causes of failure, and for each one a warning sign to watch for starting now.
```

---

## 📊 Data extraction

```
Extract every {{ENTITY}} from this text and return ONLY valid JSON:
[{"name": string, "role": string | null, "company": string | null}]
If a piece of info is missing, use null. Don't make anything up.

<text>{{TEXT}}</text>
```

---

## 🧑‍💻 More code

### Refactor safely
```
Refactor this code for readability without changing its behavior.
1. First list the current behaviors (inputs ➜ outputs, side effects) in <behaviors>.
2. Then refactor.
3. Then confirm, behavior by behavior, that each one is preserved.

<code>{{CODE}}</code>
```

### Write a regex (with proof)
```
Write a regex that matches {{WHAT}}.
Then show a table of 6 test strings (3 that should match, 3 that shouldn't,
including tricky ones) and whether your regex matches each.
Explain each part of the regex in one line.
```

### SQL from plain English
```
<schema>{{TABLE DEFINITIONS}}</schema>

Write a {{DIALECT}} query that answers: "{{QUESTION}}".
State any assumption you make about the data. Prefer readability (CTEs) over cleverness.
Warn me if the query could be slow on large tables and why.
```

### Code to documentation
```
Write a README section for this module: what it's for (1 sentence), install,
a minimal usage example that actually runs, the main options in a table,
and common errors. Don't document internal functions.

<code>{{CODE}}</code>
```

---

## 💼 Business & productivity

### Meeting notes ➜ actions
```
<transcript>{{TRANSCRIPT}}</transcript>

Turn this meeting transcript into:
1. Decisions made (bullets).
2. Action items as a table: | Action | Owner | Deadline |. If no owner or
   deadline was said, write "?" — don't invent one.
3. Open questions nobody answered.
```

### Hard email
```
I need to write an email to {{PERSON}} about {{SITUATION}}.
My goal: {{GOAL}}. Our relationship: {{RELATIONSHIP}}.
What I'm afraid of: {{FEAR}}.
Write 2 versions: one direct, one softer. Max 150 words each.
Then tell me which you'd send and why.
```

### Negotiation prep
```
I'm negotiating {{WHAT}} with {{WHO}}.
My ideal outcome: {{IDEAL}}. My walk-away point: {{MINIMUM}}.
1. What does the other side probably want and fear?
2. What are my 3 strongest arguments?
3. What are the 3 toughest objections they'll raise, and how do I answer each?
4. Suggest an opening line.
```

### Explain a spreadsheet / dataset
```
<data>{{CSV}}</data>

You're a data analyst. First describe the dataset (columns, rows, data quality
issues). Then give the 5 most interesting insights, each with the numbers that
support it. Separate facts (computed from the data) from hypotheses (your
interpretation). Suggest one chart that would best show the main insight.
```

---

## 🎓 Career

### Tailor a resume
```
<resume>{{RESUME}}</resume>
<job>{{JOB POSTING}}</job>

Rewrite my resume bullets to match this job, without inventing experience.
For each bullet: original ➜ rewritten ➜ which job requirement it targets.
Then list the requirements I don't cover at all.
```

### Mock interview
```
You're interviewing me for {{ROLE}} at a {{COMPANY TYPE}}.
Ask one question at a time, mixing behavioral and technical.
After each answer, give a score /10, what was good, what was missing,
and a stronger version of my answer. Then ask the next question.
```

---

## 🔬 Research

### Literature map
```
I'm starting research on {{TOPIC}}.
Give me: the key sub-questions of the field, the main competing schools of
thought, the landmark papers or authors I should look up (mark any you're not
sure about), and the open problems. Don't fabricate citations — if unsure, say
"search for: <keywords>" instead.
```

### Steelman
```
Present the strongest possible version of the argument that {{POSITION}},
as its smartest defender would. Then do the same for the opposite position.
Then tell me where the real disagreement lies (facts? values? definitions?).
```

---

## 🎨 Creative

### Constrained brainstorm
```
Give me 15 ideas for {{THING}}.
Rules: 5 safe ideas, 5 unusual ideas, 5 ideas that seem almost absurd.
No two ideas from the same angle. One line each.
Then pick the 3 with the best surprise/feasibility ratio.
```

### Style transfer
```
<my_writing>{{3 SAMPLES OF YOUR WRITING}}</my_writing>

Analyze my writing style (sentence length, vocabulary, tone, tics) in 5 bullets.
Then write {{NEW TEXT}} in exactly that style.
```

---

## 🛡️ Security (defensive)

### Threat model
```
Here's my app's architecture: {{DESCRIPTION}}.
Do a STRIDE threat model: for each category (Spoofing, Tampering, Repudiation,
Information disclosure, Denial of service, Elevation of privilege), list the
most realistic threats for MY app and a concrete mitigation. Rank by risk.
```

### Audit an AI agent's design
```
Here's an AI agent I'm building: <design>{{TOOLS, DATA ACCESS, INPUTS}}</design>
1. Which sides of the "lethal trifecta" (private data, untrusted content,
   external communication) does it have?
2. List the prompt injection paths: where can untrusted text enter?
3. For each path, what's the worst action an attacker could trigger?
4. Propose architectural mitigations (not just prompt wording).
```

---

## 🤖 Claude Code

```
read @src/ and explain the architecture in 10 lines. don't modify anything.
```
```
think hard: propose 3 approaches for {{FEATURE}}, with pros/cons.
recommend one. don't write code yet.
```
```
first write a test that reproduces {{BUG}}, check that it fails, then fix it.
don't modify the test.
```
```
review the whole diff like a senior reviewer before I commit.
```
```
interview me about {{FEATURE}} using questions, one at a time. once you
understand, write a spec in SPEC.md. then /clear and implement from the spec.
```
```
this is a long migration. track progress in PROGRESS.md (done / next / decisions)
and update it after each step.
```
```
use 3 subagents in parallel to investigate {{BUG}} from different angles
(frontend, API, database). report back the most likely root cause with evidence.
```
```
find all places where we handle {{CONCERN}}. list them with file:line.
don't change anything.
```
