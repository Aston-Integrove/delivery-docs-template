
---

## id: PK-TASK-PHASE-SHAPING
title: "Shaping Phase Prompt"
phase: shaping
tags: \[prompt-kit, scope, architecture, risks\]
owner: team-architecture
updated: 2025-09-04
status: approved

# Shaping Phase Prompt

## Purpose

This prompt guides completion of the shaping phase documentation including scope, solution architecture, risks, and roadmap.

## Shaping Phase Completion Script

```text
🎯 **Shaping Phase Documentation**

Now let's define the project scope and high-level solution approach.

**DOCUMENTS TO COMPLETE:**
1. Scope Definition (scope.md)
2. Solution Architecture (solution-arch.mmd)
3. Risk Register (risks.md)
4. Delivery Roadmap (roadmap.mmd)

---

**SCOPE DEFINITION**

Let's clearly define what's in and out of scope:

**In Scope - Core Features:**
- What are the must-have features for MVP?
- What user journeys must be supported?
- Which integrations are essential?
- What platforms/devices must be supported?

**In Scope - Non-Functional:**
- What are your performance requirements?
- What security requirements must be met?
- What compliance standards apply?
- What availability/uptime is required?

**Out of Scope:**
- What features are explicitly NOT included?
- What integrations are deferred to later phases?
- What platforms/devices are not supported?
- What functionality exists elsewhere and won't be replicated?

**Assumptions:**
- What are you assuming about user behavior?
- What technical assumptions are you making?
- What business process assumptions exist?

**Constraints:**
- What technology constraints exist?
- What budget/resource constraints apply?
- What timeline constraints are fixed?
- What regulatory/compliance constraints exist?

**Dependencies:**
- What external systems must be available?
- What other projects must complete first?
- What vendor/partner dependencies exist?
- What internal team dependencies exist?

---

**SOLUTION ARCHITECTURE**

Let's design the high-level solution:

**System Context:**
- What are the main user types?
- What external systems will you integrate with?
- What are the key data flows?

**Core Components:**
- What are the main application layers?
- What are the key services/modules?
- How will data be stored and managed?
- What security components are needed?

**Technology Approach:**
- What is your preferred technology stack?
- Will this be cloud-native, on-premise, or hybrid?
- What deployment model will you use?
- What third-party services will you leverage?

**Integration Points:**
- How will you integrate with existing systems?
- What APIs will you expose or consume?
- What data synchronization is needed?
- How will you handle authentication/authorization?

---

**RISK ASSESSMENT**

Let's identify and plan for key risks:

**Technical Risks:**
- What technology risks concern you?
- Are there any unproven technologies in your stack?
- What integration challenges do you anticipate?
- What performance/scalability risks exist?

**Project Risks:**
- What resource/staffing risks exist?
- Are there any timeline risks?
- What scope creep risks do you see?
- What budget risks are present?

**Business Risks:**
- What market/competitive risks exist?
- Are there any regulatory/compliance risks?
- What user adoption risks concern you?
- What operational risks exist post-launch?

For each risk, we'll document:
- Impact (High/Medium/Low)
- Probability (High/Medium/Low)
- Mitigation strategy
- Contingency plan
- Owner responsible for monitoring

---

**DELIVERY ROADMAP**

Let's create your delivery timeline:

**Major Milestones:**
- When will requirements be finalized?
- When will design/architecture be complete?
- When will development phases complete?
- When will testing phases complete?
- When is your target go-live date?

**Release Strategy:**
- Will you do a big-bang release or phased rollout?
- What would a minimum viable product look like?
- How will you handle data migration?
- What is your rollback strategy?

**Resource Planning:**
- When do you need each team role?
- Are there any resource constraints by time period?
- What external dependencies affect timing?

Ready to start with scope definition?
```

## Deliverables Checklist

### Scope Document

- [ ] In-scope features clearly defined
- [ ] Out-of-scope items explicitly listed
- [ ] Assumptions documented
- [ ] Constraints identified
- [ ] Dependencies mapped
- [ ] Success criteria defined

### Solution Architecture

- [ ] High-level system diagram created
- [ ] Technology stack selected
- [ ] Integration approach defined
- [ ] Security approach outlined
- [ ] Deployment model chosen

### Risk Register

- [ ] All major risks identified
- [ ] Impact and probability assessed
- [ ] Mitigation strategies defined
- [ ] Risk owners assigned
- [ ] Monitoring approach established

### Delivery Roadmap

- [ ] Major milestones defined
- [ ] Dependencies identified
- [ ] Resource requirements mapped
- [ ] Release strategy documented
- [ ] Timeline validated with team

## Next Phase

After completing shaping phase:

* Validate with stakeholders and technical team
* Update doc-index.csv status to "in-review"
* Proceed to **Analysis & Design Phase**


