### Plygon

Technical artist. Procedural systems, environment art, and DCC tooling.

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

[ArtStation](https://www.artstation.com/emil_van_dam) · [LinkedIn](https://www.linkedin.com/in/emil-van-dam-220731198) · [YouTube](https://youtube.com/@emiiiill20)
