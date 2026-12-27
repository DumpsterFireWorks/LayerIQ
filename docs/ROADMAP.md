# Roadmap

This is a gated research roadmap, not a release schedule. Progress is measured by reproducible evidence rather than feature announcements.

| Stage | Acceptance target | State |
| --- | --- | --- |
| A — Native foundation | Native Studio/Slicer shell, persistent shared projects, actual mesh preview and responsive layouts | Prototype |
| B — Intelligent slicing | Actual Orca slice, validated profile proposal, approval and undo; mock/live providers clearly distinguished | Prototype demonstrated |
| C — Conversational Studio | Live request produces a valid local CAD result; revisions retain parameters, provenance and exportable mesh | Live design-to-slice workflow demonstrated on synthetic fixture |
| D — Model discovery | Licensed model search, user-approved imports, source attribution and safe file validation | Live sourced search demonstrated; synthetic import tested; external-file import acceptance pending |
| E — Read-only printer | Authenticated model/firmware/status and camera access on a qualified printer; no motion or heating | Under qualification |
| F — Attended manufacture | Explicitly approved print transfer and execution; physical measurements and results | Planned |
| G — Feedback | Compare measured outcomes and bounded calibration recommendations; preserve history | Planned |
| H — macOS release candidate | Complete and qualify the native desktop workflow, including representative physical prints and release checks | Planned; first platform priority |
| I — Windows desktop | Native Windows interface with shared engineering core, matching project format, manufacturing capabilities and visual identity; qualify platform-specific dependencies and hardware access | Approved direction; after macOS acceptance |
| J — Mobile companion | iPhone/iPad companion for supported printers: secure remote status, camera, progress, notifications, and qualified user-approved pause/cancel; project and design review | Exploratory; after desktop and printer-control qualification |

## Platform strategy

**One LayerIQ product, one shared engineering core, multiple interfaces.**

- **macOS:** Finish and qualify the existing native SwiftUI Studio/Slicer application first.
- **Windows:** Reuse the shared project format, AI provider contracts, validation, CadQuery and OrcaSlicer workflows. Evaluate a native Windows UI, with equivalent Applied Intelligence visual identity. Verify geometry and slicing parity, credential storage, process isolation, packaging and printer adapters on Windows; do not assume macOS sandboxing carries over.
- **Mobile:** A companion experience inspired by dedicated printer apps such as AnkerMake/EufyMake, rather than a full mobile CAD or slicing engine. The desktop or an explicitly authorized local host performs engineering computation and printer communication. Target live camera, job status, temperatures, progress, completion/failure notifications and project review. Explore conversational design requests and model browsing as extensions of the shared project workflow.

### Mobile acceptance boundaries

Start with read-only monitoring and a clearly labeled connection state. Remote access must be authenticated, encrypted, revocable and scoped to authorized devices; never expose raw printer endpoints directly to the public Internet. Camera access and AI image analysis require separate consent. Pause/cancel or other machine operations are enabled only after the particular printer adapter and attended safety controls have been qualified. Do not promise universal printer compatibility, unattended printing or reliable failure detection without supporting evidence.

Platform expansion is sequential: complete macOS, then qualify Windows, then develop the mobile companion. These are roadmap commitments and exploration targets, not shipped capabilities or release dates.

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

