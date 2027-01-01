# Validation record — December 31, 2026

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

The owner identified actionable improvements: native plate/material selection, clearer slice results and toolpath feedback, wheel zoom, and a native printer-ready iPhone handoff. The subsequent D5 candidate exposes a small set of manual controls; the owner-attended review below defines the remaining Expert Mode work.

## December 29 — completed twin-boss mounting-base print

This is a separate owner-attended manufacturing exercise, not the earlier unprinted 40 × 20 mm plate. The native Studio produced a 40 × 24 × 4 mm rounded base with two raised 10 mm diameter bosses, 6 mm high, and 5.5 mm through-holes. LayerIQ generated and exported the printer-ready G-code using its previously tested M5 reference workflow. The owner transferred it by USB to the AnkerMake M5 and completed the print.

| Quantity | Design or slice estimate | Actual owner evidence |
| --- | ---: | ---: |
| Length | 40.00 mm | 40.05 mm |
| Width | 24.00 mm | 24.03 mm |
| Boss outside diameter | 10.00 mm | 9.99 mm |
| Duration | 32m 59s | 31m 57s |
| Filament | 3.81 g | 4 g (printer display) |

The owner's photographs document the completed part, printer completion screen and three caliper readings. The owner described the surface finish as the best print they had seen from this printer and reported good adhesion on a freshly cleaned plate without hairspray. These are observations from one print, not a controlled quality, strength, fit or repeatability study. No claim is made that every dimension was measured or that the duration difference is a speed improvement over another physical print.

## December 30 — experience-first D5 candidate

The signed macOS candidate passed an independent offline review: 52 focused tests and three native harnesses, including six real local Orca slices. The four experience milestones are tracked separately from the overall release roadmap:

| Experience milestone | State |
| --- | --- |
| A — Interactive preview before accepting | Accepted in earlier attended test |
| B — Natural revisions that preserve unchanged dimensions | Accepted in earlier attended test |
| C — Dictation pause retention and improved local voice choices | Heart/Bella playback approved in D5; physical pause retention and correction passed in D6 |
| D — Simplified slicing and Expert Mode | Guided priorities and manual applied slice demonstrated in D5; full Expert Mode and final acceptance open |

The candidate makes it possible to begin with an ordinary request, review a real design proposal and choose better finish, strength, speed or less material. Expert controls expose selected process settings for reviewed changes. The working-profile estimates are not physical print qualifications; the fixed M5 USB/iPhone reference export uses separate settings. Physical mouse behavior, in-app voice and the combined workflow are part of the next attended test. No new paid AI calls, physical prints, or application release were part of this offline review.

## December 30 — owner-attended D5 session

The exact signed candidate was launched on the owner's Mac. This session used an existing 135 × 85 × 18 mm tray and local slicing. The following are owner observations and actual app-screen evidence, not substitute synthetic tests.

| Check | Observed result |
| --- | --- |
| Guided priorities | Four options visible; owner confirmed selectable reviews including better finish (0.15 → 0.12 mm layers) and less material (15% → 10% infill) |
| Manual settings | Wall count changed from 3 to 4; app displayed a ready slice estimate: 1h 44m 42s, 47.39 g, 120 layers |
| Local speech playback | Owner approved Heart and Bella when played inside the application |
| Native dictation pause | Failed: earlier utterance was discarded when the speaker paused and continued; correction and attended retest required |
| Home screen layout | Owner rejected visual alignment; center the composer and improve voice-control integration |
| Expert coverage and inspection | Owner rejected the small manual settings panel as insufficient; real layer-by-layer toolpaths and advanced support controls remain absent |
| Undo after the test | Requested; restoration not independently confirmed in this session |

No physical print was started. Estimates are not measured print results. The current preview shows the model rather than actual toolpaths; the working-profile slice remains unqualified for printing, and USB/iPhone export still uses a separate fixed M5 reference profile. The prior two design milestones retain acceptance. The previously accepted voice milestone was reopened for the dictation defect; the subsequent D6 retest below passed. The fourth milestone is not finally accepted. No claim of Bambu Studio feature parity or Bambu printer qualification is made.

## December 30 — owner-attended D6 dictation

The signed D6 candidate corrected the D5 buffer/recognition regression. The focused independent rerun passed 29 tests; the candidate signature, 33 paired backend files, 19 voice runtime assets and D5 rollback were verified. The owner confirmed the same physical pause test no longer deleted text. In a subsequent natural spoken correction, the owner said “I want to build” and then “wait, I want to make”; the app corrected the wording instead of restarting the draft. The owner also reported a pause of approximately five to ten seconds followed by resumed speech without losing earlier text. Heart and Bella were previously approved in the actual D5 app and their runtime was preserved. This is owner-attended evidence, not a claim of perfect speech recognition or exhaustive physical stress testing. No new print was started. The voice milestone is accepted again; the independent expert slicer and toolpath work remains open.

## December 30 — owner-attended D7 Home layout

The signed D7 candidate changed only native presentation and a test harness. Independent verification checked the signature, paired backend, unchanged voice assets and D6 rollback. Remeasurement of genuine native hidden-window captures at logical widths of 1000, 1290 and 1925 points found zero horizontal centering error across 12 D7 state/width combinations. The former 430-point offset at 1925 was eliminated. The owner accepted the Home appearance on the actual monitor, then identified a first-time usability gap: File-menu model/project import and project export were not discoverable. That workflow is not yet qualified. No new print or paid request was part of the layout validation.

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

- The examples are bounded calibration and mounting parts, not a benchmark of arbitrary CAD generation.
- Geometry and slice estimates do not establish physical strength, fit, print quality or material consumption.
- The original design-to-slice acceptance was synthetic. The later attended status test contacted one real printer without printing; the separate December 29 twin-boss USB print establishes one completed physical manufacturing example.
- Live model discovery is demonstrated; actual external model import, licensing review and physical suitability remain unqualified.
- Read-only identity and two temperature sensors were demonstrated on the M5; camera, light, other status fields and calibration feedback require separate qualification.
- Public source and binary distribution remain subject to dependency licensing, security and release review.


## December 30 — Bambu source foundation B1–B3 (private engineering checks)

- B1: a revision-bound 135 × 85 × 18 mm tray with 2,044 oriented faces transferred into the installed official Bambu CLI for an offline slice. This did not prove a source-built workspace.
- B2: compiled pinned Bambu Studio v02.09.02.65 (upstream revision 7aff212e8ab491fb29065973e65de5e5fe0918b8) ARM64 GUI and slicer engine from source, using workspace-local build dependencies. Two real offline slices and headless 90-layer slider navigation passed. The development bundle did not pass strict signing at this gate.
- B3: a uniquely identified, ad hoc signed and strictly verified isolated native GUI test host completed two scripted sessions. The real Anker M5 bed, Normal/Advanced controls, 3-to-4-wall reviewed replay, actual GUI slice and GPU-rendered layer slider positions 1, 45, 90 and 24 were captured. Independent review confirmed archive signature, artifact hashes, logs and screenshots. Three walls: estimated 1h13m20s and 48.34 g. Four walls: estimated 1h18m04s and 48.55 g. Both contained 90 extrusion layers. These are estimates, not physical results. The test plate temperature is unqualified; no printer was contacted or used.
- B3 remains an instrumented test host, not a manually operable release or integrated AI. The existing accepted LayerIQ D7 candidate, prior rollback and installed vendor app were preserved. B4 manual interaction was subsequently demonstrated on December 30; see the December 31 update below. Later integration must retain actual LayerIQ Studio, CAD, voice, shared project and review-before-Apply experience.

Application source, private build artifacts and G-code are not published here. No claim of hardware compatibility or affiliation is implied.

## December 31 — Bambu workspace and stock M5 wireless reference test

### Desktop and AI integration

- The source-built Bambu Studio workspace passed owner-attended manual import and viewport use, real upstream settings, actual slicing and interactive layer inspection. The owner accepted the appearance and familiar controls. LayerIQ's docked Studio panel now sits inside the workspace, with matched dark side-panel styling and retained LayerIQ branding.
- A separately approved live AI request generated a new 101.6 × 127 × 18 mm tray, independently measured from its geometry and visually confirmed by the owner. The reusable Studio offline fixture exercised actual geometry review, Apply/Reject, typing and real slicing; that fixture's provider was mock and was explicitly labeled as such.
- A reviewed P1S slice opened in installed Bambu Studio with matching estimated duration, material and 90 layers. No Bambu printer was connected or started. The app's keyboard input after canceling the handoff was retested by the owner.

### Stock AnkerMake M5 reference

One explicitly approved reference print used the existing [Ankerctl community fork](https://github.com/anselor/ankermake-m5-protocol/tree/88131a559fdd43105f16fb7d464e662b678cda19) on a local Linux host, not the LayerIQ slicer UI. The exact 20 mm calibration cube previously printed through USB was verified byte-for-byte before transfer. The owner signed in privately; the registered printer and LAN device identifiers matched. A temporary, tightly scoped network rule allowed the printer's return packets and was removed after the test, with the prior firewall state verified unchanged.

| Recorded observation | Result |
| --- | --- |
| G-code payload | 914,581 bytes |
| SHA-256 | `6619dfaf1a6682f37a2b4bf20e08a0e93abb0fcb5237a27a04e6e402096b4925` |
| Transfer | 100%, approximately four seconds; one application-level attempt |
| Print start reply | Success from the matched peer |
| Physical observation | Owner confirmed completed print |
| Completed wireless part / dimensional inspection | Owner reported 20.01–20.03 mm vs. nominal 20 mm |

The community transfer acknowledges operations but does not establish cryptographic, job-specific readback. The reference cube completed; comprehensive retry/failure handling and general-job qualification remain open. This was not an upload-only or unattended test, and does not establish Bambu hardware compatibility. No firmware changes, camera access, public network service, private credentials or G-code files are included in this repository.


### First completed native wireless print — LayerIQ 0.7.7 (December 31–January 1)

An attended test used the actual signed macOS candidate, native Bambu Preview, and the restricted authenticated local Linux-hosted M5 transport. The owner generated the tray, applied the geometry, selected four walls, sliced it, reviewed the exact current file, and clicked Send and Print once after explicit approval. The independent review verified the signed executable, the 35 activation evidence checksums and the offline refusal paths; matching local and remote receipts recorded payload acknowledgment and one successful start reply.

| Recorded observation | Result |
| --- | --- |
| Native model | 80 × 55 × 18 mm tray; four walls |
| Slice | 90 layers, 0.20 mm; 23.12 g; estimated 2h 14m |
| Exact reviewed payload | 2,479,359 bytes; SHA-256 `4b83c80291bf2f32500fe05340c1fedd7c9406f879510658ccd78c637e19ad1d` |
| Transfer and start | One application-level attempt; matched peer acknowledged data and start |
| Physical observation | Owner confirmed the printer was working after Send and Print |
| Completed tray / inspection | January 1, 2027: owner supplied a photograph of the completed tray in response to the completion check. Visible rim, rounded corners, walls and interior appear intact; no obvious defects are visible at that angle. Actual duration, weight and dimensional measurements were not reported. |
| Authorization cleanup | Both one-use permits removed; original firewall state verified restored |

This demonstrates the integrated native design-to-physical-print workflow for one bounded reference job. The owner's completion photograph is private evidence; it does not establish dimensional accuracy, strength, measured speed, repeatability, or general release or universal printer support. No separate vendor app, phone, firmware modification, or paid AI call was needed for this test. The owner found switching from the approved CAD design to Prepare confusing; clearer workflow guidance remains a development item. No private credentials, host addresses, printer identifiers, or G-code files are published.
