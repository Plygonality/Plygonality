### Emil van Dam (Plygon)

I make procedural space environments in Blender and write tools for 3D software. I also search public telescope data for eclipses and fading sources.

I study Game Graphics Production at Howest DAE in Kortrijk, Belgium, and I'm open to internships, junior roles and freelance work.

**[plygonality.github.io](https://plygonality.github.io)** has my renders and blog, and a demo of each tool below that runs in your browser.

### 3D software

| Tool | What it does | Status |
|---|---|---|
| [Plygon-mcp](https://github.com/Plygonality/Plygon-mcp) | Lets an AI agent read and edit the scene you have open in Blender, Houdini, SOLIDWORKS or Unreal Engine. ZBrush, Substance Painter and Substance Designer are experimental. | Released, 0.2.5 |
| [NodeBridge](https://github.com/Plygonality/NodeBridge) | Rebuilds Blender node graphs in Houdini and Unreal Engine 5, using their own nodes. | 0.5.0, partly untested |
| [WCSScene](https://github.com/Plygonality/WCSScene) | Puts telescope images and source catalogues into Blender at their real sky positions. | Usable, not tested on flight data |

Plygon-mcp runs on your own computer, with a separate port for each program:

| DCC | Bind | Process |
|---|---|---|
| Blender 3.0+ | `127.0.0.1:9876` | add-on + `plygon-blender-mcp` |
| Houdini 19.5+ | `127.0.0.1:9877` | package + `plygon-houdini-mcp` |
| SolidWorks 2022+ | `127.0.0.1:9878` | listener + `plygon-solidworks-mcp` |
| Unreal Engine 5.4+ | `127.0.0.1:9879` | plugin + `plygon-unreal-mcp` |
| ZBrush 2026.0+ | `127.0.0.1:9880` | listener + `plygon-zbrush-mcp` |
| Substance 3D Painter 10.1+ | `127.0.0.1:9881` | plugin + `plygon-substance-painter-mcp` |
| Substance 3D Designer 11.2.1+ | `127.0.0.1:9882` | plugin + `plygon-substance-designer-mcp` |

I work mostly with Geometry Nodes, and also in Houdini and Unreal Engine 5. The tools are written in Python.

### Astronomy

I'm an amateur astronomer. None of my results is a confirmed discovery.

- [TIC 259784884](https://plygonality.github.io/blog/tic-259784884.html): Gaia had already listed this star as a binary. In TESS data the two stars also eclipse each other, every 28.63 days.
- [Brown dwarf candidates](https://plygonality.github.io/blog/gaia-tess-brown-dwarfs.html): stars with a Gaia DR4 orbit where TESS shows a dip in brightness at the predicted time.
- [AT 2026anlz](https://plygonality.github.io/blog/at-2026anlz.html): a fading source in Roman's commissioning images. Quinten Tomaro reported it first, and I reported it independently on the same day.

**[ASTRON](https://github.com/Plygonality/ASTRON_Observatory_tools)** is my main astronomy tool. It searches data from Roman, JWST, Hubble, TESS and other observatories. An optional part, Transient Hunter, watches Roman's public catalogues for sources that change. It's an early version, tested on synthetic data.

ASTRON includes two earlier tools: [RomanArtifactLens](https://github.com/Plygonality/RomanArtifactLens), which collects evidence about one position in a Roman image, and [RomanRecover](https://github.com/Plygonality/RomanRecover), which measures how many sources a search misses.

[ArtStation](https://www.artstation.com/emil_van_dam) · [LinkedIn](https://www.linkedin.com/in/emil-van-dam-220731198) · [YouTube](https://youtube.com/@emiiiill20) · [Instagram](https://www.instagram.com/er_vandam)
