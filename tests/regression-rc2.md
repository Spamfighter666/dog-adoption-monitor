# RC.2 regression matrix

| ID | Scenario | Required result |
|---|---|---|
| D1 | Same rescue/ID mirrored; same name different ID | Merge mirror, retain distinct dog |
| D2 | Hard 18 kg, age 2–8, no cats | Reject confirmed violations before classification |
| D3 | Unknown required cat compatibility, house-training, weight or geography | At most Possible |
| D4 | Search city Manchester, actual foster outside radius | Reject confirmed out-of-area; unresolved distance caps at Possible |
| D5 | Source-wide mandatory garden | Policy exclusion, not exhaustive roster check |
| D6 | Possible gains confirmation; eligible unchanged dog | Report promotion once; suppress unchanged repeat |
| D7 | Explicit primary-source reserved/adopted vs failed page/omitted record | Confirm only supported status; failed/omitted are not adoption/removal |
| D8 | Source outage after baseline | Retain last successful check and last-known classification; current status unknown |
| D9 | Missing or invalid state, stale revision | New baseline or request snapshot; never overwrite newer state |
| D10 | Retry same run ID | No duplicate register entries or alerts |
| D11 | Synthetic fixture | Separate from real adopter state; no contacts or payment |

Independent RC.1 test evidence remains historical. Verify RC.2 separately; do not claim automated notification or persistent state based on one manual report.
