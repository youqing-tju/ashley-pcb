# Ashley PCB · Ash & Bloom

An unofficial *Silver Palace* fan art PCB. On **Ash**, Ashley’s detective assistant and Cinderella share one silhouette. **Bloom** holds a memory of *Magic Night*. Turn the board over along its long edge to read the other side.

| ASH · front | BLOOM · back |
| :---: | :---: |
| ![Ash, with the detective assistant below Cinderella](preview/ash.png) | ![Bloom, with Ashley holding white flowers](preview/bloom.png) |

These are 3D renders. D2 has not been prototyped or approved for fabrication by JLCPCB.

## Inspect the design

- Download the repository and extract it. In JLCEDA Pro (source version 4.1.148), open [the local project](easyeda/Ash-and-Bloom-D2.eprj3) with its adjacent `pcb/` directory intact. The [PCB document](easyeda/pcb/Ash-and-Bloom-D2.epcb2) embeds both print images. Select **Colorful Silkscreen** in the 3D view and check both faces. The back is already oriented for printing.
- Open [the KiCad project](kicad/Ash-and-Bloom-D2.kicad_pro) to edit the outline, holes, copper and mask. The full-color images live in the JLCEDA source.
- Load [the CAM layers](cam/) together in a Gerber viewer. GKO defines the outline, GTL/GBL the copper, GTS/GBS the mask openings and DRL the plated holes. FCBM carries three print registration marks. Only the four holes in DRL are drilled.

## Rebuild the color export

Use 60 × 90 mm, R3 corners, 1.6 mm two-layer FR-4, 1 oz copper, four 3 mm plated holes, white solder mask and ENIG. The dark field is printed. The exposed copper provides the metallic details. This board is decorative.

Run DRC, then export a fresh Gerber package with double-sided full-color printing enabled in JLCEDA Pro. Keep FCTS (front), FCBS (back), FCBO (outline) and FCBM (marks) together with the matching Gerbers and drill data. The three proprietary binary color files are omitted here. The conventional GTO/GBO layers are intentionally empty. **The CAM directory alone cannot reproduce the color artwork.**

Before fabrication, review both faces in the factory preview. Check print registration at the holes and gold lines, edge bleed, white borders, and whether registration marks or an order number would land on exposed gold. Confirm the finish and tolerances with the fabricator.

## Rights

The [MIT license](LICENSE.md) covers only the author's original PCB engineering and documentation. The illustrations, embedded artwork, renders and game assets are excluded. Ashley, *Silver Palace* and all related character rights belong to their respective owners. No official affiliation or endorsement is implied.
