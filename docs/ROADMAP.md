# Roadmap

This is a gated research roadmap, not a release schedule. Progress is measured by reproducible evidence rather than feature announcements.

| Stage | Acceptance target | State |
| --- | --- | --- |
| A — Native foundation | Native Studio/Slicer shell, persistent shared projects, actual mesh preview and responsive layouts | Prototype |
| B — Intelligent slicing | Actual Orca slice, validated profile proposal, approval and undo; mock/live providers clearly distinguished | Prototype demonstrated |
| C — Conversational Studio | Live request produces a valid local CAD result; revisions retain parameters, provenance and exportable mesh | Live design-to-slice workflow demonstrated on synthetic fixture |
| D — Model discovery | Licensed model search, user-approved imports, source attribution and safe file validation | Live sourced search demonstrated; synthetic import tested; external-file import acceptance pending |
| E — Read-only printer | Authenticated model/firmware/status and camera access on a qualified printer; no motion or heating | Owner-attended authenticated M5 identity and two fresh device-timestamped temperature readings matched the physical display; camera, firmware reporting and light qualification pending |
| F — Attended manufacture | Explicitly approved print transfer and execution; physical measurements and results | One completed AnkerMake M5 twin-boss USB print documented; broader qualification pending |
| G — Feedback | Compare measured outcomes and bounded calibration recommendations; preserve history | Owner reference captured; target 25–35% measured cycle-time improvement without noticeable quality loss remains unqualified |
| H — macOS release candidate | Complete and qualify the native desktop workflow, including representative physical prints and release checks | In progress; D5 experience candidate independently reviewed, attended acceptance pending |
| I — Windows desktop | Native Windows interface with shared engineering core, matching project format, manufacturing capabilities and visual identity; qualify platform-specific dependencies and hardware access | Approved direction; after macOS acceptance |
| J — Mobile companion | iPhone/iPad companion for supported printers: secure remote status, camera, progress, notifications, and qualified user-approved pause/cancel; project and design review | Exploratory; after desktop and printer-control qualification |

## Experience-first development — December 30, 2026

The immediate macOS experience has four acceptance milestones: interactive preview before acceptance, natural design revisions, conversational voice and simplified slicing with Expert Mode. Three milestones have owner acceptance; the fourth is pending an attended test of the signed D5 candidate. See the [independent review summary](VALIDATION.md#december-30--experience-first-d5-candidate).

After this combined acceptance, extend creative design beyond basic parametric shapes, add photo and reference-image workflows, strengthen sourced research and natural clarification, and develop genuine layer-by-layer toolpath inspection. Preserve the validated engineering tools and explicit user review. Optimize quality, speed and material using measured physical outcomes, then qualify additional printer families and platform variants. None of these future capabilities is implied by the current candidate.

## Platform strategy

**One LayerIQ product, one shared engineering core, multiple interfaces.**

- **macOS:** Finish and qualify the existing native SwiftUI Studio/Slicer application first.
- **Windows:** Reuse the shared project format, AI provider contracts, validation, CadQuery and OrcaSlicer workflows. Evaluate a native Windows UI, with equivalent Applied Intelligence visual identity. Verify geometry and slicing parity, credential storage, process isolation, packaging and printer adapters on Windows; do not assume macOS sandboxing carries over.
- **Mobile:** A companion experience inspired by dedicated printer apps such as AnkerMake/EufyMake, rather than a full mobile CAD or slicing engine. The desktop or an explicitly authorized local host performs engineering computation and printer communication. Target live camera, job status, temperatures, progress, completion/failure notifications and project review. Explore conversational design requests and model browsing as extensions of the shared project workflow.

### Mobile acceptance boundaries

Start with read-only monitoring and a clearly labeled connection state. Remote access must be authenticated, encrypted, revocable and scoped to authorized devices; never expose raw printer endpoints directly to the public Internet. Camera access and AI image analysis require separate consent. Pause/cancel or other machine operations are enabled only after the particular printer adapter and attended safety controls have been qualified. Do not promise universal printer compatibility, unattended printing or reliable failure detection without supporting evidence.

Platform expansion is sequential: complete macOS, then qualify Windows, then develop the mobile companion. These are roadmap commitments and exploration targets, not shipped capabilities or release dates.

## Multi-provider AI and community printer support

These are approved roadmap directions for later milestones, not claims of shipped functionality. Preserve the current macOS qualification sequence and the existing Windows and mobile companion roadmap.

### AI provider choice in Studio and Slicer

- Both desktop workspaces should support a shared, interchangeable provider interface with OpenAI and Anthropic API access using each user's own API key.
- Offer Sign in with ChatGPT and Sign in with Claude in both workspaces only where the respective provider officially supports and permits that authentication method and open-source distribution. No assumption that a consumer subscription grants third-party application access, and no reuse of CLI tokens or developer credentials.
- Local-model providers remain a future option. Keep the provider boundary separate from CAD generation, profile validation, slicing, and hardware control.
- Users supply their own accounts or API credentials, held in platform-appropriate secure storage. Show provider identity, actual capability, cost/usage where available, and clear mock/offline/error states. Preserve manual review and explicit approval for CAD and profile changes.
- LayerIQ is intended as free, open-source software; third-party model access may require the user's separate subscription or API charges. Review the licensing, authentication, redistribution, privacy, and eligibility requirements of each integration before public release. An unsupported sign-in option remains unavailable, not emulated.

### Printer profiles and community contributions

- Qualify AnkerMake M5 first. After the initial macOS workflow, prioritize evaluating Bambu Lab, Prusa, and Creality/Klipper-compatible machines. These are candidate families, not confirmed hardware compatibility.
- Reuse existing OrcaSlicer profile definitions and inheritance where licensing and compatibility allow; avoid duplicating the slicing engine. Separate slicing/profile compatibility from real printer connectivity, camera support, and machine-control qualification.
- Develop a GitHub-based, community-maintained profile library for printer models, nozzle variants, filaments, and process settings. Document upstream origin, license, compatible firmware/nozzle/material, version history, and reproducible print-quality and timing evidence.
- Define contributor documentation and a review/test workflow for submitted profiles. Validate schema, machine limits, inheritance and representative slicing, track provenance, and distinguish experimental community submissions from qualified profiles. Never silently replace a user's working settings.
- Keep connectivity adapters modular so new printer families can be added without rewriting the Studio, Slicer or companion UI. Each adapter's actual supported capabilities and safety restrictions are individually qualified.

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

