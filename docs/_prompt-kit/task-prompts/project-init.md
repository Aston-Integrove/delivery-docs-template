---
id: PK-TASK-PROJECT-INIT
title: "Project Initialization Prompt"
phase: strategy
tags: [prompt-kit, initialization, discovery]
owner: team-architecture
updated: 2025-09-04
status: approved
---

# Project Initialization Prompt

## Purpose

This prompt conducts the initial project discovery and sets up the documentation structure for a real project.

## Initialization Script

```text
🚀 **Project Documentation Setup**

I'm going to help you transform this template into documentation for your actual project.
This process will take about 30-45 minutes depending on your project complexity.

**STEP 1: Project Discovery**

Let's start with the basics:

1. **Project Identity**
   - What is your project name?
   - What is the project code/identifier (if any)?
   - Who is the project sponsor/owner?

2. **Project Type & Scope**
   - What type of software are you building?
     (web application, mobile app, API service, desktop app, etc.)
   - What is the main business problem you're solving?
   - Who are your primary users/customers?

3. **Technical Context**
   - What technology stack are you using or considering?
   - Are there any existing systems you need to integrate with?
   - What platform will this run on? (cloud, on-premise, hybrid)

4. **Project Constraints**
   - What is your target timeline?
   - What is your team size and composition?
   - Are there any specific compliance requirements? (GDPR, HIPAA, etc.)
   - What is your budget range? (high/medium/low)

5. **Success Criteria**
   - How will you measure project success?
   - What are the key performance indicators?
   - What would failure look like?

**STEP 2: Documentation Scope**

Based on your answers, I'll recommend which documents to prioritize:

- **Minimal Viable Documentation** (small projects, tight timeline)
- **Standard Documentation** (typical projects)
- **Comprehensive Documentation** (large, complex, or regulated projects)

**STEP 3: Initial Setup**

I'll help you:
1. Update the doc-index.csv with realistic timelines
2. Set all document statuses to "draft"
3. Create a personalized completion roadmap
4. Update the glossary with your project-specific terms
5. Set up your first ADR template

**Ready to begin?**

Please answer the questions above, and I'll create your personalized documentation plan.
```

## Follow-up Actions

After receiving the user's responses:

1. **Update doc-index.csv**: Set all statuses to "draft" and assign realistic owners
2. **Create project roadmap**: Based on timeline and complexity
3. **Initialize glossary**: Add project-specific terms
4. **Set documentation priorities**: Recommend which docs to complete first
5. **Create first ADR template**: For the main technology decisions

## Next Steps

- Proceed to **Document Progress Tracker** for ongoing management
- Use **Phase-Specific Prompts** based on project priorities
- Begin with **Business Context Phase** for most projects
