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

## Scope and limitations

- This is one synthetic calibration part, not a benchmark of arbitrary CAD generation.
- Geometry and slice estimates do not establish physical strength, fit, print quality or material consumption.
- No printer was contacted and no physical part was printed in this acceptance test.
- Model discovery is the next approved development milestone; live search and import are not yet accepted.
- Printer connectivity, camera monitoring and calibration feedback require separate qualification.
- Public source and binary distribution remain subject to dependency licensing, security and release review.
