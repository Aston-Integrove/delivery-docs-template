---
id: PK-README
title: "Prompt Kit Usage Guide"
phase: strategy
tags: [prompt-kit, guide, instructions]
owner: team-architecture
updated: 2025-09-04
status: approved
---

# Prompt Kit Usage Guide

This directory contains an interactive prompt system to guide users through transforming placeholder documentation into actual project documentation.

## 🚀 Quick Start

1. **Begin with the Master Prompt**: Start with `master-interactive-setup.md`
2. **Initialize Your Project**: Use `task-prompts/project-init.md`
3. **Track Progress**: Use `task-prompts/doc-tracker.md` throughout
4. **Work Through Phases**: Use phase-specific prompts in order
5. **Validate Quality**: Use `task-prompts/quality-validator.md` at the end

## 📁 Prompt Structure

### Master Control

- **`master-interactive-setup.md`** - Main orchestration prompt that guides the entire process

### System Prompts

- **`system-prompts/doc-updater.md`** - Manages doc-index.csv updates and progress tracking

### Task Prompts

- **`task-prompts/project-init.md`** - Initial project discovery and setup
- **`task-prompts/doc-tracker.md`** - Progress tracking and status management
- **`task-prompts/phase-business.md`** - Business context completion
- **`task-prompts/phase-shaping.md`** - Shaping phase guidance
- **`task-prompts/phase-analysis-design.md`** - Analysis & design documentation
- **`task-prompts/quality-validator.md`** - Final validation and quality checks

## 🔄 Workflow Process

### Phase 1: Initialization

```text
1. Use master-interactive-setup.md to understand the process
2. Run project-init.md to gather project information
3. System updates doc-index.csv to set all docs to "draft"
4. Personalized roadmap created based on project complexity
```

### Phase 2: Document Completion

```text
For each project phase:
1. Use appropriate phase-specific prompt
2. Answer guided questions to replace placeholders
3. System updates document status as you progress
4. Track dependencies and blockers
5. Validate content before moving to next phase
```

### Phase 3: Quality Assurance

```text
1. Run quality-validator.md for comprehensive review
2. Address any identified issues
3. Final validation and approval process
4. Update all statuses to "approved"
```

## 📊 Progress Tracking

The system uses `docs/meta/doc-index.csv` to track:

- **Document Status**: draft → in-review → approved
- **Completion Progress**: Phase-by-phase percentages
- **Dependencies**: Which documents block others
- **Ownership**: Who is responsible for each document

### Status Meanings

- **draft**: Document contains placeholders, work in progress
- **in-review**: Content complete, under review by owner
- **approved**: Reviewed and approved, ready for stakeholder use

## 🎯 Document Dependencies

The prompts respect these dependency chains:

```text
Business Case → Scope → Requirements
Solution Architecture → System Architecture → API Design
Requirements → Test Strategy → Test Cases
Architecture → Deployment Guide → Runbooks
```

## 💡 Best Practices

### When Using Prompts

1. **Work Sequentially**: Complete phases in order for best results
2. **Gather Information First**: Have stakeholders available for questions
3. **Update Frequently**: Keep doc-index.csv current as you progress
4. **Validate Often**: Use quality checks throughout, not just at the end
5. **Customize for Your Project**: Adapt the guidance to your specific needs

### Quality Guidelines

- **Replace All Placeholders**: No template text should remain
- **Complete YAML Frontmatter**: Every document needs proper metadata
- **Test All Links**: Ensure relative links work correctly
- **Use Consistent Terms**: Update glossary with project-specific vocabulary
- **Document Decisions**: Create ADRs for major architectural choices

## 🛠️ Customization

### Adapting for Your Organization

1. **Update Team Names**: Change "team-product", "team-architecture" etc. to your actual teams
2. **Modify Phases**: Adjust phase names to match your methodology
3. **Add Custom Prompts**: Create additional phase-specific prompts as needed
4. **Update Taxonomy**: Modify `docs/meta/taxonomy.yaml` for your organization's vocabulary

### Project-Specific Adjustments

- **Small Projects**: Focus on essential documents only
- **Large Projects**: Use all documentation types
- **Regulated Projects**: Add compliance-specific prompts
- **Agile Projects**: Create iterative documentation cycles

## 🔧 Integration with Tools

### VS Code Tasks

The prompts work with the existing VS Code tasks:

- **docs:render-mermaid**: Renders Mermaid diagrams as you create them
- **docs:lint-markdown**: Validates markdown quality

### Automation Opportunities

Consider automating:

- Doc-index.csv updates when files change
- Link validation across documents
- YAML frontmatter validation
- Progress reporting for stakeholders

## 📈 Success Metrics

Your documentation transformation is successful when:

- [ ] All placeholders replaced with actual project content
- [ ] Doc-index.csv shows realistic completion status
- [ ] All documents have proper YAML frontmatter
- [ ] Relative links are functional
- [ ] Project-specific glossary is populated
- [ ] At least 3 ADRs document key architectural decisions
- [ ] Mermaid diagrams exist for key flows/architectures
- [ ] Quality validation passes without critical issues

## 🆘 Troubleshooting

### Common Issues

**Prompts not working as expected?**
- Ensure you're following the sequence (master → init → phases)
- Check that doc-index.csv is properly formatted
- Verify file paths are correct

**Missing information?**
- Gather stakeholder input before starting
- Use the business context phase to clarify requirements
- Document assumptions when information is unavailable

**Quality issues?**
- Run quality-validator.md frequently, not just at the end
- Address critical issues before proceeding to next phase
- Validate with actual stakeholders, not just the prompts

## 📚 Additional Resources

- Review `docs/meta/ai-intake.md` for AI-specific guidance
- Check `docs/meta/taxonomy.yaml` for controlled vocabulary
- Use existing ADR examples as templates
- Reference the project README.md for overall structure guidance

---

**Need Help?** Contact the team-architecture for prompt kit support and customization assistance.
