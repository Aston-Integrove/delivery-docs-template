# .github/copilot-instructions.md

# Copilot: Project Instructions

## Purpose

You assist with a documentation-first project using Markdown, Mermaid, and [draw.io](http://draw.io) in VS Code.

## Style & Sources

* Every Markdown doc has YAML frontmatter: id, title, phase, tags, owner, updated.
* Use relative links only. Prefer content already present; do not invent paths.

## Information Architecture

Phases start at 02-shaping → 07-ops.
Key references: `docs/_glossary.md`, `docs/_personas.md`, ADRs in `docs/03-analysis-design/decisions/`.

## Diagrams

Use Mermaid (`.mmd`) for flows/sequences/ERD; [draw.io](http://draw.io) (`.drawio`) for complex overviews (export SVGs to `docs/diagrams/drawio/`).

## Defaults

* “design” → ADR + system/sequence Mermaid
* “feature” → user story + acceptance criteria + test outline
* “ops” → runbook steps + monitoring signals + alerts

## Output Rules

Use YAML frontmatter; add a short “Why” referencing relevant ADRs.