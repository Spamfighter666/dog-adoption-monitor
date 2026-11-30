# Setup and limitations

1. Open a new conversation in a research-capable AI assistant with live web access.
2. Upload `SKILL.md` and the relevant blank templates. Ask the assistant to follow the workflow and begin first-run onboarding.
3. Confirm the private profile; store it separately from the public repository. Do not commit completed templates, photographs, credentials or personal history.
4. Run the fictional acceptance scenarios in `tests/acceptance.md`; confirm actual tool access and correct any failures before relying on scheduled runs.
5. If your platform supports scheduled tasks, create your own task using `prompts/scheduled-task.md` after onboarding and choose your own schedule and timezone. A scheduled prompt cannot by itself guarantee state persistence or notification delivery. Verify successful scheduling and the first run. Otherwise, run manually.

Use a current model with web research and sufficient reasoning for evidence checks. Optional capabilities (images, file writing, integrations, scheduling) vary by platform and account. Never claim an action succeeded without tool confirmation. These Markdown files are portable instructions, not executable software or an installable plugin. No shared task link is supplied in this release candidate.
