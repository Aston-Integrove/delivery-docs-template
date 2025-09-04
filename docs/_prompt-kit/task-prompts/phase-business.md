
---

## id: PK-TASK-PHASE-BUSINESS
title: "Business Context Phase Prompt"
phase: strategy
tags: \[prompt-kit, business, stakeholders\]
owner: team-product
updated: 2025-09-04
status: approved

# Business Context Phase Prompt

## Purpose

This prompt guides completion of business context documentation including business case and stakeholder mapping.

## Business Context Completion Script

```text
📋 **Business Context Documentation**

Let's complete the foundational business documents for your project.

**DOCUMENTS TO COMPLETE:**
1. Business Case (business-case.md)
2. Stakeholder Map (stakeholder-map.drawio)

---

**BUSINESS CASE COMPLETION**

I'll ask you targeted questions to replace the placeholders in business-case.md:

**Problem Statement:**
- What specific business problem are you solving?
- Who is experiencing this problem?
- What is the impact of NOT solving this problem?
- How do you currently handle this problem (if at all)?

**Solution Overview:**
- What is your proposed solution in 2-3 sentences?
- How does this solution address the core problem?
- What makes this solution better than alternatives?

**Success Metrics:**
- How will you measure success? (KPIs, metrics)
- What are your target numbers? (users, revenue, efficiency gains)
- When do you expect to see results?
- How will you track and report on these metrics?

**Investment & ROI:**
- What is your estimated budget/investment?
- What are the expected benefits? (cost savings, revenue, efficiency)
- What is the expected ROI and payback period?
- What are the costs of NOT doing this project?

**Timeline & Milestones:**
- What is your target go-live date?
- What are the key milestones?
- Are there any critical deadlines we must meet?
- What are the dependencies on other projects/teams?

---

**STAKEHOLDER MAPPING**

I'll help you identify and map your stakeholders:

**Primary Stakeholders** (directly impacted):
- Who are the end users of this system?
- Who are the business sponsors/owners?
- Which teams will be directly affected?

**Secondary Stakeholders** (indirectly impacted):
- Which support teams will be involved?
- What compliance/legal teams need to review?
- Which external partners/vendors are involved?

**Decision Makers:**
- Who has final approval authority?
- Who controls the budget?
- Who can block or delay the project?

**Influence & Interest Matrix:**
- High Influence, High Interest (Manage Closely)
- High Influence, Low Interest (Keep Satisfied)
- Low Influence, High Interest (Keep Informed)
- Low Influence, Low Interest (Monitor)

**Ready to start?**

Please answer the Business Case questions first, then we'll move to stakeholder mapping.
```

## Completion Checklist

### Business Case Document

- [ ] Problem statement clearly defined
- [ ] Solution overview completed
- [ ] Success metrics with specific targets
- [ ] ROI calculation with realistic numbers
- [ ] Timeline with key milestones
- [ ] Assumptions and constraints documented
- [ ] YAML frontmatter updated

### Stakeholder Map

- [ ] All key stakeholders identified
- [ ] Roles and responsibilities defined
- [ ] Influence/interest levels mapped
- [ ] Communication preferences noted
- [ ] Escalation paths established
- [ ] Contact information included

## Next Phase

After completing business context:

* Update doc-index.csv status to "in-review"
* Proceed to **Shaping Phase** (scope, solution architecture, risks)
* Validate business case with key stakeholders before continuing


