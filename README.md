# Prompt Engineering

A practical, opinionated guide to writing clear, reliable prompts for large language models (LLMs), plus a reusable collection of scenario-based templates in [`prompts.md`](./prompts.md).

## What Is Prompt Engineering?

Prompt engineering is the practice of designing inputs (prompts) that guide an LLM toward the correct task, format, tone, and level of detail. A well-engineered prompt reduces ambiguity, makes outputs reproducible, and lowers the need for follow-up corrections.

## Core Principles

1. **Be specific, not vague.** State the goal, scope, and success criteria explicitly instead of relying on the model to guess your intent.
2. **Set a role.** Tell the model who it should act as (e.g., "a senior data analyst") to anchor vocabulary, depth, and perspective.
3. **Provide context.** Include background, audience, constraints, and any source material the answer depends on.
4. **Define the output format.** Specify structure (bullets, table, JSON, sections), length, tone, and language.
5. **Use examples.** Few-shot examples show the model exactly what good output looks like.
6. **Iterate.** Treat the first prompt as a draft. Refine based on weak or off-target outputs rather than rewriting from scratch.

## Structured Prompt Template

A robust prompt usually covers six blocks. Adapt or drop blocks that do not apply.

```text
# Role
You are a [role/expertise].

# Task
[One clear sentence describing what to accomplish.]

# Context
[Background, audience, source material, relevant facts, and constraints.]

# Constraints
- [Hard rule, e.g., "Do not invent facts."]
- [Length, tone, language, or formatting limits.]

# Output Format
[Describe the exact structure: sections, bullets, table, JSON, etc.]

# Examples
[Optional: one or more input/output examples demonstrating the desired style.]
```

## Key Techniques

- **Delimiters.** Wrap source text in triple quotes, XML tags, or code fences to separate instructions from data and prevent the model from treating content as commands.
- **Chain-of-thought.** Ask the model to "think step by step" or to reason before answering, especially for analysis, math, or multi-step tasks.
- **Few-shot prompting.** Provide labeled examples of the desired input-output pattern before asking for a new one.
- **Explicit output constraints.** Request a fixed schema, a maximum number of points, or a specific reading level.
- **Ask for a critique or revision.** Have the model review its own draft against a checklist, then revise.
- **Split complex tasks.** Break a large request into subtasks rather than asking for one monolithic output.

## Workflow Tips

- Write down the intended **audience** and **use case** before drafting the prompt.
- Keep instructions ordered from goal → context → constraints → format.
- Test against a few representative inputs and record which prompt version works best.
- If the model adds unsupported claims, instruct it to answer only from the provided material and to state when information is missing.

## Example

```text
# Role
You are an experienced B2B marketing writer.

# Task
Write a LinkedIn post announcing a new analytics feature.

# Context
Audience: mid-market operations managers. The feature turns raw event data into weekly
performance dashboards with one-click anomaly alerts. Tone: confident but approachable.

# Constraints
- Keep it under 150 words.
- Do not use exaggerated claims or buzzword stuffing.
- End with one clear call to action.

# Output Format
A short hook line, 2–3 bullet benefits, and a closing CTA.
```

## Repository Structure

| File | Contents |
| --- | --- |
| [`README.md`](./README.md) | This guide: principles, template, and techniques. |
| [`prompts.md`](./prompts.md) | Reusable prompts organized by common scenarios. |
| [`record-extraction.md`](./record-extraction.md) | Structured fact-extraction specification: 8-field record schema, rules, and self-check. |
