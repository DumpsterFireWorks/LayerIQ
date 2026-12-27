# LayerIQ

**Intelligent additive manufacturing.**  
Powered by **[Applied Intelligence](https://appliedintelco.com/)**.

[Official website](https://appliedintelco.com/) · [Research and development](https://appliedintelco.com/research)

[![License: Apache 2.0](https://img.shields.io/badge/public%20materials-Apache%202.0-B5D3E2.svg)](LICENSE)
[![Status: Research prototype](https://img.shields.io/badge/status-research%20prototype-596779.svg)](docs/ROADMAP.md)
[![Platform: macOS](https://img.shields.io/badge/platform-macOS%20%7C%20Apple%20Silicon-263746.svg)](docs/ARCHITECTURE.md)

LayerIQ is an experimental, native macOS manufacturing workspace that brings conversational design and intelligent slicing into a single workflow.

Instead of starting with a file and hundreds of machine settings, start with what you need to make. Research existing designs, develop and refine geometry, evaluate manufacturing constraints, and prepare a print using established local engineering engines.

> **Describe what you need. Engineer it together. Manufacture it.**

## Two workspaces. One project.

| Studio | Slicer |
| --- | --- |
| Describe a manufacturing problem | Select machine, material and process profiles |
| Discover existing printable designs with source and license information | Review and approve AI-assisted setting changes |
| Create and revise parametric geometry | Generate actual toolpaths with OrcaSlicer |
| Inspect a 3D model and design requirements | Review print estimates, warnings and results |
| Evaluate manufacturing feasibility | Prepare for supervised printer integration |

A shared project retains geometry, requirements and revision history so that manufacturing decisions can inform design, and design decisions can inform slicing.

## Architecture

```mermaid
flowchart TD
    A[Native SwiftUI workspace] --> B[Shared project and revision state]
    B --> C[Studio]
    B --> D[Slicer]
    C --> E[AI provider interface]
    D --> E
    C --> F[Local geometry engine]
    D --> G[Validated profiles and OrcaSlicer]
    G --> H[Printer adapter boundary]
    H --> I[Attended hardware qualification]
```

The design favors local deterministic geometry and slicing over AI-generated raw machine instructions. AI proposes; validated tools execute within explicit permissions.

See [Architecture](docs/ARCHITECTURE.md) for component responsibilities and integration boundaries.

## Development status

LayerIQ is in private, personal-use prototype development. This public repository currently contains project documentation and governance materials, **not a downloadable application or the complete application source**.

The intended public offering is a **free, open-source manufacturing application**, subject to completion, security review and third-party licensing clearance. The application itself is intended to be free; optional external AI services may require a user-provided account or API credits. Public documentation is available now, while application source and installers are not yet released.

| Capability | Status |
| --- | --- |
| Native macOS interface, interactive mesh viewport and shared project revisions | Prototype demonstrated |
| Local OrcaSlicer execution | Demonstrated with synthetic parts |
| AI-assisted profile review, apply and rollback | Prototype demonstrated with live AI and actual slicing |
| Local parametric CAD | Live conversational design → validated geometry → approved revision → actual slice demonstrated |
| Model discovery and adaptation | Live model discovery demonstrated; external import remains to qualify |
| Printer telemetry and camera | Owner-attended live M5 identity and fresh nozzle/bed readings demonstrated; camera and light qualification pending |
| Physical print acceptance and adaptive calibration | Not yet publicly qualified |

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

Read the [validation record](docs/VALIDATION.md) for scope, limitations and acceptance details. This synthetic test did not contact a printer or produce a physical part.

### Manufacturing reference and next qualification · December 27, 2026

A previously successful owner-printed reference part and its exact slicer project have been preserved for later comparison. Native offline evidence integration and attended connection preparation are accepted. Owner-attended read-only identity and temperature status are demonstrated for the M5; camera and separately authorized light preparation are next. The optimization goal is a **25–35% reduction in measured print cycle time without noticeable quality loss**; this is a target, not an achieved result. The original part was printed with the existing vendor slicer, not LayerIQ.

These are development milestones, not production certifications. No public binary, installer, build instructions or compatibility guarantees are available at this stage.

## Technology

- **SwiftUI** — native Apple Silicon macOS interface.
- **Node.js** — local orchestration and typed service boundary.
- **CadQuery / OpenCASCADE** — local parametric geometry.
- **OrcaSlicer** — established slicing engine.
- **AI provider interface** — conversational reasoning and structured tool calls, with future local provider support.
- **Printer adapters** — hardware-specific integrations, qualified individually.

See [Third-party technology and licensing](docs/THIRD_PARTY.md). LayerIQ is independently developed and is not endorsed by the referenced upstream projects or manufacturers.

## Platform roadmap

One product, one shared engineering core, multiple native interfaces.

| Platform | Direction |
| --- | --- |
| macOS | Complete and qualify the native Studio and Slicer application first |
| Windows | Native desktop variant with shared project format, engineering services and validated feature parity |
| iPhone / iPad | Exploratory printer companion for secure status, camera, progress, notifications, and qualified controls |

Platform expansion follows macOS acceptance and printer qualification. Windows and mobile are roadmap items, not released applications. Future manufacturing feedback will compare known-good quality baselines with actual print cycle time and measured results, without treating slicer estimates as physical validation.

## Roadmap and participation

Read the [roadmap](docs/ROADMAP.md), [contribution guidelines](CONTRIBUTING.md) and [security policy](SECURITY.md). Public issue reports and design feedback are welcome; please do not attach secrets, private printer credentials, personal photos or unlicensed model files.

## License

The independently authored materials published in this repository are available under [Apache License 2.0](LICENSE), unless otherwise marked. This does not change the licenses of third-party software, authorize distribution of the private prototype, grant trademark rights, or confer access to any AI service.

**LayerIQ — Powered by Applied Intelligence.**

