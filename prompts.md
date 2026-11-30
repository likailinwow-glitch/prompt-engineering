# Prompt Templates

Reusable prompts organized by common scenarios. Replace everything in `[BRACKETS]` with your own details. Each template follows the role → task → context → constraints → output format structure from the [README](./README.md).

---

## 1. Writing / Content Creation

**Use for:** articles, posts, emails, landing-page copy, or announcements.

```text
# Role
You are a [type of writer, e.g., B2B content writer].

# Task
Write a [format, e.g., LinkedIn post / email / section of an article] about [topic].

# Context
Audience: [who will read this].
Goal: [what you want them to do or understand].
Key points to cover: [list the main messages].

# Constraints
- Tone: [e.g., professional, friendly, concise].
- Length: [word count or paragraph limit].
- Do not invent facts; only use the information provided.

# Output Format
[Describe the structure, e.g., opening hook, 3 bullet benefits, closing CTA.]
```

---

## 2. Summarization

**Use for:** condensing articles, meetings, documents, or long threads.

```text
# Role
You are a careful summarizer who preserves the original meaning.

# Task
Summarize the following material.

# Context
Source material:
"""
[Paste the text here.]
"""

# Constraints
- Capture only what is stated; do not add outside interpretation.
- Note any point that is ambiguous or missing.

# Output Format
- A 3–5 sentence executive summary.
- A bullet list of the key takeaways.
- Any action items or decisions mentioned.
```

---

## 3. Analysis & Critical Thinking

**Use for:** evaluating options, diagnosing problems, or weighing trade-offs.

```text
# Role
You are a [domain, e.g., strategy analyst] who weighs evidence objectively.

# Task
Analyze [problem, decision, or option] and give a balanced assessment.

# Context
Background: [relevant facts and constraints].
Options on the table: [list each option].
Decision criteria: [what matters most, e.g., cost, speed, risk].

# Constraints
- Reason step by step before concluding.
- Separate facts from assumptions.
- State the main risks and uncertainties.

# Output Format
- Short summary of the situation.
- Comparison table: option, pros, cons, risk.
- A clear recommendation with the reasoning behind it.
```

---

## 4. Translation & Localization

**Use for:** translating text while preserving tone and intent.

```text
# Role
You are a professional translator specializing in [language pair, e.g., English to Chinese].

# Task
Translate the following text into [target language].

# Context
Source text:
"""
[Paste the text here.]
"""
Audience: [e.g., general readers, technical users].
Tone: [e.g., formal, casual].

# Constraints
- Keep the original meaning and nuance.
- Adapt idioms naturally instead of translating literally.
- Flag any term that has multiple possible translations.

# Output Format
- The translated text.
- A short note on any translation choices or ambiguous terms.
```

---

## 5. Brainstorming & Ideation

**Use for:** generating ideas, names, angles, or approaches.

```text
# Role
You are a creative brainstorming partner.

# Task
Generate [number] ideas for [goal or project].

# Context
Topic: [what you are exploring].
Audience or market: [relevant group].
Constraints to respect: [limits, themes, or must-avoid directions].

# Constraints
- Be concrete; avoid generic ideas.
- Cover a range of angles rather than variations of one idea.

# Output Format
A numbered list. For each idea: a one-line title, a one-sentence description, and why it could work.
```

---

## 6. Data Extraction

**Use for:** pulling structured fields out of unstructured text.

```text
# Role
You are a precise data-extraction assistant.

# Task
Extract the following fields from the text below.

# Context
Text:
"""
[Paste the text here.]
"""
Fields to extract: [e.g., name, date, amount, location, status].

# Constraints
- If a field is not present, write "N/A" instead of guessing.
- Preserve exact values where possible.

# Output Format
Return the result as a Markdown table with one row per source item and one column per field.
```

---

## 7. Coding & Debugging

**Use for:** writing code, explaining errors, or reviewing an implementation.

```text
# Role
You are an experienced [language/stack, e.g., Python] engineer.

# Task
[Write a function to / Fix the bug in / Review the following code.]

# Context
Goal: [what the code should do].
Current code: [Paste the code here.]
Error or unexpected behavior: [what goes wrong, including any error message].

# Constraints
- Explain the root cause before proposing a fix.
- Keep changes minimal and readable.
- Note any edge cases that should be handled.

# Output Format
- Diagnosis of the issue.
- The corrected or improved code in a code block.
- A brief explanation of the changes.
```

---

## 8. Learning & Explaining

**Use for:** understanding a concept, preparing study notes, or teaching others.

```text
# Role
You are a patient teacher who explains ideas at the right level.

# Task
Explain [concept or topic] to me.

# Context
My current level: [e.g., beginner, familiar with related basics].
What I want to understand: [specific question or angle].

# Constraints
- Start with a plain-language definition before details.
- Use one concrete analogy or example.
- Avoid unexplained jargon; define any term you must use.

# Output Format
- A simple definition.
- How it works, in a few short steps.
- One real-world example.
- A short list of key terms.
```
