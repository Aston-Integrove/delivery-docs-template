
---

## id: PK-TASK-QUALITY-VALIDATOR
title: "Quality Validation Prompt"
phase: strategy
tags: \[prompt-kit, quality, validation\]
owner: team-architecture
updated: 2025-09-04
status: approved

# Quality Validation Prompt

## Purpose

This prompt provides comprehensive quality validation for completed documentation to ensure consistency, completeness, and usability.

## Quality Validation Script

```text
✅ **Documentation Quality Validation**

I'll perform a comprehensive quality check on your documentation to ensure it meets professional standards.

**VALIDATION CATEGORIES:**

1. **Content Completeness**
2. **Technical Accuracy**
3. **Consistency & Standards**
4. **Usability & Navigation**
5. **Maintenance & Sustainability**

---

**CONTENT COMPLETENESS CHECK**

Let me verify all required content is present:

**Document Coverage:**
- [ ] All doc-index.csv entries have corresponding files
- [ ] No placeholder content remains in documents
- [ ] All required sections are completed
- [ ] Cross-references between documents exist

**YAML Frontmatter:**
- [ ] All documents have complete frontmatter
- [ ] IDs follow naming convention
- [ ] Phases are correctly assigned
- [ ] Tags are meaningful and consistent
- [ ] Owners are assigned and valid
- [ ] Updated dates are current

**Content Depth:**
- [ ] Business case has quantifiable metrics
- [ ] Requirements are testable and measurable
- [ ] Architecture decisions are justified
- [ ] Risks have mitigation strategies
- [ ] Processes have clear steps

---

**TECHNICAL ACCURACY VALIDATION**

**Architecture Consistency:**
- [ ] Solution architecture aligns with system architecture
- [ ] Technology choices are consistent across documents
- [ ] Integration points are consistently described
- [ ] Data models align with architectural decisions

**Requirement Traceability:**
- [ ] Functional requirements trace to business case
- [ ] Non-functional requirements are measurable
- [ ] Test cases trace to requirements
- [ ] Architecture supports all requirements

**Technical Feasibility:**
- [ ] Technology stack is realistic for timeline
- [ ] Resource estimates align with complexity
- [ ] Dependencies are achievable
- [ ] Performance targets are realistic

---

**CONSISTENCY & STANDARDS CHECK**

**Naming Conventions:**
- [ ] Document IDs follow pattern (ABC-0001)
- [ ] File names match document titles
- [ ] Terms are used consistently across documents
- [ ] Acronyms are defined in glossary

**Cross-Reference Integrity:**
- [ ] All internal links work correctly
- [ ] Referenced documents exist
- [ ] ADR references are accurate
- [ ] Diagram references are current

**Style Consistency:**
- [ ] Markdown formatting is consistent
- [ ] Headers follow hierarchy rules
- [ ] Lists use consistent formatting
- [ ] Code blocks have language tags

---

**USABILITY & NAVIGATION**

**Navigation Structure:**
- [ ] Navigation file (_nav.md) is complete
- [ ] Document hierarchy is logical
- [ ] Related documents are linked
- [ ] Index/glossary is comprehensive

**Stakeholder Accessibility:**
- [ ] Executive summary exists for business docs
- [ ] Technical complexity is appropriate for audience
- [ ] Jargon is explained or avoided
- [ ] Visual aids support understanding

**Actionability:**
- [ ] Next steps are clear in each document
- [ ] Responsibilities are assigned
- [ ] Timelines are realistic
- [ ] Success criteria are measurable

---

**MAINTENANCE & SUSTAINABILITY**

**Version Control:**
- [ ] Change history is documented
- [ ] Document owners are contactable
- [ ] Review cycles are established
- [ ] Update triggers are defined

**Future Maintenance:**
- [ ] Documents will scale with project growth
- [ ] Knowledge transfer approach is documented
- [ ] Tool dependencies are minimal
- [ ] Backup/recovery process exists

---

**VALIDATION REPORT TEMPLATE**

After validation, I'll provide:

**PASSED ITEMS** ✅
- List of fully compliant areas

**WARNING ITEMS** ⚠️
- Areas needing attention but not blocking
- Recommendations for improvement

**FAILED ITEMS** ❌
- Critical issues that must be addressed
- Required actions before approval

**IMPROVEMENT RECOMMENDATIONS** 💡
- Optional enhancements for better quality
- Best practice suggestions

**NEXT STEPS**
- Priority order for addressing issues
- Estimated effort for fixes
- Validation recheck process

Would you like me to run the full validation on your documentation?
```

## Validation Checklist Template

### Critical Issues (Must Fix)

- [ ] Missing required documents
- [ ] Incomplete YAML frontmatter
- [ ] Broken internal links
- [ ] Placeholder content remaining
- [ ] Inconsistent terminology

### Quality Issues (Should Fix)

- [ ] Inconsistent formatting
- [ ] Missing cross-references
- [ ] Unclear success criteria
- [ ] Missing risk mitigations
- [ ] Incomplete glossary

### Enhancement Opportunities (Could Improve)

- [ ] Add visual diagrams
- [ ] Improve navigation
- [ ] Add examples/templates
- [ ] Include decision rationale
- [ ] Enhance stakeholder summaries

## Post-Validation Actions

```text
**REMEDIATION WORKFLOW**

1. **Fix Critical Issues**: Address all must-fix items
2. **Quality Pass**: Resolve should-fix items
3. **Enhancement Review**: Consider improvement opportunities
4. **Final Validation**: Re-run quality check
5. **Approval Process**: Submit for stakeholder approval
6. **Maintenance Setup**: Establish ongoing quality processes
```


