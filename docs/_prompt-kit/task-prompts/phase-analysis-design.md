
---

## id: PK-TASK-PHASE-ANALYSIS-DESIGN
title: "Analysis & Design Phase Prompt"
phase: analysis-design
tags: \[prompt-kit, requirements, architecture\]
owner: team-architecture
updated: 2025-09-04
status: approved

# Analysis & Design Phase Prompt

## Purpose

This prompt guides completion of the analysis and design phase documentation including requirements, system architecture, data models, and architectural decisions.

## Analysis & Design Completion Script

```text
🏗️ **Analysis & Design Phase Documentation**

Now let's define the detailed requirements and system design.

**DOCUMENTS TO COMPLETE:**
1. Functional Requirements (functional-requirements.md)
2. Non-Functional Requirements (nonfunctional-requirements.md)
3. System Architecture (system-architecture.mmd)
4. Entity Relationship Diagram (data/erd.mmd)
5. UI Wireflows (ui/wireflows.mmd)
6. Architecture Decision Records (decisions/ADR-*.md)
7. Decision Log (decisions/decision-log.md)

---

**FUNCTIONAL REQUIREMENTS**

Let's define what the system must do:

**User Stories Format:**
For each major user type, we'll create stories like:
- As a [user type], I want [goal] so that [benefit]
- Acceptance criteria for each story
- Priority (Must Have, Should Have, Could Have, Won't Have)

**Core User Journeys:**
- What are the main paths users will take through your system?
- What are the edge cases and error scenarios?
- How do different user types interact with the system?

**Functional Areas:**
- Authentication & Authorization
- Core Business Logic
- Data Management
- Integration Points
- Reporting & Analytics
- Administration

**Business Rules:**
- What business logic must be enforced?
- What validation rules apply?
- What workflow rules exist?
- What approval processes are needed?

---

**NON-FUNCTIONAL REQUIREMENTS**

Let's define how the system must perform:

**Performance Requirements:**
- How many concurrent users must be supported?
- What response time targets do you have?
- What throughput requirements exist?
- What are your peak load scenarios?

**Scalability Requirements:**
- How will usage grow over time?
- What scaling approach will you use?
- What are your capacity planning needs?

**Security Requirements:**
- What authentication methods will you use?
- What authorization model applies?
- What data protection is required?
- What audit/logging is needed?
- Any compliance requirements (GDPR, HIPAA, etc.)?

**Availability Requirements:**
- What uptime targets do you have?
- What are your maintenance windows?
- What disaster recovery is needed?
- What backup/restore requirements exist?

**Usability Requirements:**
- What devices/browsers must be supported?
- What accessibility requirements apply?
- What user experience standards exist?

---

**SYSTEM ARCHITECTURE**

Let's design the system structure:

**High-Level Components:**
- What are the main system layers?
- How do components communicate?
- What are the key services/modules?
- How is data managed and stored?

**Technology Architecture:**
- What is your application architecture pattern?
- What frameworks and libraries will you use?
- How will you handle caching?
- What database approach will you take?

**Integration Architecture:**
- How will you integrate with external systems?
- What APIs will you expose/consume?
- How will you handle data synchronization?
- What messaging/event patterns will you use?

**Deployment Architecture:**
- How will components be deployed?
- What infrastructure do you need?
- How will you handle configuration?
- What monitoring/logging will you implement?

---

**DATA MODELING**

Let's design your data structure:

**Core Entities:**
- What are the main business objects?
- How do entities relate to each other?
- What are the key attributes for each entity?
- What are the cardinality rules?

**Data Flow:**
- How does data enter the system?
- How is data transformed/processed?
- Where is data stored?
- How is data archived/purged?

**Data Governance:**
- Who owns different data elements?
- What data quality rules apply?
- How is sensitive data protected?
- What data retention rules exist?

---

**UI/UX DESIGN**

Let's map the user interface:

**User Interface Structure:**
- What are the main screens/pages?
- How do users navigate between screens?
- What are the key user workflows?
- How do you handle responsive design?

**Interaction Patterns:**
- What UI components will you use?
- How do you handle form validation?
- What feedback do you provide to users?
- How do you handle errors gracefully?

---

**ARCHITECTURAL DECISIONS**

For each major decision, we'll create an ADR:

**Technology Decisions:**
- Programming language/framework choice
- Database selection
- Cloud platform selection
- Third-party service selections

**Architecture Decisions:**
- Microservices vs monolith
- Synchronous vs asynchronous processing
- Data storage patterns
- Security implementation approach

**Integration Decisions:**
- API design patterns (REST, GraphQL, etc.)
- Authentication/authorization approach
- Event handling patterns
- Error handling strategies

**ADR Template for each decision:**
- Context: What situation led to this decision?
- Decision: What did you decide?
- Status: Proposed/Accepted/Deprecated/Superseded
- Consequences: What are the results of this decision?
- Alternatives: What other options were considered?

Ready to start with functional requirements?
```

## Deliverables Checklist

### Functional Requirements

- [ ] User stories with acceptance criteria
- [ ] Business rules documented
- [ ] Core workflows defined
- [ ] Edge cases identified
- [ ] Integration requirements specified

### Non-Functional Requirements

- [ ] Performance targets defined
- [ ] Security requirements specified
- [ ] Scalability needs documented
- [ ] Availability targets set
- [ ] Compliance requirements identified

### System Architecture

- [ ] Component diagram created
- [ ] Technology stack defined
- [ ] Integration approach documented
- [ ] Deployment model specified
- [ ] Data flow documented

### Data Model

- [ ] Entity relationship diagram created
- [ ] Key entities identified
- [ ] Relationships defined
- [ ] Data governance specified
- [ ] Storage approach documented

### UI Design

- [ ] Key screens/workflows mapped
- [ ] Navigation flow defined
- [ ] Responsive design considered
- [ ] Accessibility requirements met

### Architecture Decisions

- [ ] At least 3 ADRs created
- [ ] Major technology decisions documented
- [ ] Architecture patterns selected
- [ ] Integration approaches defined
- [ ] Decision log maintained

## Next Phase

After completing analysis & design:

* Validate designs with development team
* Review with stakeholders for approval
* Update doc-index.csv statuses
* Proceed to **Development Phase** planning


