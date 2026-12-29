# Ashley PCB · Ash & Bloom

An unofficial *Silver Palace* fan art PCB. On **Ash**, Ashley appears as the detective assistant with Cinderella rising behind her. **Bloom** holds a memory of *Magic Night*.

[![Ash · front 3D view](preview/ash.png)](preview/ash.png)

[![Bloom · back 3D view](preview/bloom.png)](preview/bloom.png)

60 × 90 mm · R3 corners · 1.6 mm two-layer FR-4 · 1 oz copper · four Ø3 mm plated holes

Full-color printing on white solder mask creates the dark background. Exposed copper with an ENIG finish forms the gold lines and rings.

## Finish studies

Compare the original gold, silver, and a silver rim with gold accents from left to right. Ash is on top and Bloom is below.

[![Gold, silver and silver with gold accents on both sides](preview/metal-study.png)](preview/metal-study.png)

Both sides pair a gold rim and gold hole rings with silver traces. On **Bloom**, the halo and three stars echo the gold of Cinderella’s crown on **Ash**.

[![Gold rims and silver traces, with a gold halo and three gold stars on Bloom](preview/gold-rim-silver-details.png)](preview/gold-rim-silver-details.png)

The project files use gold (ENIG). The silver and two-tone finishes are visual studies only.

## Design files

- [JLCEDA Pro](easyeda/Ash-and-Bloom-D2.eprj3) — complete board with both images embedded in the [PCB document](easyeda/pcb/Ash-and-Bloom-D2.epcb2).
- [KiCad](kicad/Ash-and-Bloom-D2.kicad_pro) — editable outline, holes, copper and mask.
- [CAM](cam/) — Gerber and drill layers for checking the board geometry. The color files are generated during export.

## Export both sides in color

1. Download and extract the repository. Open the `.eprj3` project in JLCEDA Pro (4.1.148) with its `pcb/` folder in place.
2. Select **Colorful Silkscreen** in the 3D view. Flip along the long edge to check both sides. The back is already oriented for printing.
3. Run DRC. Under **Export → PCB Fabrication File (Gerber)**, enable [color silkscreen export](https://prodocs.easyeda.com/cn/pcb/other-draw-colorful-silkscreen/). Use the complete ZIP from this export, including FCTS, FCBS, FCBO and FCBM.

For the [standard color process](https://www.jlc.com/portal/server_guide_10417.html), select white solder mask and ENIG. Confirm that factory codes will stay off the artwork and gold rim. Check both sides for alignment and white edges in the factory preview. Use a physical sample to judge color.

## Rights

The [MIT license](LICENSE.md) covers only the author's original PCB engineering and documentation. The illustrations, embedded artwork, renders and game assets are excluded. Ashley, *Silver Palace* and all related character rights belong to their respective owners.
