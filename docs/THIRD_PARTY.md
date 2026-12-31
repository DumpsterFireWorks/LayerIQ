# Third-party technology and licensing

LayerIQ's public repository contains independently authored project materials only. The following upstream projects are architectural dependencies or research references; their code and binaries are not bundled here.

| Technology | Upstream | License / boundary |
| --- | --- | --- |
| Bambu Studio | [Bambu Studio](https://github.com/bambulab/BambuStudio) | AGPL-3.0; pinned source-build foundation. Review corresponding source, modifications, and redistribution obligations; proprietary networking components are separate and not bundled here. |
| OrcaSlicer | [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) | AGPL-3.0; preserve applicable source and redistribution obligations. |
| CadQuery | [CadQuery](https://github.com/CadQuery/cadquery) | Apache-2.0; review the complete dependency chain, including the geometry kernel. |
| Open CASCADE Technology | [OCCT](https://github.com/Open-Cascade-SAS/OCCT) | LGPL-2.1 with additional exception; confirm exact distributed version and notices. |
| Sign in with ChatGPT DevKit | [Official DevKit](https://github.com/openai/sign-in-with-chatgpt-devkit) | Noncommercial License v1.0; separate service terms and permissions apply. |
| AnkerMake protocol research | [ankerctl](https://github.com/Ankermgmt/ankermake-m5-protocol) and [anselor fork](https://github.com/anselor/ankermake-m5-protocol/tree/88131a559fdd43105f16fb7d464e662b678cda19) | GPL-3.0; unofficial community transport used in an attended reference test. Any packaging, source obligations and hardware compatibility require separate review. |

The separate-executable and provider architecture is intended to make components replaceable. It is not a blanket determination that licenses are compatible. Before publishing application source or binaries, review the exact code, linkage, modifications, dependencies, notices and intended use. Do not relicense upstream material under the public repository's Apache license.

No third-party trademarks, logos, model files, credentials, private data or upstream binary artifacts are included. No endorsement or affiliation is implied.

