# Architecture

LayerIQ is designed as one native application with two workspaces and one shared 3D printing project.

## Component boundaries

| Component | Responsibility |
| --- | --- |
| Native SwiftUI | Conversation, model viewport, project navigation, explicit approvals |
| Project state | Requirements, geometry revisions, manufacturing context, provenance |
| Local orchestration | Typed requests, validation, scoped execution, error handling |
| Studio | Research and design proposals, parametric geometry and mesh inspection |
| Geometry engine | Deterministic local construction and export; STL by default, optional STEP |
| Slicer | Printer/filament/process profiles, reviewable changes, toolpath preparation |
| Bambu Studio source foundation | Current candidate: actual Prepare/Preview, manual advanced settings, real toolpath rendering and local slicing; original Orca-backed prototype retained as rollback reference |
| Printer adapter | Individually qualified telemetry and hardware capabilities |
| AI providers | Structured reasoning and proposals; no unrestricted command execution |

## Approved workspace migration — December 30, 2026

Use the actual pinned Bambu Studio source for the advanced slicer workspace instead of independently reimplementing its settings and toolpath visualization. The existing validated LayerIQ Studio, local CAD geometry engine, project/revision identity, explicit review and Apply, providers, and Heart/Bella voice remain authoritative and are preserved until integration is qualified. The B3 isolated signed fixture demonstrated source-built Prepare/Preview and actual GPU layer rendering under automated control. B4 passed manual-workspace acceptance. LayerIQ's docked Studio panel subsequently exercised design review and an actual slice; a live AI request also produced a verified new local CAD model. Broader reusable live design capabilities remain in development. No vendor plugin is copied, no direct printer connection is implied by a profile, and no public source or installer is released by this documentation.

The agent must stay available across Studio, Prepare and Preview, including Expert Mode. Route model selections and intent through typed, revision-bound tools; preserve the current profile and project while reviewing actual geometry/settings proposals; invalidate dependent output after accepted geometry or setting changes. Appearance previews are distinct from physical material settings. Keep actual per-file output digests, since repeated slices can differ.

## Printer transport — December 31, 2026

Profiles describe geometry and process limits; connectivity is separate. The desktop workflow must send only the current, reviewed slice through a printer-specific adapter. Bambu Studio's local P1S file handoff was demonstrated without an actual Bambu printer connection.

A separately attended stock-M5 reference test used an Ankerctl-compatible local Linux bridge with a verified account-associated printer identifier and a scoped network rule. The exact USB-verified cube transferred once, completed physically and was measured by the owner at 20.01–20.03 mm. The native LayerIQ 0.7.7 Send and Print path subsequently used a restricted authenticated host connection, matched the exact reviewed Bambu Preview program, and received a single successful transfer and start reply from the stock M5. Separate one-use authorizations and temporary network access were removed. The owner subsequently supplied a photograph of the completed native tray (January 1, 2027). General-job qualification, quantitative physical inspection, job-specific cryptographic printer readback and broad reliability remain open. Keep credential custody, printer identity, explicit job approval, transaction receipts and uncertain-outcome handling separate from AI. A future authenticated local host API can be shared by the Mac, Windows and iPhone companion without exposing raw printer controls or requiring the manufacturer app for the qualified route.

## Design-to-print flow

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

