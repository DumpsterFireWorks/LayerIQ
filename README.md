# LayerIQ

**Intelligent additive manufacturing.**  
Powered by **Applied Intelligence**.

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
| Discover existing printable designs (planned) | Review and approve AI-assisted setting changes |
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

| Capability | Status |
| --- | --- |
| Native macOS interface and shared project workflow | Prototype demonstrated |
| Local OrcaSlicer execution | Demonstrated with synthetic parts |
| AI-assisted profile review, apply and rollback | Prototype demonstrated |
| Local parametric CAD | Engine qualified; end-to-end generation undergoing qualification |
| Model discovery and adaptation | Planned |
| Printer telemetry and camera | Read-only integration under qualification |
| Physical print acceptance and adaptive calibration | Not yet publicly qualified |

These are development milestones, not production certifications. No public binary, installer, build instructions or compatibility guarantees are available at this stage.

## Technology

- **SwiftUI** — native Apple Silicon macOS interface.
- **Node.js** — local orchestration and typed service boundary.
- **CadQuery / OpenCASCADE** — local parametric geometry.
- **OrcaSlicer** — established slicing engine.
- **AI provider interface** — conversational reasoning and structured tool calls, with future local provider support.
- **Printer adapters** — hardware-specific integrations, qualified individually.

See [Third-party technology and licensing](docs/THIRD_PARTY.md). LayerIQ is independently developed and is not endorsed by the referenced upstream projects or manufacturers.

## Roadmap and participation

Read the [roadmap](docs/ROADMAP.md), [contribution guidelines](CONTRIBUTING.md) and [security policy](SECURITY.md). Public issue reports and design feedback are welcome; please do not attach secrets, private printer credentials, personal photos or unlicensed model files.

## License

The independently authored materials published in this repository are available under [Apache License 2.0](LICENSE), unless otherwise marked. This does not change the licenses of third-party software, authorize distribution of the private prototype, grant trademark rights, or confer access to any AI service.

**LayerIQ — Powered by Applied Intelligence.**

