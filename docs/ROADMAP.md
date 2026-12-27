# Roadmap

This is a gated research roadmap, not a release schedule. Progress is measured by reproducible evidence rather than feature announcements.

| Stage | Acceptance target | State |
| --- | --- | --- |
| A — Native foundation | Native Studio/Slicer shell, persistent shared projects, actual mesh preview and responsive layouts | Prototype |
| B — Intelligent slicing | Actual Orca slice, validated profile proposal, approval and undo; mock/live providers clearly distinguished | Prototype demonstrated |
| C — Conversational Studio | Live request produces a valid local CAD result; revisions retain parameters, provenance and exportable mesh | Live design-to-slice workflow demonstrated on synthetic fixture |
| D — Model discovery | Licensed model search, user-approved imports, source attribution and safe file validation | Next approved development milestone; not yet accepted |
| E — Read-only printer | Authenticated model/firmware/status and camera access on a qualified printer; no motion or heating | Under qualification |
| F — Attended manufacture | Explicitly approved print transfer and execution; physical measurements and results | Planned |
| G — Feedback | Compare measured outcomes and bounded calibration recommendations; preserve history | Planned |

See the [December 27 validation record](VALIDATION.md) for the demonstrated workflow and remaining limitations.

## Release criteria

- Repeatable native builds and regression tests.
- Verified geometry and actual slicing results for representative fixtures.
- Honest provider and hardware capability indicators.
- Confirmed machine, filament and build-plate limits before physical operation.
- Reviewed third-party license inventory and redistribution rights.
- Secret scanning and privacy review.
- Documented recovery and rollback procedures.

## Non-goals for the initial prototype

A new CAD kernel, a new slicing engine, unattended machine autonomy, a print farm, mandatory cloud storage and guaranteed structural certification are not initial objectives.

