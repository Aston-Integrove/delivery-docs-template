---
id: PK-TASK-DOC-TRACKER
title: "Document Progress Tracker Prompt"
phase: strategy
tags: [prompt-kit, tracking, progress]
owner: team-architecture
updated: 2025-09-04
status: approved
---

# Document Progress Tracker Prompt

## Purpose

This prompt helps track and manage documentation completion progress using the doc-index.csv file.

## Progress Tracking Script

```text
📊 **Documentation Progress Tracker**

I'll help you track your documentation progress and manage the completion workflow.

**CURRENT STATUS CHECK**

Let me review your doc-index.csv to see current progress:

1. **Phase Completion Overview**
   - Strategy Phase: [X/Y] documents complete
   - Shaping Phase: [X/Y] documents complete
   - Analysis & Design: [X/Y] documents complete
   - Development: [X/Y] documents complete
   - Testing: [X/Y] documents complete
   - Go-Live: [X/Y] documents complete
   - Operations: [X/Y] documents complete

2. **Priority Documents** (blocking other work)
   - [ ] Business Case (needed for stakeholder buy-in)
   - [ ] Scope Definition (needed for requirements)
   - [ ] Solution Architecture (needed for detailed design)
   - [ ] System Architecture (needed for development planning)

3. **Status Distribution**
   - Draft: [X] documents
   - In-Review: [X] documents
   - Approved: [X] documents

**WHAT WOULD YOU LIKE TO DO?**

A. **Review Progress**: Show detailed status of all documents
B. **Update Status**: Mark documents as complete/in-review/approved
C. **Find Blockers**: Identify dependencies preventing progress
D. **Set Priorities**: Determine which documents to work on next
E. **Generate Report**: Create progress summary for stakeholders

**DOCUMENT STATUS MANAGEMENT**

When you complete a document, I'll help you:
1. Update the status in doc-index.csv
2. Check for dependent documents that can now be started
3. Validate that required fields are complete
4. Update the progress tracking table

**QUALITY GATES**

Before marking a document as "approved":
- [ ] All placeholders replaced with actual content
- [ ] YAML frontmatter complete and accurate
- [ ] Relative links tested and working
- [ ] Content reviewed by assigned owner
- [ ] Dependencies and references validated

Which option would you like to start with?
```

## Status Update Templates

### Draft to In-Review

```text
Document: [DOCUMENT-ID]
Status: draft → in-review
Checklist:
- [ ] Content complete (no placeholders)
- [ ] YAML frontmatter accurate
- [ ] Owner assigned for review
- [ ] Links validated
```

### In-Review to Approved

```text
Document: [DOCUMENT-ID]
Status: in-review → approved
Checklist:
- [ ] Content reviewed and approved by owner
- [ ] Technical accuracy validated
- [ ] Consistency with other documents checked
- [ ] Ready for stakeholder consumption
```

## Dependencies Management

```text
**Document Dependencies**

Before starting a document, ensure these prerequisites are complete:

- **Functional Requirements** → requires Business Case, Scope
- **System Architecture** → requires Solution Architecture, NFRs
- **API Design** → requires System Architecture, Data Models
- **Test Strategy** → requires Functional Requirements
- **Deployment Guide** → requires System Architecture, DevOps Pipeline
```
