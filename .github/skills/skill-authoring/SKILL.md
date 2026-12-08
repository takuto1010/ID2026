---
name: skill-authoring
description: 'Create reusable VS Code agent skills and custom workflows. Use for packaging step-by-step procedures into SKILL.md files, deciding between skills, prompts, and instructions, and validating discovery and quality before finalizing.'
argument-hint: 'Describe the workflow or checklist you want to turn into a reusable skill'
user-invocable: true
disable-model-invocation: false
---

# Skill Authoring

## When to Use
- You want to turn a repeatable workflow into a reusable custom skill.
- You need to document a task with steps, branching logic, and completion checks.
- You are deciding whether the right customization is a skill, prompt, instruction, or agent.
- You need a reliable pattern for creating and validating a SKILL.md file.

## Objective
Create a concise, discoverable skill that helps an agent or user apply a repeatable process consistently. The skill should be scoped clearly, include decision points, and include a validation checklist so it is easy to trust and reuse.

## Procedure

### 1. Define the outcome and scope
- Identify the result the skill should produce.
- Decide whether the workflow is for the whole project or for a personal workflow.
- Choose the correct location:
  - Project-scoped: .github/skills/<skill-name>/
  - Personal-scoped: ~/.copilot/skills/<skill-name>/ or equivalent user folder

### 2. Confirm the right customization type
Use this decision logic:
- If the workflow is broad and applies across many tasks, prefer an instruction.
- If the task is a single focused action with inputs, prefer a prompt.
- If the workflow is multi-step, repeatable, and can include bundled resources, prefer a skill.
- If the workflow needs context isolation or different tool restrictions, prefer a custom agent.

### 3. Extract the workflow
Capture the actual process being followed:
- Step-by-step actions
- Branching or alternative paths
- Decision points and trigger conditions
- Quality criteria or completion checks
- Known pitfalls or anti-patterns

### 4. Draft the skill structure
Create a SKILL.md file with:
- Frontmatter with a valid name and description
- A clear title and use-case section
- A short explanation of when to use the skill
- Ordered steps for execution
- Validation criteria at the end

### 5. Write a strong description
The description is the discovery layer. Make it keyword-rich and specific.
Good description patterns:
- Use when: creating reusable skills
- Use for: packaging multi-step workflows
- Use to: validate project setup and step-by-step procedures

Avoid vague phrases such as “helpful workflow” or “general guidance.”

### 6. Validate before finishing
Check the skill against this list:
- Name matches the folder name.
- Description is present and clearly signals use cases.
- Workflow is concrete and ordered.
- Decision points are explicit.
- Completion checks are included.
- The file is in the correct project or user location.
- Frontmatter is valid YAML.

### 7. Add bundled assets only if needed
If the workflow depends on scripts, templates, checklists, or references, place them in the same skill folder and link them with relative paths.
Keep the main SKILL.md concise and focus it on the procedure and decision flow.

## Quality Criteria
A strong skill is:
- Specific about when it should be used
- Easy to discover by keywords
- Clear about scope and outcome
- Written as a repeatable process rather than general advice
- Easy to validate at the end of the run

## Example prompts for this skill
- Create a project-scoped skill for reviewing HTML/CSS assignments before submission.
- Turn this debugging checklist into a reusable skill for frontend issue triage.
- Draft a personal skill for setting up and validating a new web project.
- Build a skill that explains when to use instructions, prompts, and skills.

## Related customizations to create next
- A project instruction for code review standards
- A prompt for generating feature requirements
- A custom agent for multi-stage debugging workflows
- A skill for frontend testing and validation
