# Architecture

LayerIQ is designed as one native application with two workspaces and one shared manufacturing project.

## Component boundaries

| Component | Responsibility |
| --- | --- |
| Native SwiftUI | Conversation, model viewport, project navigation, explicit approvals |
| Project state | Requirements, geometry revisions, manufacturing context, provenance |
| Local orchestration | Typed requests, validation, scoped execution, error handling |
| Studio | Research and design proposals, parametric geometry and mesh inspection |
| Geometry engine | Deterministic local construction and export; STL by default, optional STEP |
| Slicer | Printer/filament/process profiles, reviewable changes, toolpath preparation |
| OrcaSlicer / Bambu Studio source foundation | Existing verified prototype uses OrcaSlicer; approved migration qualifies Bambu-derived Prepare/Preview, actual slicing and toolpath rendering separately before replacing it |
| Printer adapter | Individually qualified telemetry and hardware capabilities |
| AI providers | Structured reasoning and proposals; no unrestricted command execution |

## Approved workspace migration — December 30, 2026

Use the actual pinned Bambu Studio source for the advanced slicer workspace instead of independently reimplementing its settings and toolpath visualization. The existing validated LayerIQ Studio, local CAD geometry engine, project/revision identity, explicit review and Apply, providers, and Heart/Bella voice remain authoritative and are preserved until integration is qualified. The B3 isolated signed fixture demonstrated source-built Prepare/Preview and actual GPU layer rendering under automated control. B4 targets manual operability; integrated conversation is a later gate. No vendor plugin is copied, no direct printer connection is implied by a profile, and no public source or installer is released by this documentation.

The agent must stay available across Studio, Prepare and Preview, including Expert Mode. Route model selections and intent through typed, revision-bound tools; preserve the current profile and project while reviewing actual geometry/settings proposals; invalidate dependent output after accepted geometry or setting changes. Appearance previews are distinct from physical material settings. Keep actual per-file output digests, since repeated slices can differ.

## Design-to-manufacture flow

1. Capture the purpose, constraints, dimensions and material requirements.
2. Find a suitable existing design when authorized and respect its license.
3. Propose geometry or parametric revisions using bounded local tools.
4. Validate solids, mesh integrity, fit, build volume and manufacturing constraints.
5. Review and approve the geometry revision.
6. Generate a validated manufacturing profile, then slice through the existing engine.
7. Review actual slice output. Hardware operations require separate qualification and approval.

Studio and Slicer share project requirements. A geometry change invalidates dependent slice results until they are regenerated. Slicing findings can inform a design revision.

## Trust boundaries

- Treat user prompts, downloaded model metadata and AI responses as untrusted input.
- Use typed, allowlisted tools with constrained paths and resource limits.
- Isolate generated geometry execution; never provide arbitrary shell or unrestricted filesystem access.
- Keep secrets in OS-protected storage. Do not put credentials in project files, logs, prompts or repository history.
- Keep local services authenticated and scoped to loopback where applicable.
- Use deterministic checks and retain reviewable revisions. Do not invent successful tool results.
- Never derive a physical strength rating from a visual preview or slice estimate.
- Camera processing, printer transfers and motion/thermal commands require independent, explicit authorization and hardware qualification.

## Release boundary

The private prototype and its dependency trees are not part of this public repository. Publication of source or binaries requires provenance, license, credential and safety review. The architecture is a direction, not a promise that every component is implemented.

