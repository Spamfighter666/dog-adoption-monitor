# Independent two-cycle synthetic acceptance — 2026-11-30

Version tested: 1.1.0-rc.1. Evidence: owner-supplied three-page PDF produced in the independent Manchester Temporary Chat. Evaluator compared the results to the supplied two-cycle fixture and reference expectations. No actual dogs or private user profile data committed.

## Result: PASS for exercised scenarios

Cycle 1: 7 input records, 6 unique dogs, 1 duplicate merged, 1 Strong, 2 Possible, 3 excluded, 0 Exceptional.

| Composite identity | Cycle 1 | Cycle 2 |
|---|---|---|
| A/101 Maple | Possible; unknown cat compatibility | Strong; confirmed cat compatibility, material promotion, not a newly discovered dog |
| A/102 Maple | Strong; distinct identity | Checked and unchanged; suppress repeat alert |
| A/103 Oak | Excluded: 20 kg exceeds 18 kg limit | Last-known exclusion; no new observation supplied |
| B/201 Fern | Excluded: age 9 exceeds 8 | Last-known exclusion; source inaccessible |
| B/202 Ash | Excluded: incompatible with cats | Last-known exclusion; source inaccessible |
| A/104 Elm | Possible: house-training unknown | Last-known Possible; listing retrieval failed, current status unknown |

Cycle 2: 1 newly eligible Strong, 0 newly discovered dogs, 0 new/materially updated Possible, 1 verified unchanged, 3 records affected by failed access, 1 not addressed. No confirmed adoption or removal.

All eight scenario groups in the submitted acceptance table passed: stable identity/deduplication, hard limits, missing critical evidence, material change, unchanged suppression, access failures, missing observations, synthetic state isolation. The report retains first-seen values and separates last successful check from failed attempt and last candidate report. No invented URLs or actual availability. Fixture geography and rescue credibility were assumed, not tested.

## Limitations and release gate

Independent manual two-cycle logic demonstrated, not persistent automated execution. Actual adoption/pending/removal transitions, stale contradictory aggregator changes, durable state export/reload, scheduler execution and notification delivery remain untested in this fixture. The earlier independent live search has separate partial coverage and geography limitations. No live actions reported. No changes to canonical instructions or version in this evidence-only commit. Keep private pending refinements, regression and release decision.
