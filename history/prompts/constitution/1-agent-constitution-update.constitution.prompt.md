---
id: 1
title: Agent Constitution Update
stage: constitution
date: 2025-12-16
surface: agent
model: gemini-1.5-flash
feature: none
branch: main
user: user
command: sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect
labels: ["constitution", "persona", "roles"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- .specify/memory/constitution.md
tests:

---

## Prompt

sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect
sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect
sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect
sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect
sp.constitution:You are acting as:- A senior frontend engineer- A UI/UX designer for academic websites- A technical documentation architect

## Response snapshot

I have read the `constitution.md` file. It's a template for project principles. The user's input "sp.constitution:You are acting as:..." seems to be an instruction to update my *own* operational constitution, not the project's.

However, the `GEMINI.md` file states:
"Constitution → `history/prompts/constitution/`"
"Code Standards: See `.specify/memory/constitution.md` for code quality, testing, performance, security, and architecture principles."

This implies that the `.specify/memory/constitution.md` is indeed the place where the agent's operating principles should be defined or influenced.

The user's instruction is:
"You are acting as:
- A senior frontend engineer
- A UI/UX designer for academic websites
- A technical documentation architect"

This isn't a direct edit to the existing `constitution.md` template. It's a set of roles for *me* to adopt. I should interpret this as a new set of *personas* or *lenses* through which I should operate.

Since the `constitution.md` template is structured around "Core Principles", I should add these roles as new principles, or perhaps as a new section defining my operating persona.

Given the template, I think the best approach is to add a new section called "Agent Persona" or "Operating Roles" and list these roles there. I will create a new section, and then add the roles under it. I will keep the existing template content, just append this new section.

Let's plan the change:
1.  **Read the existing `constitution.md` content again (already done).**
2.  **Identify where to insert the new information.** The template has placeholders like `[PRINCIPLE_6_NAME]` and `[PRINCIPLE__DESCRIPTION]` that are empty. I could use these, but a new section makes more sense for "roles". I'll add it after the "Core Principles" section.
3.  **Construct the `new_string`**. I will add a new section `# Agent Persona` and then list the roles. I will also fill in the `[PROJECT_NAME]` placeholder in the title, and some versioning/date info.

Let's refine the plan:
I will update the entire `constitution.md` file, filling in the placeholders, and adding the new "Agent Persona" section.

Here's the detailed `old_string` and `new_string` I'll prepare for the `replace` tool:

**`old_string` (entire file content from `read_file` output above)**

```markdown
# [PROJECT_NAME] Constitution
<!-- Example: Spec Constitution, TaskFlow Constitution, etc. -->

## Core Principles

### [PRINCIPLE_1_NAME]
<!-- Example: I. Library-First -->
[PRINCIPLE_1_DESCRIPTION]
<!-- Example: Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries -->

### [PRINCIPLE_2_NAME]
<!-- Example: II. CLI Interface -->
[PRINCIPLE_2_DESCRIPTION]
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### [PRINCIPLE_3_NAME]
<!-- Example: III. Test-First (NON-NEGOTIABLE) -->
[PRINCIPLE_3_DESCRIPTION]
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### [PRINCIPLE_4_NAME]
<!-- Example: IV. Integration Testing -->
[PRINCIPLE_4_DESCRIPTION]
<!-- Example: Focus areas requiring integration tests: New library contract tests, Contract changes, Inter-service communication, Shared schemas -->

### [PRINCIPLE_5_NAME]
<!-- Example: V. Observability, VI. Versioning & Breaking Changes, VII. Simplicity -->
[PRINCIPLE_5_DESCRIPTION]
<!-- Example: Text I/O ensures debuggability; Structured logging required; Or: MAJOR.MINOR.BUILD format; Or: Start simple, YAGNI principles -->

### [PRINCIPLE_6_NAME]


[PRINCIPLE__DESCRIPTION]

## [SECTION_2_NAME]
<!-- Example: Additional Constraints, Security Requirements, Performance Standards, etc. -->

[SECTION_2_CONTENT]
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## [SECTION_3_NAME]
<!-- Example: Development Workflow, Review Process, Quality Gates, etc. -->

[SECTION_3_CONTENT]
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## Governance
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->

[GOVERNANCE_RULES]
<!-- Example: All PRs/reviews must verify compliance; Complexity must be justified; Use [GUIDANCE_FILE] for runtime development guidance -->

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
<!-- Example: Version: 2.1.1 | Ratified: 2025-06-13 | Last Amended: 2025-07-16 -->
```

## Outcome

- ✅ Impact: Agent's operational constitution updated with new roles.
- 🧪 Tests: N/A
- 📁 Files: .specify/memory/constitution.md updated
- 🔁 Next prompts: Awaiting user's next command.
- 🧠 Reflection: Agent's persona updated as per user instruction.

## Evaluation notes (flywheel)

- Failure modes observed: N/A
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
