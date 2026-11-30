# Setup and limitations

1. Open a new conversation in a research-capable AI assistant with live web access.
2. Upload `SKILL.md` and the relevant blank templates. Ask the assistant to follow the workflow and begin first-run onboarding.
3. Confirm the private profile; store it separately from the public repository. Do not commit completed templates, photographs, credentials or personal history.
4. Run the fictional acceptance scenarios in `tests/acceptance.md`; confirm actual tool access and correct any failures before relying on scheduled runs.
5. If your platform supports scheduled tasks, create your own task using `prompts/scheduled-task.md` after onboarding and choose your own schedule and timezone. A scheduled prompt cannot by itself guarantee state persistence or notification delivery. Verify successful scheduling and the first run. Otherwise, run manually.

Use a current model with web research and sufficient reasoning for evidence checks. Optional capabilities (images, file writing, integrations, scheduling) vary by platform and account. Never claim an action succeeded without tool confirmation. These Markdown files are portable instructions, not executable software or an installable plugin. No shared task link is supplied.

## Portable state and scheduler setup

Follow [private-state.md](private-state.md). Begin with a blank snapshot from `../templates/private-state.json`; choose an authorized private location and explicitly grant access only if needed. Verify a manual save and reload before scheduling. Confirm cadence and timezone; test one scheduled run, read its saved revision back, then test a second run using that revision. Check actual delivery on the receiving device; a scheduler status alone is not proof of notification delivery. If storage is unavailable or the task cannot read it, use manual export/import, not implied automation. Do not publish completed state or assume all platforms support tasks.

Keep completed state outside the public repository. The committed `tests/scheduler-fixture/` folder is exclusively synthetic; never use it for live adopter state. `.gitignore` helps avoid accidental commits but is not a security boundary. Preserve logical run IDs for retry; if the platform cannot expose a stable ID, native retry deduplication is not guaranteed. See the [release-readiness report](../tests/release-readiness-2026-11-30.md) for verified scope.
