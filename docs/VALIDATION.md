# Validation record — December 27, 2026

This is a sanitized milestone summary of internal prototype acceptance, not an independently reproducible public test suite or a production certification. The application source and private evidence remain unpublished.

## Live conversational design to slicing

The prototype demonstrated the following workflow in the native macOS interface:

1. A live AI request described a 30 × 20 × 8 mm calibration block with a centered 6 mm through-hole.
2. The model invoked the approved design-proposal tool.
3. CadQuery generated a real solid and exported its mesh.
4. The proposal remained pending until explicit human approval.
5. The approved revision was sent to Slicer and processed by the actual OrcaSlicer engine.

| Measurement | Recorded result |
| --- | ---: |
| Bounding dimensions | 30 × 20 × 8 mm |
| Through-hole diameter | 6 mm |
| Valid solids | 1 |
| Mesh triangles | 1,024 |
| Detected open, nonmanifold or degenerate edges | 0 |
| OrcaSlicer layers | 67 |
| Estimated print duration | 19m 37s |
| Estimated filament mass | 3.45 g |

The CAD integration uses a finite, validated parametric specification rather than unrestricted generated Python. The local geometry process is isolated, and design proposals cannot apply themselves.

## Regression evidence

The corrected Gate D build recorded 85 passing Node.js tests and 25 passing Swift tests in its development reports. The live workflow was subsequently exercised by a separate acceptance agent through the native interface. A real integration defect involving stale tool instructions was identified and corrected before live acceptance.

## Live sourced model discovery

An owner-approved, bounded search through the native Studio interface returned one public printable STL listing after two hosted web searches. The application displayed the creator, original source page, stated license, supporting text and uncertainty, with explicit browser-open and import controls. The listing was not independently evaluated for physical suitability or licensing; no file was downloaded, no design was applied and no printer was contacted. The signed discovery candidate recorded 101 passing Node.js tests and 31 passing Swift tests, including mocked search and synthetic import/provenance checks. A real external-file import is still pending. The observed search usage also motivates a separate cost/efficiency review before routine use.

## Offline read-only printer integration

An isolated, synthetic qualification demonstrated the native printer status workspace, explicit connection lifecycle, conservative identity and freshness checks, bounded failure handling, and validation of synthetic camera frames. A separate reviewer verified 17/17 focused regression cases on the corrected candidate, with signed build and recoverable baseline checks. Development reports recorded 211 passing backend tests and 62 passing Swift tests. The test did not establish real hardware connectivity or camera access. Configured connection authentication, actual device identity, source measurement freshness, and live camera access remain separate qualification milestones.

## Owner reference baseline and preparation

The original, successful reference print was produced using the existing vendor slicer. Its original geometry and complete stored slicer project, including object-level settings overrides, have been captured and verified byte-identical across the owner’s development computers. The reference is preserved unchanged; any future optimization uses a separate working copy. Slicer time and material estimates do not establish actual elapsed time or real material consumption. No quantitative improvement has yet been measured and LayerIQ did not produce the original physical print.

## Offline bridge evidence qualification

A subsequent isolated bridge-evidence candidate independently passed 20/20 focused synthetic regression tests, including conservative measurement freshness and independent nozzle/bed handling. Signed application pairing and a recoverable baseline were verified. The development reports recorded 238 passing Node.js tests and 62 passing Swift tests; the full suites were not independently repeated in this closure. The following native evidence integration milestone independently passed 41/41 focused Node and 13/13 Swift client/presenter tests. Verified signed application pairing, recoverable rollback and packaged Dock icon. The full development reports recorded 259 Node and 75 Swift passing tests; the complete suites were not independently repeated. The prototype displays independent nozzle and bed sensor status only when source identity and measurement freshness are supported by synthetic evidence. No live account, printer, camera or machine-control operation was part of this phase.

## Attended connection preparation (offline)

A later independent acceptance verified owner identity-entry behavior, configuration validation and status presentation using synthetic data. The exact focused closure passed 8/8 Node and 3/3 Swift tests; signed candidate pairing and recoverable baseline checks passed. Development reported 278 Node, 82 Swift and four synthetic TLS tests; the full suites were not independently repeated. Real device identity, account authentication, broker certificate validation, measurement timestamps, temperatures and camera behavior remain unqualified. No live credentials, device or printer operation was used.

## Owner-attended live M5 status demonstration

The exact reviewed native candidate established an authenticated, verified encrypted connection to the supported M5 adapter. The owner confirmed the matching printer and compared both fresh device-timestamped nozzle and bed readings with the physical display; both matched. The native interface showed confirmed identity and two fresh sensors. The connection was stopped and its local listener verified closed. Print state, progress, targets, and firmware reporting remain unqualified. Camera, light, motion, heating, uploads and physical printing were not exercised. This is one attended prototype demonstration, not universal printer compatibility or a production release.

## Scope and limitations

- This is one synthetic calibration part, not a benchmark of arbitrary CAD generation.
- Geometry and slice estimates do not establish physical strength, fit, print quality or material consumption.
- The original design-to-slice acceptance was synthetic. The later attended status test contacted one real printer, without printing a physical part.
- Live model discovery is demonstrated; actual external model import, licensing review and physical suitability remain unqualified.
- Read-only identity and two temperature sensors were demonstrated on the M5; camera, light, other status fields and calibration feedback require separate qualification.
- Public source and binary distribution remain subject to dependency licensing, security and release review.
