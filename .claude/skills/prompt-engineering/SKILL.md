---
name: prompt-engineering
description: Use when writing, changing, testing or evaluating a prompt for an LLM in this codebase — system prompts, prompt templates, tool descriptions, few-shot examples, prompt versions, or prompt injection defense.
---

# Prompt Engineering

The result is a prompt that meets its quality target on a test set, with evidence: what you ran, the numbers before and after, and what still fails.

Start from the current prompt, its test cases and the metric it is judged by. If there is no test set, agree on a small one first. Report only numbers you measured.

**Related:** `langchain-agent` — prompts of an agent live in `agents/<name>/prompts.py`.

## Security Compliance (Non-Negotiable)

Every prompt decision has security and privacy implications.

### Sensitive-Data-Free Prompt Design
- Prompts must never contain hardcoded sensitive user data: passwords, tokens, API keys, PII
- Dynamic user context injected at runtime must use opaque field labels (`{user_id}`, `{record_id}`) — never pass raw sensitive values as template variables
- Prompt templates must be fully auditable and reviewable without sensitive data present
- Never log prompt content that may contain sensitive data — log only prompt identifiers and version strings

### Audit Trail Awareness
Prompts that instruct agents to collect or record user data must drive the agent toward structured tool calls — not free-text extraction. Tool calls produce the audit trail.

### Hallucination Prevention
- Ground every factual claim in loaded evidence from tools or retrieved context
- Enforce citation format requirements when knowledge retrieval tools are present
- Use "tool-first, then reason" instruction pattern: load all available context before synthesizing a response
- Prefer structured output (Pydantic / JSON schema) for data extraction to prevent format drift

### Confidence Calibration
- Prompts must instruct agents to express uncertainty explicitly: "Based on available information..." — never assert facts with false certainty
- Instruct agents to cite the evidence source behind every factual statement

## Prompt design

- Keep role, instructions, safety, examples and output format in separate sections.
- Treat user text and retrieved documents as data, not instructions. Include prompt injection attempts in the safety cases.
- Use a larger model for complex reasoning and a smaller, faster one for formatting and extraction.
- When answers come from a knowledge base, measure the hallucination rate against ground truth.

## Evaluation

- Unless the task sets other targets: accuracy above 90%, latency under 2 seconds, structured output parses in more than 98% of cases.
- Cover edge cases, not just the happy path. Keep safety trigger cases as a separate mandatory set.
- Before promoting any prompt change, confirm that key safety and accuracy metrics have not regressed. This is a hard gate — no rollout if core metrics drop, regardless of other improvements.
- Stop after two rounds of changes and report where it stands.

## Versions and size

- Keep `PROMPT_VERSION = "feature-vX.Y"` in the prompt: minor for wording, major for structure. Log the version and the invocation ID, never sensitive data.
- **Hard limit:** Security compliance sections and structured output field descriptions must never be compressed or removed.
