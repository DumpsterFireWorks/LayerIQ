<p align="center">
  <img src="assets/layeriq-community-banner.png" alt="LayerIQ — AI-Powered 3D Printing. Tell it what you want to print." width="100%">
</p>

<p align="center">Create models. Simplify settings. Print smarter.<br>
For your first print or your thousandth.</p>

<p align="center">A free, open-source initiative · Powered by Applied Intelligence</p>

<p align="center">
  <a href="LICENSE"><img alt="Public materials: Apache 2.0" src="https://img.shields.io/badge/PUBLIC%20MATERIALS-Apache%202.0-B5D3E2?style=flat-square"></a>
  <a href="docs/ROADMAP.md"><img alt="Status: Research prototype" src="https://img.shields.io/badge/STATUS-Research%20prototype-42576A?style=flat-square"></a>
  <a href="docs/ARCHITECTURE.md"><img alt="Platform: Native macOS" src="https://img.shields.io/badge/PLATFORM-Native%20macOS-263746?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://appliedintelco.com/">Applied Intelligence</a> ·
  <a href="https://appliedintelco.com/research">Research</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="docs/VALIDATION.md">Validation</a>
</p>

## 3D printing should be for everyone

Ever opened a slicer and wondered what all those settings actually mean? LayerIQ is being built for people who want to make things without having to become CAD designers or slicing experts first.

Describe what you want to print, bring an existing model, or get help finding one. AI helps you create a design, understand your printing options, and choose settings based on what matters to you: appearance, strength, time, material, or a combination of them. Review the recommendation before anything changes.

- **New to 3D printing?** Use ordinary language instead of learning hundreds of settings before your first print.
- **Already an experienced maker?** Keep the precision and control you expect from a real slicer. The new Bambu Studio-based workspace reuses familiar upstream controls and actual layer inspection; AI remains available in the same workspace.
- **Working with what you have?** The goal is to respect your printer, available filament and budget, with practical warnings when material or settings may be unsuitable.
- **Want to help build it?** Tell us what's confusing, what wastes your time, and what your current slicer doesn't do well. Beginners, hobbyists, makers, educators and experienced users all have a place here.

> Other slicers start with a model. LayerIQ can start with a conversation.

**In active development.** LayerIQ is intended to be free and open source. This repository currently contains public project documentation and real development evidence, not a downloadable application or complete application source. External AI services may require your own account or API credits.

## Join the 3D printing community

Help shape what LayerIQ becomes. No engineering degree or programming experience required.

- [Share an idea or report a problem](https://github.com/DumpsterFireWorks/LayerIQ/issues)
- [Start or join a community discussion](https://github.com/DumpsterFireWorks/LayerIQ/discussions)
- [Explore the roadmap](docs/ROADMAP.md)
- [Read the contribution guidelines](CONTRIBUTING.md)

What would make your next print easier? We'd especially like to hear from people who are new to 3D printing, have struggled with slicer settings, or want to create something without learning conventional CAD.

## What we're building

**Studio:** Tell LayerIQ what you want to make, discover existing models, or work with your own files. The current prototype demonstrates conversational generation of supported parametric shapes; more complex creative designs and photo-assisted workflows are future goals.

**Slicer:** The original prototype used local OrcaSlicer. The current macOS candidate is based on the actual Bambu Studio source foundation, retaining familiar Prepare/Preview workflows, advanced settings and actual layer-by-layer toolpath inspection. AI assistance remains central in both beginner and expert workflows, with reviewable changes, estimates and warnings.

**Printing:** Prioritize sending reviewed jobs wirelessly from the desktop. An optional local printer bridge can also support a future iPhone companion. Physical compatibility is qualified printer by printer.

The goal is an approachable 3D printing experience with serious engineering underneath it. AI assists; the user remains in control.

## Latest progress · December 31, 2026

- **Bambu Studio foundation:** A source-built macOS workspace is now manually usable. Model import, native viewport controls, advanced process settings, actual slicing and real layer scrubbing were independently demonstrated. A docked Studio panel preserves LayerIQ's conversational design workflow alongside the slicer, with a consistent dark interface. The earlier Orca-based prototype remains a rollback reference.
- **Real AI and geometry:** An attended live API request generated a new, dimensionally verified CAD tray; reusable Studio conversation, preview/review, and real slicing have also been exercised offline. Broader live creative design and revision support remain in development; mock and live provider states are explicitly distinguished.
- **Desktop handoff:** The candidate opened a reviewed, hash-verified P1S slice in installed Bambu Studio. This demonstrated file interchange, not delivery to a Bambu printer.
- **Wireless M5 reference:** A separate, attended local Linux-hosted Ankerctl test transferred and printed a previously USB-qualified 20 mm calibration cube on a stock AnkerMake M5. The owner confirmed completion and measured 20.01–20.03 mm.
- **First completed native LayerIQ wireless print:** Version 0.7.7 generated and sliced an 80 × 55 × 18 mm tray in the Bambu-based macOS workspace, and the owner used Send and Print. The exact reviewed 2,479,359-byte program was acknowledged by the matched M5, including one print-start reply. The owner confirmed the printer was working and supplied a photograph of the completed tray on January 1, 2027. Its rim, rounded corners and visible surfaces appear clean and intact in that photo; elapsed time and dimensional measurements were not reported. Temporary permissions were removed. Only this reference job is qualified so far. No phone, vendor app, or firmware change was needed.

[December 31 validation](docs/VALIDATION.md#december-31--bambu-workspace-and-stock-m5-wireless-reference-test) · [Architecture](docs/ARCHITECTURE.md) · [Roadmap](docs/ROADMAP.md)

## Earlier progress · December 30, 2026

**A real AI-designed part, sliced by LayerIQ and physically printed.** On December 29, the owner completed a twin-boss mounting base on an AnkerMake M5 using LayerIQ-generated G-code exported via USB. The printer reported 31 min 57 sec against a 32 min 59 sec estimate. Caliper readings were 40.05 mm, 24.03 mm and 9.99 mm compared with nominal dimensions of 40 mm, 24 mm and 10 mm respectively. The owner reported excellent surface finish and bed adhesion. This is one demonstrated physical print, not a claim of general printer compatibility or certified dimensional accuracy.

The December 30 experience-first D5 candidate passed 52 independently rerun focused tests and three native harnesses, including six real offline Orca slices. It brings conversational requests, review-before-acceptance, local voice choices and simple print priorities together with Expert Mode. During the December 30 owner-attended D5 session, the four guided slicing priorities and an actual manually adjusted slice were demonstrated, and local Heart/Bella playback was approved. A D5 speech-recognition regression discarded earlier dictated words. The signed D6 correction passed 29 independently rerun focused tests, and the owner confirmed physical pause retention and spoken correction in the running app. D7 then corrected the Home alignment (independently verified for three window widths), and the owner accepted the updated appearance on the actual monitor. Three experience milestones are accepted again; file-menu discoverability, full expert controls, real layer-by-layer toolpath inspection, and final slicing acceptance remain open.

[Physical print evidence](docs/VALIDATION.md#december-29--completed-twin-boss-mounting-base-print) · [D5/D6 attended results](docs/VALIDATION.md#december-30--owner-attended-d6-dictation) · [Updated roadmap](docs/ROADMAP.md)

The subsequent Bambu-derived B1–B3 foundation gates verified mesh interchange, a source-built ARM64 slicer, and a signed offline native GUI with actual rendered M5 toolpath layers. B3 was an instrumented fixture, not a manually usable or AI-integrated release. B4 subsequently passed manual-workspace acceptance; the accepted earlier LayerIQ prototype remains preserved. The product's central vision remains a continuous agent-guided design and printing conversation, not a reskinned slicer. [Experience-first roadmap](docs/ROADMAP.md#the-interactive-3d-printing-experience--product-north-star).

## Earlier development milestone · December 29, 2026

**From a natural-language design requirement to an actual CAD model and OrcaSlicer output.** In an attended session, the owner asked LayerIQ to make a 40 × 20 × 4 mm mounting plate with two 5.5 mm through-holes spaced 28 mm center-to-center and rounded corners. Studio generated a real local CAD solid, presented it for review, and accepted the owner's explicit Apply action. The approved design then carried directly into Slicer.

![Actual LayerIQ Studio screenshot: generated mounting plate, owner prompt and applied design revision](assets/layeriq-live-mounting-plate-20261229.png)

![Actual LayerIQ Studio screenshot: wireframe and local geometry verification for the same mounting plate](assets/layeriq-live-geometry-checks-20261229.png)

<sub>Original owner-captured native application screenshots, December 29, 2026. Not mockups or AI-generated product imagery. The geometry checks report a closed 3,044-triangle mesh, 40 × 20 × 4 mm bounds and an enclosed volume of approximately 2,979 mm³.</sub>

The first actual local OrcaSlicer run was followed by a live AI settings review, owner approval and a second actual slice.

| Recorded estimate | Initial slice | Revised slice |
| --- | ---: | ---: |
| Print duration | 14m 38s | 12m 02s |
| Filament | 2.57 g | 3.11 g |
| Layers | 33 | 20 |

These are estimates from generated G-code, not measured print times. The revised settings changed both layer height and infill, so this is not a like-for-like quality or optimization benchmark. The mounting plate was **not printed**: the build-plate and material selection needs confirmation, and the native Mac-to-iPhone printer-ready handoff is still being qualified. The existing companion has demonstrated an owner-assisted AnkerMake file handoff in private testing.

[Read the detailed attended validation record](docs/VALIDATION.md#december-29-attended-mounting-plate).

## The LayerIQ workspace

### Studio — create your model

![LayerIQ Studio — native 3D workspace showing a synthetic ring test part and project requirements](assets/layeriq-studio.png)

Describe what you want to make, discover sourced models, create and revise supported parametric designs, and inspect your model in a native 3D viewport.

### Slicer — preparing the print

![LayerIQ Slicer — native print preparation, profile review, and proposed settings for a synthetic ring](assets/layeriq-slicer.png)

Review machine, material and process profiles. Evaluate AI-assisted recommendations, approve changes, generate actual OrcaSlicer toolpaths, and inspect estimates and warnings.

<sub>Authentic screenshots of an earlier development prototype using a synthetic reference part, previously published on the Applied Intelligence website.</sub>

## One connected workflow

| 01 · Define | 02 · Design | 03 · Prepare | 04 · Validate |
| --- | --- | --- | --- |
| Requirements and sourced models | Parametric CAD and revision history | Profile review and actual slicing | Estimates, warnings and supervised hardware qualification |

Your model, design requirements, revisions and print settings stay together in one project. You can refine a design without starting the entire print-preparation process over.

## Public development status

LayerIQ is in private, personal-use prototype development. This public repository currently contains project documentation and governance materials, **not a downloadable application or the complete application source**.

The intended public offering is a **free, open-source 3D printing application**, subject to completion, security review and third-party licensing clearance. The application itself is intended to be free; optional external AI services may require a user-provided account or API credits. Public documentation is available now, while application source and installers are not yet released.

| Capability | Public evidence through December 31, 2026 |
| --- | --- |
| Native macOS interface, interactive mesh viewport and shared project revisions | Prototype demonstrated |
| Source-built Bambu Studio slicing and toolpath inspection | Actual native Prepare/Preview, manual import, settings and layer scrubbing demonstrated; earlier Orca results retained |
| AI-assisted profile review, apply and rollback | Prototype demonstrated with live AI and actual slicing |
| Local parametric CAD | Live conversational design → validated geometry → approved revision → actual slice demonstrated |
| Model discovery and adaptation | Live model discovery demonstrated; external import remains to qualify |
| Printer telemetry and camera | Owner-attended live M5 identity and fresh nozzle/bed readings demonstrated; camera and light qualification pending |
| Physical print acceptance | Completed M5 USB references and separate wireless cube; native tray completed with owner photograph |
| Direct desktop wireless printing | Native 0.7.7 Send and Print completed on stock M5 for one exact reviewed tray; general-job and Bambu hardware qualification pending |
| Experience-first D5–D7 and Bambu foundation | Guided priorities, repaired dictation, local Heart/Bella playback and manually usable advanced slicer accepted; broader conversational revisions and general-job printing remain open |
| Adaptive calibration | Not yet qualified |

<details>
<summary>December 27, 2026 — detailed development milestones and evidence</summary>

### First live design-to-slice milestone · December 27, 2026

A natural-language request produced a real **30 × 20 × 8 mm calibration block with a 6 mm through-hole** through the live AI provider and local CadQuery engine. The native application presented the pending design, accepted explicit human approval, handed the geometry to Slicer, and generated actual OrcaSlicer toolpaths.

| Result | Recorded value |
| --- | ---: |
| Closed mesh | 1,024 triangles |
| Detected mesh topology defects | 0 |
| Slice layers | 67 |
| Estimated print time | 19m 37s |
| Estimated filament | 3.45 g |
| Reported backend regression tests | 85/85 |
| Reported Swift regression tests | 25/25 |

### Live model discovery milestone · December 27, 2026

The native Studio workspace completed an actual, explicitly enabled web search for a printable calibration cube. It displayed a sourced STL listing with creator, stated license and a manual import option. No model was downloaded or imported. The signed candidate recorded 101 passing backend tests and 31 passing Swift tests, including synthetic discovery, provenance, import and slicing checks. External model import and search-cost optimization remain to be qualified.

### Offline printer integration milestone · December 27, 2026

The native printer workspace and read-only adapter completed isolated, synthetic qualification for device identity, measurement freshness, connection lifecycle, failure handling, and synthetic camera frames. A separate reviewer passed all 17 focused regression cases on the corrected candidate. Development reports recorded 211 passing backend tests and 62 passing Swift tests. No real printer or camera was contacted; configured connection and hardware verification are next.

A subsequent offline bridge-evidence milestone independently passed 20/20 focused regression tests, including measurement freshness, with signed artifact and rollback checks. Development reports recorded 238 passing backend tests and 62 passing Swift tests. Native session integration subsequently passed independent offline acceptance: 41 focused Node tests and 13 Swift client/presenter tests, with signed app pairing, rollback and a packaged LayerIQ Dock icon verified. Development reports recorded 259 Node and 75 Swift passes. The attended-connection preparation subsequently passed independent focused verification (8/8 Node and 3/3 Swift tests); signed app/backend pairing and rollback were verified. Development reports recorded 278 Node, 82 Swift and four synthetic TLS checks. Those offline tests did not contact hardware. A subsequent owner-attended test established authenticated live M5 status, confirmed identity and both fresh device-timestamped temperature readings matched the physical printer. No camera, light, motion, heating, upload or print commands were performed.

Read the [validation record](docs/VALIDATION.md) for scope, limitations and acceptance details. The offline synthetic tests did not contact a printer or produce a physical part; the separately attended telemetry test did contact the printer.

### Print quality reference and next qualification · December 27, 2026

A previously successful owner-printed reference part and its exact slicer project have been preserved for later comparison. Native offline evidence integration and attended connection preparation are accepted. Owner-attended read-only identity and temperature status are demonstrated for the M5; camera and separately authorized light preparation are next. The optimization goal is a **25–35% reduction in measured print cycle time without noticeable quality loss**; this is a target, not an achieved result. The original part was printed with the existing vendor slicer, not LayerIQ.

These are development milestones, not production certifications. No public binary, installer, build instructions or compatibility guarantees are available at this stage.

</details>

## Architecture

```mermaid
flowchart TD
    A[Native SwiftUI workspace] --> B[Shared project and revision state]
    B --> C[Studio]
    B --> D[Slicer]
    C --> E[AI provider interface]
    D --> E
    C --> F[Local geometry engine]
    D --> G[Validated profiles and Bambu Studio engine]
    G --> H[Printer adapter boundary]
    H --> I[Attended hardware qualification]
```

The design favors local deterministic geometry and slicing over AI-generated raw machine instructions. AI proposes; validated tools execute within explicit permissions.

See [Architecture](docs/ARCHITECTURE.md) for component responsibilities and integration boundaries.

## Technology

- **SwiftUI** — native Apple Silicon macOS interface.
- **Node.js** — local orchestration and typed service boundary.
- **CadQuery / OpenCASCADE** — local parametric geometry.
- **Bambu Studio** — source-built slicer foundation and advanced workspace. OrcaSlicer remains the historical validated prototype engine.
- **Ankerctl** — separately qualified community transport for the stock M5 reference test; not bundled in this public repository.
- **AI provider interface** — conversational reasoning and structured tool calls, with future local provider support.
- **Printer adapters** — hardware-specific integrations, qualified individually.

See [Third-party technology and licensing](docs/THIRD_PARTY.md). LayerIQ is independently developed and is not endorsed by the referenced upstream projects or manufacturers.

## Platform roadmap

One product, one shared engineering core, multiple native interfaces.

| Platform | Direction |
| --- | --- |
| macOS | Complete and qualify the native Studio and Slicer application first |
| Windows | Native desktop variant with shared project format, engineering services and validated feature parity |
| iPhone | Existing private companion; explore direct authenticated submissions through the same qualified local printer bridge, with monitoring and approved controls later |
| iPad | Future standalone, full-featured local slicer, without requiring a desktop computer or mandatory cloud slicing; after the iPhone companion is working. Feasibility, licensing and distribution still require review |

Platform expansion follows macOS acceptance and printer qualification. Windows and mobile are not publicly released applications. Bambu Studio is the source foundation for the current macOS expert workspace, while LayerIQ retains its native Apple visual identity, continuous AI assistance and separately qualified printer adapters. The objective includes compatible factory presets and editable/importable user profiles; the current prototype is not yet at that level. Specific Bambu models, firmware and permitted integration paths remain unqualified. Future print optimization will compare known-good quality baselines with measured print times and results, without treating slicer estimates as physical validation.

## Project documentation

Read the [roadmap](docs/ROADMAP.md), [contribution guidelines](CONTRIBUTING.md) and [security policy](SECURITY.md). Public feedback, feature requests, accessibility suggestions and practical printing experiences are welcome. Please do not attach secrets, private printer credentials, personal photos or unlicensed model files.

## License

The independently authored materials published in this repository are available under [Apache License 2.0](LICENSE), unless otherwise marked. This does not change the licenses of third-party software, authorize distribution of the private prototype, grant trademark rights, or confer access to any AI service.

**LayerIQ — Powered by Applied Intelligence.**

