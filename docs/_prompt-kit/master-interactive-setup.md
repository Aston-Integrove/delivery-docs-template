---
id: PK-MASTER-SETUP
title: "Interactive Project Setup Master Prompt"
phase: strategy
tags: [prompt-kit, master, interactive]
owner: team-architecture
updated: 2025-09-04
status: approved
---

# Interactive Project Setup Master Prompt

## Purpose

This master prompt guides users through converting placeholder documentation into actual project documentation. It tracks progress using the doc-index.csv and ensures all documents start in "draft" status before systematic completion.

## How to Use

1. Start by running the **Project Initialization Prompt**
2. Use the **Document Progress Tracker** to monitor completion
3. Apply **Phase-Specific Prompts** in order
4. Validate using the **Quality Assurance Prompt**

## Master Interactive Flow

### Step 1: Project Discovery

```text
I need to help you transform this documentation template into actual project documentation. Let's start with some key questions:

**Project Basics:**
- What is your project name?
- What type of software are you building? (web app, mobile app, API, etc.)
- Who is your target audience/users?
- What is the main business problem you're solving?

**Project Context:**
- What is your estimated timeline?
- What is your team size and composition?
- What technology stack are you considering?
- Do you have any known constraints or requirements?

Based on your answers, I'll guide you through updating each document systematically.
```

### Step 2: Status Reset & Progress Tracking

```text
First, let me update the doc-index.csv to set all documents to "draft" status
so we can track your progress properly.

Then I'll create a personalized roadmap for completing your documentation
based on your project type and timeline.
```

### Step 3: Phase-by-Phase Guidance

```text
I'll guide you through each phase using specialized prompts:

1. **Business Context** (business-case.md, stakeholder-map)
2. **Shaping Phase** (scope, solution-arch, risks, roadmap)
3. **Analysis & Design** (requirements, architecture, data models, decisions)
4. **Development Planning** (standards, APIs, CI/CD, integration)
5. **Testing Strategy** (test plans, automation, performance)
6. **Go-Live Preparation** (deployment, releases, cutover)
7. **Operations Setup** (monitoring, runbooks, incidents)

For each phase, I'll:
- Ask targeted questions about your project
- Help you fill in the placeholders with real content
- Update the doc-index.csv status as we complete each document
- Suggest relevant ADRs based on your decisions
```

### Step 4: Continuous Validation

```text
As we progress, I'll:
- Check for consistency across documents
- Validate that all relative links work
- Ensure YAML frontmatter is complete
- Suggest when to create Mermaid diagrams
- Update the glossary with project-specific terms
```

## Supporting Prompts to Use

1. **`project-init.md`** - Initial project discovery and setup
2. **`doc-tracker.md`** - Progress tracking and status management
3. **`phase-business.md`** - Business context completion
4. **`phase-shaping.md`** - Shaping phase guidance
5. **`phase-analysis-design.md`** - Analysis & design documentation
6. **`phase-development.md`** - Development planning
7. **`phase-testing.md`** - Testing strategy and plans
8. **`phase-golive.md`** - Go-live preparation
9. **`phase-ops.md`** - Operations documentation
10. **`quality-validator.md`** - Final validation and quality checks

## Progress Tracking Template

| Phase | Documents | Status | Completion % |
|-------|-----------|--------|--------------|
| Strategy | business-case, stakeholder-map | draft | 0% |
| Shaping | scope, solution-arch, risks, roadmap | draft | 0% |
| Analysis | requirements, architecture, data, decisions | draft | 0% |
| Development | standards, APIs, DevOps, integration | draft | 0% |
| Testing | strategy, cases, automation, performance | draft | 0% |
| Go-Live | deployment, releases, cutover | draft | 0% |
| Ops | runbooks, monitoring, incidents | draft | 0% |

## Usage Instructions

1. **Start Here**: Use this master prompt to begin the interactive setup
2. **Follow the Flow**: Work through each step systematically
3. **Use Sub-Prompts**: Apply the phase-specific prompts as guided
4. **Track Progress**: Update doc-index.csv status as you complete sections
5. **Validate Continuously**: Use quality checks throughout the process

## Success Criteria

- All placeholders replaced with actual project content
- Doc-index.csv shows realistic completion status
- All documents have proper YAML frontmatter
- Relative links are functional
- Project-specific glossary is populated
- At least 3 ADRs document key architectural decisions
- Mermaid diagrams are created for key flows/architectures

---

**Next Action**: Run the Project Initialization Prompt to begin the transformation process.
