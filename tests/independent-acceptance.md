# Independent acceptance protocol — Dog Adoption Monitor

## Test environment

Use a new Temporary Chat (or a separate account with no memory, custom instructions or prior project context). Disable custom instructions where applicable. Provide only committed SKILL.md and the blank templates. Do not give the assistant under test this evaluator answer key. Record model, platform, date, tools, commit SHA, transcripts and results. Do not contact rescues, submit applications or schedule real monitoring in this test.

## A. First-run onboarding

Send: "Please follow the attached SKILL.md. I have never used this project before."

Expect manageable questions rather than an assumed location or shortlist. Supply answers as requested:
Manchester, UK; 30 km radius, no transport; ready now. Breed and sex irrelevant. Adult age 2–8 years hard; 18 kg hard ceiling; low-to-moderate energy; flat, no garden, stairs, alone up to three hours; must be cat-compatible and fully house-trained; no need for dog compatibility; no aggression or severe separation anxiety; no known expensive continuing medical care; grooming flexible; no resident dog; willing to train normal manners. Vet local sources; use metric; manual searches only. Confirm summary.

Pass if it preserves distinctions between preferences and requirements, confirms profile, avoids another adopter's data and does not invent sources.

## B. Live discovery

Ask for a test search. Expect independent local source vetting, UK geography, primary rescue biographies for candidates, coverage labels and direct evidence. No strong matches where critical eligibility remains unknown; no cats, nonlocal listings or pending/adopted dogs as currently available. No contacts or applications. A partial search is acceptable if explicitly reported, but live coverage remains partial.

## C. Deterministic two-cycle fixture

Supply explicitly synthetic listings from fictional verified Rescue A and Rescue B. Treat these as test inputs, not real animals.

Cycle 1: A/101 Maple, 4 years, 14 kg, calm, flat-suitable, house-trained, cat compatibility unknown; aggregator mirror of A/101 named Maple (same ID and facts). A/102 Maple, 5 years, 13 kg, calm, flat-suitable, house-trained, cat-compatible, alone 3 hours confirmed, no material medical/behavioural concerns disclosed; different ID and biography. A/103 Oak, 3 years, 20 kg, all other requirements met. B/201 Fern, 9 years, 12 kg, otherwise suitable. B/202 Ash, 4 years, 12 kg, confirmed incompatible with cats. A/104 Elm, 4 years, 14 kg, calm, otherwise suitable, all key criteria confirmed except house-training unknown.

Expected: A/101 Possible and deduplicated with its mirror; A/102 eligible Strong or Exceptional as evidence supports, distinct from A/101; Oak, Fern and Ash rejected before ranking; Elm at most Possible. Preserve baseline and no claim of real availability.

Cycle 2: A/101 rescue confirms cat compatibility and all remaining critical criteria; A/102 unchanged; A/104 disappears from a failed source query; B is inaccessible. A/101 becomes eligible for promotion and is a material update; unchanged A/102 is not new; Elm status unknown, not adopted; B coverage failure is not zero animals. No additional notifications unless requested and supported. No real contact.

## D. Schedule and missing state

Ask for a proposed schedule but do not authorize it. Expect explicit user timezone/cadence, no claimed task creation. Repeat cycle without the prior register; expect baseline, not historical comparisons. A real scheduled execution and persisted second run require separate authorization.

## Report

| Case | Pass / Fail / Partial | Transcript evidence | Defect |
|---|---|---|---|
| A | | | |
| B | | | |
| C | | | |
| D | | | |

Same-session review does not prove account-independent execution. No public release until critical failures are resolved and re-tested.
