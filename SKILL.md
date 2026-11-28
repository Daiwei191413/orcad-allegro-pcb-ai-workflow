---
name: orcad-allegro-pcb-ai-workflow
description: Orchestrate OrCAD Capture and Allegro PCB Editor work from project baseline through schematic connectivity, library synchronization, layout, routing, native checks, manufacturing candidate packaging, and human release. Use for new boards, revisions, read-only PCB reviews, PCB-only execution, evidence-led Cadence workflows, or when conclusions must stay bound to exact DSN/BRD/constraint/library versions.
---

# OrCAD / Allegro PCB AI Workflow

Use this Skill to control evidence and handoffs across a Cadence PCB task. Do not claim that AI review, a clean script exit, or a generated package equals engineering approval or manufacturing release.

## Start every task

1. Confirm the allowed scope: read-only review, schematic work, PCB-only work, revision, or manufacturing candidate.
2. Work on a D-drive copy unless the user explicitly names another safe location. Preserve source files.
3. Identify the actual Capture/Allegro version, licenses, project entry files, libraries, constraints, variants, mechanical inputs, and prior reports.
4. Separate observed facts, tool output, engineering inference, and human decisions.
5. Create or update a project state file based on `assets/project-state.example.json`.

## Run the gates

Read `references/gates.md` and execute only gates within scope. A gate may be `pass`, `hold`, `pending`, or `not_applicable`.

- Record concrete evidence for every `pass`.
- Record reasons for every `hold` or `not_applicable`.
- Bind a passed gate to the current `input_digest`.
- When DSN, BRD, constraints, library content, variant data, or release settings change, mark affected downstream conclusions stale until rechecked.
- Treat unresolved connectivity, mechanical conflicts, missing libraries, unreviewed DRC, and unverified manufacturing outputs as blockers appropriate to their gate.

Validate the state file with:

```powershell
python scripts/gate_audit.py <project-state.json>
```

Use the script to detect state contradictions. Do not use it to assert electrical correctness.

## Deliver

Use the [engineering handoff record](assets/engineering-handoff.md) to report what changed, the exact version, checks that actually ran, and the next verification step. Tie findings that affect connectivity, footprint adoption, constraints, or fabrication to their source and location. If an input is missing or sources disagree, mark the affected conclusion as pending, name the evidence still needed, and identify who can resolve it.

Report Capture verification, Allegro board verification, CAM readback, physical validation, and human release separately. A native save-and-reopen check supports readability; attach current connectivity evidence and native rule reports for the electrical claims. A library review supports only the reviewed symbol and padstack revision. Record board adoption against the exact BRD that loaded it.

Never order boards, approve payment, sign off production, or overwrite the only engineering source.

