<<<<<<< HEAD
<<<<<<< HEAD
# ARTEX VAPT Skills & Agent Prompt Pack

This pack contains 8 custom skills and 6 agent prompt overlays for an authorized VAPT workflow.

## Contents
- `skills/<skill-slug>/SKILL.md`: ARTEX-style skill directory layout (one SKILL.md per directory, YAML frontmatter with name and description).
- `agent-prompts/<agent-key>.md`: supplemental prompt overlays for ARTEX's built-in agent keys: `planner`, `worker`, `pentest`, `mainagent`, `goals`, `auto`.

## Installation
1. Extract the ZIP.
2. In ARTEX, open System → Skills and create/import each skill using its exact slug and the contents of its `SKILL.md`, if your installed UI supports file import. Otherwise create each skill manually and paste the frontmatter fields/content into the corresponding fields.
3. Review each skill description and keep its name exactly as the directory name.
4. In System → Agents / Agent Prompts, open the matching built-in agent key and incorporate the corresponding overlay into its existing prompt. Do not blindly replace the built-in prompt: preserve ARTEX's tool instructions, evidence workflow, safety doctrine and runtime placeholders.
5. Start with `planner`, `worker`, `pentest` and `mainagent`. Add `goals` and `auto` overlays only if you customize those roles.
6. Run a small authorized staging task and inspect Skill Library call history to confirm which skills were actually loaded.

## Important compatibility notes
- Agent prompt files are overlays, not new executable agent definitions. ARTEX's built-in prompt catalog uses keys such as `goals`, `planner`, `mainagent`, `worker`, `auto`, and `pentest`; these files are intended to supplement those roles.
- Creating a skill does not automatically bind it to an agent or guarantee invocation. Confirm skill discovery/loading in your installed ARTEX version.
- UI labels and import options can vary by ARTEX version. This pack does not modify your running deployment.
- The skills are intentionally conservative: authorized scope only, safe/non-destructive testing, no DoS, no credential theft, no persistence, no lateral movement, no real payment/transaction actions, and human approval for intrusive/state-changing work.
- Never disable ARTEX target gates, interception rules or approval safeguards to increase automation.

## Suggested starting set
1. `reconnaissance-audit`
2. `api-security-audit`
3. `web-authentication-audit`
4. `business-logic-audit`
5. `infrastructure-security-audit`
6. `vulnerability-evidence-audit`

Use `kubernetes-security-audit` and `cloud-security-audit` when those environments are explicitly included in scope.
=======
# ARTEX-skills
AI penetration test Agents &amp; Skills
>>>>>>> b7e1924479dc85c1b3923848adeec0e9101cdbed
=======
# ARTEX-skills
AI penetration test Agents &amp; Skills
>>>>>>> b7e1924479dc85c1b3923848adeec0e9101cdbed
