# Dog Adoption Monitor

An evidence-based, customizable workflow for locating suitable adoptable dogs, vetting local rescues, verifying listings, classifying compatibility and tracking changes.

**Version:** 1.1.0 (stable prompt package, 2026-11-30)  
**Status:** Core workflow demonstrated in independent RC.1 testing; RC.2 synthetic scheduled persistence and replay demonstrated on one supported platform. See the [release-readiness report](tests/release-readiness-2026-11-30.md) for scope and limitations.

## Quick start

Read [SKILL.md](SKILL.md), use the blank files in `templates/`, and follow [setup](docs/setup.md). Begin a new AI conversation with the skill instructions and ask it to onboard you. Once configured, use the scheduled-task prompt if your assistant supports scheduling. Keep your personal profile and monitoring history outside the public repository.

## Contents

- `SKILL.md`: canonical workflow instructions
- `prompts/scheduled-task.md`: generic recurring-run instructions
- `templates/`: blank private-state templates
- `examples/`: fictional sample configuration
- `tests/acceptance.md`: acceptance scenarios, not executed test results
- `docs/setup.md`: platform-neutral setup and limitations
- `CHANGELOG.md` and `VERSION`: version tracking

## Private state and testing

See [private-state guide](docs/private-state.md), [blank JSON state](templates/private-state.json), [RC.2 regression matrix](tests/regression-rc2.md), and [independent test protocol](tests/independent-acceptance.md). Historical reports remain unchanged. The scheduler fixtures are fictional test data only. The release-readiness report distinguishes independent trials, scheduled evidence and same-session reference checks. No automatic state or scheduler guarantee is implied.

## License and contributions

Distributed under the [MIT License](LICENSE). Retain the copyright and permission notice as required by the license. Contributions should use synthetic examples and must not include personal data, credentials or copied proprietary material.
