# Validation record — December 29, 2026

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

## December 29 attended mounting plate

This was an owner-attended exercise of the running native macOS application, using the live Studio AI provider, the local CAD engine and actual OrcaSlicer 2.5.4. It was not a mocked design or a simulated slicer. The owner requested 40 × 20 × 4 mm, two Ø5.5 mm through-holes 28 mm apart, rounded corners and no supports. The local engine produced the plate; the owner reviewed and applied design revision r1. The screenshots are original owner captures.

- [Studio: applied solid and design requirements](../assets/layeriq-live-mounting-plate-20261229.png)
- [Studio: wireframe and geometry checks](../assets/layeriq-live-geometry-checks-20261229.png)

| Geometry result | Recorded value |
| --- | ---: |
| Bounding dimensions | 40.0 × 20.0 × 4.0 mm |
| Mesh triangles | 3,044 |
| Mesh topology | Closed mesh |
| Reported solid volume | 2,979.039 mm³ |
| Through-hole size / center spacing | Requested 5.5 mm / 28 mm; proposal matches |

The native Slicer first generated local G-code using the working profile, then the owner requested a live AI review of settings, applied a revised profile and sliced again. The second profile proposed disabling supports, switching to 0.2 mm layers, 40% gyroid infill, slower wall and initial-layer speeds, and no brim. Both generated file results were independently read from disk.

| Output record | Initial | Revised |
| --- | ---: | ---: |
| Bytes | 710,657 | 682,455 |
| Layers | 33 | 20 |
| Estimated duration | 14m 38s | 12m 02s |
| Estimated filament | 2.57 g | 3.11 g |
| SHA-256 | `5d255203c0025613373fc39b342328601105f926e227fbe5b9394b531e16e72d` | `6374f4757963dc66df3c73b5f133690a5de583e605a6383136a4d1deaf129f17` |

The private G-code itself is not published. Both files contained an unconfirmed 35 °C bed setting; neither was sent to or printed by the printer. This deliberately stops at verified design, AI-assisted settings review and actual local slice. Physical quality, fit, print duration, native Mac-to-iPhone delivery and general printer compatibility are not established by this test.

The owner identified actionable improvements: native plate/material selection, clearer slice results and toolpath feedback, wheel zoom, and a native printer-ready iPhone handoff. A future optional Expert Mode will expose direct controls within the same project rather than requiring a second slicer.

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
