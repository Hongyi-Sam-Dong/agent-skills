---
name: technical-docs
description: Create and revise concise technical documentation, including READMEs, module descriptions, algorithm explanations, PR descriptions, and experiment summaries. Use when documentation needs clearer structure, fewer words, or effective bullets, tables, formulas, and diagrams.
---

# Technical Documentation

Maximize useful information per sentence. Preserve the detail needed to understand, use, or review the work.

## Content

- Identify the reader and the document's purpose.
- Lead with the behavior, result, or information the reader needs.
- Include only sections relevant to the task.
- Follow explicit user requests and required repository templates.
- Base claims on supplied material or inspected implementation.
- Distinguish implemented behavior, proposed changes, and unverified assumptions.
- Do not invent parameters, commands, results, or guarantees.

## Writing style

- Prefer short bullets for parallel facts, rules, steps, and findings.
- Use short paragraphs when explaining reasoning or connecting ideas.
- Keep each bullet focused on one point.
- Avoid deep nesting, repetitive headings, filler introductions, and duplicate summaries.
- Use concrete terms and active voice.
- Remove promotional language and generic claims such as "robust" or "seamless" unless supported.
- Follow the requested language and preserve exact identifiers where useful.

## Representation

- Use tables for parameters, comparisons, input/output fields, and exact mappings.
- Include units and defaults when relevant and verified.
- Use formulas when they express a relationship more clearly than prose.
- Define symbols and necessary assumptions near each formula.
- Use compact Mermaid diagrams for meaningful flows, dependencies, or state transitions when supported.
- Use numbered steps when order matters.
- Choose the clearest representation; do not force a diagram, formula, or table.
- Avoid restating the same information in several formats.

## Adapt to the document

- README: prioritize purpose, prerequisites, minimal usage, and essential configuration.
- Module or algorithm explanation: prioritize inputs, outputs, processing rules, and important constraints.
- PR description: state the problem, resulting behavior, and relevant validation.
- Experiment summary: state the question, setup, measured results, and supported conclusion.
- Omit sections that add no useful information; do not enforce a universal template.

## Final pass

- Remove repeated facts, obvious explanations, and unnecessary background.
- Keep thresholds, units, coordinate frames, timing semantics, and other details needed to interpret behavior.
- Check commands, names, formulas, and diagrams for consistency with the source.
- Keep meaningful limitations and unresolved questions concise.
- Return the requested document without an extra explanation of how it was written unless asked.
