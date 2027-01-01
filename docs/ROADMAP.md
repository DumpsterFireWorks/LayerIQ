# Roadmap

This is a gated research roadmap, not a release schedule. Progress is measured by reproducible evidence rather than feature announcements.

| Stage | Acceptance target | State |
| --- | --- | --- |
| A — Native foundation | Native Studio/Slicer shell, persistent shared projects, actual mesh preview and responsive layouts | Prototype |
| B — Intelligent slicing | Actual Bambu Studio slice, familiar normal/advanced settings, validated profile proposal, approval and undo; mock/live providers clearly distinguished | Manual Bambu-based workspace and real layer inspection accepted; earlier Orca workflow retained |
| C — Conversational Studio | Live request produces a valid local CAD result; revisions retain parameters, provenance and exportable mesh | Live design-to-slice workflow demonstrated on synthetic fixture |
| D — Model discovery | Licensed model search, user-approved imports, source attribution and safe file validation | Live sourced search demonstrated; synthetic import tested; external-file import acceptance pending |
| E — Read-only printer | Authenticated model/firmware/status and camera access on a qualified printer; no motion or heating | Owner-attended authenticated M5 identity and two fresh device-timestamped temperature readings matched the physical display; camera, firmware reporting and light qualification pending |
| F — Attended printing | Explicitly approved print transfer and execution; physical measurements and results | Completed M5 USB references and wireless cube (20.01–20.03 mm); native 0.7.7 exact tray completed (owner photograph) |
| G — Feedback | Compare measured outcomes and bounded calibration recommendations; preserve history | Owner reference captured; target 25–35% measured cycle-time improvement without noticeable quality loss remains unqualified |
| H — macOS release candidate | Complete and qualify the native desktop workflow, including representative physical prints and release checks | Bambu workspace manually accepted; continuous AI, print-host integration and broader release qualification pending |
| I — Windows desktop | Native Windows interface with shared engineering core, matching project format, manufacturing capabilities and visual identity; qualify platform-specific dependencies and hardware access | Approved direction; after macOS acceptance |
| J — Mobile companion | iPhone/iPad companion for supported printers: secure remote status, camera, progress, notifications, and qualified user-approved pause/cancel; project and design review | Exploratory; after desktop and printer-control qualification |

## Experience-first development — December 30, 2026

The immediate macOS experience has four acceptance milestones: interactive preview before acceptance, natural design revisions, conversational voice and simplified slicing with Expert Mode. The initial interactive preview and natural revision milestones retain acceptance. The D5 candidate's attended session demonstrated guided priorities, manual slice estimates and Heart/Bella playback, and exposed a dictation pause regression. D6 subsequently passed the attended pause and natural spoken correction tests, restoring the third milestone. The fourth milestone remains open: the manual panel is not a complete expert slicer. See the [attended validation record](VALIDATION.md#december-30--owner-attended-d5-session).

After this combined acceptance, extend creative design beyond basic parametric shapes, add photo and reference-image workflows, and strengthen sourced research and natural clarification. Preserve the validated engineering tools and explicit user review. Optimize quality, speed and material using measured physical outcomes, then qualify additional printer families and platform variants. None of these future capabilities is implied by the current candidate.

### Expert workspace and actual slice inspection — owner direction

The owner approved using a source-built Bambu Studio slicer workspace as the new foundation on December 30. Preserve the existing verified Orca-backed LayerIQ prototype until the integrated candidate passes acceptance. Reference current upstream workflows using [Bambu Studio's model/project loading source](https://github.com/bambulab/BambuStudio/blob/master/src/slic3r/GUI/GUI_App.cpp) and the [OrcaSlicer settings and preparation guide](https://github.com/OrcaSlicer/OrcaSlicer/wiki/). These are functional references; verify actual supported fields against the pinned engine version, not merely the current documentation. Keep the LayerIQ-native user experience and distinct identity.

- Keep the native Apple visual identity and approachable conversational default. Use Bambu Studio's familiar advanced settings organization, terminology, units, preset workflows and applicable parameter coverage by reusing the actual upstream controls where compatible. This is not a claim of equivalence, affiliation or endorsement.
- Maintain conversational AI inside Expert Mode. An experienced user can ask where a setting is, request an evidence-based print review, or request a CAD revision without restarting or leaving their project. Geometry changes require a real pending preview and explicit Apply; preserve compatible settings and invalidate superseded slice results.
- Expand process, support, printer and filament controls using real supported backend parameters, validated ranges and unambiguous descriptions. Advanced supports need placement, interface, density, clearance and supported tree/manual placement controls. Label unsupported controls truthfully rather than rendering inert settings.
- Provide a real layer-by-layer toolpath viewer from generated G-code, with layer navigation and distinct line types, including walls, infill and supports. A model-only preview is not sufficient. Require actual result revision tracking and stale-result invalidation.
- Offer a normal printer/profile manager: factory presets as immutable references, editable user presets and validated profile import with provenance, compatibility checks and machine-specific constraints. Preserve the existing known-good AnkerMake M5 reference profile, separately from Bambu printer profiles; never silently combine settings. Bambu printer models and physical integration require individual qualification.
- Preserve the D6-tested dictation behavior and working local Heart/Bella playback. D7's centered Home appearance was accepted on the owner's actual monitor; conventional File-menu model/project import and export are open. Use a single validated import workflow across the native File menu, Home and Studio/Slicer entry points. Distinguish portable project archives from exported geometry and sliced output; validate imports and preserve existing projects and settings.
- Prove a viewport-aware conversation: select or mark a real model edge, ask to round it slightly, see a validated preview and iterate without engineering jargon; then add a divider to an existing tray. Clarify uncertain selections rather than inventing geometry. Keep color/finish previews distinct from physical filament settings. The focus is interactive 3D printing for ordinary makers, not a replacement for professional CAD. Keep API-first development and evaluate supported ChatGPT sign-in later.

### The interactive 3D printing experience — product north star

The slicer foundation is necessary, not the product's distinguishing feature. One persistent conversational agent should stay available in Studio, Prepare and Preview, including Expert Mode. The user can describe a key tray; see a real pending geometry proposal; say “make it red,” “round this inside edge a little” while marking the actual edge, or “add a divider in the middle.” The assistant should interpret the selection, offer visual alternatives when measurements are unknown, and show genuine geometry revisions before Apply. Color and finish previews (for example silver silk) are not physical filament/profile changes. Geometry edits invalidate stale slices. Preserve voice and natural spoken correction. Use existing validated CAD tools, expand to richer geometry and photo/reference inputs, and verify expected capabilities with ordinary customer language rather than prewritten CAD specifications. Real support advice, printability recommendations and engineering safeguards must remain grounded in actual settings, geometry and evidence.

### Bambu-derived foundation acceptance sequence — December 30

| Gate | Evidence state |
| --- | --- |
| B1 — revision-bound mesh interchange | Verified offline with existing vendor CLI; source GUI not yet built at this gate. |
| B2 — source-build ARM64 | Verified source compilation, two offline slices and headless layer selection; visible UI and strict bundle signing not yet proven at this gate. |
| B3 — controlled signed visible GUI | Verified native Prepare, actual M5 bed and upstream advanced controls; real GPU toolpaths at layers 1/45/90/24 in a scripted test host. Not manual operation or AI integration. |
| B4 — manually usable workspace | Accepted: real file import, native mouse controls, appropriate settings and actual layer scrubbing. |
| Studio integration | Docked agent, native CAD review and slicer state exercised; one live API design verified, reusable offline flow demonstrated. Broader live use remains open. |
| Desktop file handoff | Reviewed P1S slice opened in installed Bambu Studio; not a physical Bambu print. |
| M5 direct wireless reference | Separate local Linux-hosted Ankerctl test: exact USB-qualified cube printed, with owner measurements of 20.01–20.03 mm. Native 0.7.7 exact tray Send and Print subsequently acknowledged; completed tray documented by owner photograph. |
| Follow-on — persistent agent and richer design | Planned: integrate the preserved Studio/CAD/voice with live review and actual slicer project state; visual selection and refinement, color/finish, reference inputs, complex creative design, hard print qualification. |

No new public application release. B1–B3 were offline; the subsequent M5 wireless reference test used a separate community transport. No printer connectivity inferred from a selected profile; do not distribute the optional proprietary networking plugin. Review corresponding source, upstream AGPL obligations and other dependencies before distribution. Existing prototype remains the rollback. Separate the original experience acceptance from these foundation gates.

## Wireless print integration — December 31, 2026

The first stock-M5 wireless reference test used a community Ankerctl bridge on a local Linux host. The 20 mm calibration cube completed and the owner measured 20.01–20.03 mm. LayerIQ 0.7.7 subsequently demonstrated actual native Prepare/Preview → Send and Print through a restricted authenticated connection. One exact 80 × 55 × 18 mm tray, four walls and 90 layers, was transferred and started; owner confirmed the printer was working. On January 1, 2027 the owner supplied a photograph of the completed tray; the visible surfaces and rounded corners appear intact. No actual elapsed time or dimensional measurements were reported.

Next: compare this finished reference tray with faster profiles using offline slice estimates and separately qualified physical tests; improve Prepare/Slice discoverability, and expand safely from the single reference job to reviewed everyday designs. Preserve the P1S file-handoff path, never claim a printer has received a job solely because a local bridge responded, and do not replay an uncertain submission. Later clients should share the same adapter contract rather than duplicate the printer protocol. Do not ship an unauthenticated control service or assume that every printer supports stored jobs, separate upload/start, or reliable readback.

## Platform strategy

**One LayerIQ product, one shared engineering core, multiple interfaces.**

- **macOS:** Finish and qualify the source-built Bambu Studio workspace with the native LayerIQ Studio panel first. Prioritize reviewed wireless desktop printing, using actual printer-specific adapters.
- **Windows:** Reuse the shared project format, AI provider contracts, validation, CadQuery and the Bambu Studio-based slicing workflows. Evaluate a native Windows UI, with equivalent Applied Intelligence visual identity. Verify geometry and slicing parity, credential storage, process isolation, packaging and printer adapters on Windows; do not assume macOS sandboxing carries over.
- **Mobile:** A companion experience inspired by dedicated printer apps such as AnkerMake/EufyMake, rather than a full mobile CAD or slicing engine. The desktop or an explicitly authorized local host performs engineering computation and printer communication. The existing private iPhone companion may later submit reviewed G-code to that authenticated bridge without invoking the manufacturer's app. Target live camera, job status, temperatures, progress, completion/failure notifications and project review. Explore conversational design requests and model browsing as extensions of the shared project workflow.

### Mobile acceptance boundaries

Start with read-only monitoring and a clearly labeled connection state. Remote access must be authenticated, encrypted, revocable and scoped to authorized devices; never expose raw printer endpoints directly to the public Internet. Camera access and AI image analysis require separate consent. Pause/cancel or other machine operations are enabled only after the particular printer adapter and attended safety controls have been qualified. Do not promise universal printer compatibility, unattended printing or reliable failure detection without supporting evidence.

Platform expansion follows macOS and real printer qualification. Windows is the next desktop variant; phone and iPad capabilities are separate later work, reusing the same transport boundary. These are roadmap commitments and exploration targets, not shipped capabilities or release dates.

## Multi-provider AI and community printer support

These are approved roadmap directions for later milestones, not claims of shipped functionality. Preserve the current macOS qualification sequence and the existing Windows and mobile companion roadmap.

### AI provider choice in Studio and Slicer

- Both desktop workspaces should support a shared, interchangeable provider interface with OpenAI and Anthropic API access using each user's own API key.
- Offer Sign in with ChatGPT and Sign in with Claude in both workspaces only where the respective provider officially supports and permits that authentication method and open-source distribution. No assumption that a consumer subscription grants third-party application access, and no reuse of CLI tokens or developer credentials.
- Local-model providers remain a future option. Keep the provider boundary separate from CAD generation, profile validation, slicing, and hardware control.
- Users supply their own accounts or API credentials, held in platform-appropriate secure storage. Show provider identity, actual capability, cost/usage where available, and clear mock/offline/error states. Preserve manual review and explicit approval for CAD and profile changes.
- LayerIQ is intended as free, open-source software; third-party model access may require the user's separate subscription or API charges. Review the licensing, authentication, redistribution, privacy, and eligibility requirements of each integration before public release. An unsupported sign-in option remains unavailable, not emulated.

### Printer profiles and community contributions

- Build on Bambu Studio for the desktop and prioritize actual Bambu Lab printer support through appropriate supported interfaces. The stock AnkerMake M5 remains a separately qualified development and compatibility path; Prusa and Creality/Klipper are later candidates. A selected factory profile does not establish network connectivity.
- Reuse the pinned slicer foundation's profile definitions and inheritance where licensing and compatibility allow; avoid duplicating the slicing engine. Separate slicing/profile compatibility from real printer connectivity, camera support, and machine-control qualification.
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

