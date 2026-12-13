### Plygon

Technical artist. Procedural systems, environment art, and DCC tooling. Amateur astronomer.

HOWEST DAE, Game Graphics Production. Working stack: Blender (`bpy`, Geometry Nodes, shader / compositor graphs), Houdini (SOP, VEX, HDAs), Python, Unreal PCG.

**[Plygon-mcp](https://github.com/Plygonality/Plygon-mcp)**  
Local FastMCP bridges. Cursor speaks stdio; a DCC-side TCP listener runs commands on the main thread. Scene inspect → mutate → viewport capture → export. MIT. Bind is localhost only. No telemetry.

| DCC | Bind | Process |
|---|---|---|
| Blender 3.0+ | `127.0.0.1:9876` | add-on + `plygon-blender-mcp` |
| Houdini 19.5+ | `127.0.0.1:9877` | package + `plygon-houdini-mcp` |
| SolidWorks 2022+ | `127.0.0.1:9878` | listener + `plygon-solidworks-mcp` |
| Unreal Engine 5.4+ | `127.0.0.1:9879` | plugin + `plygon-unreal-mcp` |
| ZBrush 2026.0+ | `127.0.0.1:9880` | listener + `plygon-zbrush-mcp` |
| Substance 3D Painter 10.1+ | `127.0.0.1:9881` | plugin + `plygon-substance-painter-mcp` |
| Substance 3D Designer 11.2.1+ | `127.0.0.1:9882` | plugin + `plygon-substance-designer-mcp` |

**[NodeBridge](https://github.com/Plygonality/NodeBridge)**  
A work-in-progress tool for converting procedural node setups between Blender, Houdini, and Unreal Engine.

### Astronomy

Amateur astronomer. Open-source tooling for calibrated telescope data. Outputs are candidates for human review, not discoveries.

**[ASTRON_Observatory_tools](https://github.com/Plygonality/ASTRON_Observatory_tools)**  
Multi-observatory framework. Reads Roman, JWST, Hubble, TESS, Euclid, Rubin, ESO and ALMA products into one provenance-tracked model. Detection, photometry, anomaly ranking, injection-recovery validation, catalogue cross-match, time-domain and spectroscopy, audited SQLite candidate catalogue. Alpha.

| Tool | Scope |
|---|---|
| [NGRST-Discovery-Toolkit](https://github.com/Plygonality/NGRST-Discovery-Toolkit) | Roman ASDF ingest → detection → photometry → anomaly ranking |
| [RomanRecover](https://github.com/Plygonality/RomanRecover) | Injection-and-recovery completeness benchmarks for Roman WFI catalogues |
| [RomanArtifactLens](https://github.com/Plygonality/RomanArtifactLens) | Per-candidate DQ and background evidence packets for Roman WFI exposures |
| [WCSScene](https://github.com/Plygonality/WCSScene) | Calibrated image + WCS + catalogue → WCS-checkable Blender scene |

The three Roman tools are ported into ASTRON; the original repositories stay as-is.

[ArtStation](https://www.artstation.com/emil_van_dam) · [LinkedIn](https://www.linkedin.com/in/emil-van-dam-220731198) · [YouTube](https://youtube.com/@emiiiill20)
