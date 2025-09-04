# Project Delivery Docs

This project is used to manage software project documentation. Accelerate the development of this documentation. It uses prompts to generate documentation based on other documentation

### General Meta

* `_nav.md` – Manual navigation outline (used for AI and human navigation).
* `_glossary.md` – Key project terms and definitions.
* `_personas.md` – Stakeholder and end-user personas.
* `_prompt-kit/` – Prompt snippets and reusable instructions for AI.

### Business Context (pre-shaping)

* `business-case.md` – Value proposition, ROI, problem statement.
* `stakeholder-map.drawio` – Diagram of stakeholders, roles, and influence.

### 02-shaping/

* `scope.md` – In-scope vs. out-of-scope items.
* `solution-arch.mmd` – High-level solution diagram (Mermaid).
* `risks.md` – Risk register with mitigations.
* `roadmap.mmd` – Timeline/milestones (Mermaid Gantt or flow).

### 03-analysis-design/

* `functional-requirements.md` – User stories, features, acceptance criteria.
* `nonfunctional-requirements.md` – Performance, security, compliance needs.
* `system-architecture.mmd` – Component/system interaction diagram.
* `data/erd.mmd` – ERD diagram.
* `ui/wireflows.mmd` – UI flows and wireframes.
* `decisions/ADR-XXXX.md` – Architecture Decision Records (context, decision, consequences, alternatives).
* `decisions/decision-log.md` – Index of all ADRs.

### 04-development/

* `coding-standards.md` – Style guides and conventions.
* `api/openapi.yaml` – API contracts/specifications.
* `api/sequence.mmd` – Sequence diagrams for API interactions.
* `devops/ci-cd.mmd` – CI/CD pipeline diagram.
* `branching-strategy.md` – Git branching model.
* `integration-guide.md` – External dependencies and integration notes.

### 05-testing/

* `strategy.md` – Test strategy, environments, tools.
* `manual-cases.md` – Manual test cases.
* `automation/` – Automation test scripts and framework docs.
* `performance/plan.md` – Load/performance testing plan.
* `performance/results.md` – Test run results and reports.

### 06-go-live/

* `deployment-guide.md` – Step-by-step deployment instructions.
* `release-notes.md` – Version history, changes, known issues.
* `cutover-plan.md` – Go-live tasks, rollback plan, responsibilities.

### 07-ops/

* `runbook.md` – Daily operational playbook.
* `monitoring.mmd` – Monitoring/alerting setup diagram.
* `incident-playbook.md` – Incident management and escalation.
* `post-implementation-report.md` – Lessons learned and KPIs.

### Supporting

* `diagrams/` – Rendered exports (`mermaid/` and `drawio/`).
* `meta/taxonomy.yaml` – Controlled vocabulary for tags.
* `meta/doc-index.csv` – Index of all docs (`id,path,tags,owner,updated`).
* `meta/ai-intake.md` – Guide for AI tools on how to read/use repo content.


---

## 📂 `assets/`

Images, logos, and supporting files not generated from diagrams.


---

## 📂 `scripts/`

* `render.mjs` – Script to render Mermaid diagrams into SVG/PNG.
* `validate-docs.mjs` – Lint/check docs (frontmatter, broken links, etc.).


---

## 🧭 Usage Workflow


1. **Author docs** → Use Markdown + YAML frontmatter.
2. **Add diagrams** → Create in `.mmd` or `.drawio`; export SVGs into `diagrams/`.
3. **Update index** → Add/update row in `meta/doc-index.csv`.
4. **Use tasks** → Run VS Code tasks (`docs:build-all`) to render diagrams and lint docs.
5. **Leverage AI** → Use `_prompt-kit/` + Copilot instructions for drafting and extending docs.This repository contains documentation and assets for project delivery.


