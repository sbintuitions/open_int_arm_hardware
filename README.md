# OpenIntArm Hardware

![OpenIntArm](images/open_int_arm_v1.png)

This project is a derivative of [OpenArm](https://github.com/enactic/openarm_hardware)
by Enactic, Inc. It adds a custom gripper and a custom pedestal to the OpenArm
v1.1 follower arm.

This project is not affiliated with or endorsed by Enactic, Inc.
Product names used in this repository are trademarks of their respective
owners and are used only to identify the products. This project is not
affiliated with or endorsed by those owners.

## Contents

| Path | Description |
|---|---|
| `step/open_int_arm_v1.stp` | Full assembly in STEP (AP214). Contains the arm, gripper and pedestal as sub-assemblies. |
| `stl/arm/` | STL files of the 3D-printed parts of the arm. Upstream parts, unmodified. |
| `stl/gripper/` | STL files of the 3D-printed parts of the gripper. |
| `stl/pedestal/` | STL files of the 3D-printed parts of the pedestal. |
| `urdf/` | URDF robot description of the full assembly (arms, gripper, pedestal and cameras) with visual and collision meshes. |
| `bom/` | Bills of materials with part thumbnails ([arm](bom/arm_bom.md), [gripper](bom/int_gripper_bom.md), [pedestal](bom/int_pedestal_bom.md)). |
| `manual/` | Assembly manuals ([English](manual/assembly_manual_en.md), [日本語](manual/assembly_manual_ja.md)). |
| `CHANGES.txt` | Record of modifications from the upstream design. |
| `REUSE.toml` | Per-file licensing information. |

### Components

- **Arm** — OpenArm v1.1 follower arm. Upstream parts, unmodified.
- **Gripper** — New design incorporating unmodified and modified upstream parts.
- **Pedestal** — New design, not derived from upstream.

The mounting method between the arm and the base differs from upstream to suit
the custom pedestal. See `CHANGES.txt` for details.

### Wiring

Wiring documentation is not included in this repository. The wiring
documentation of the upstream OpenArm v1.1 can be used as a reference. See the
`Wiring/` directory of the
[OpenArm Hardware 1.1.0 release](https://github.com/enactic/openarm_hardware/releases/tag/1.1.0).

## Bills of materials

Each BOM in `bom/` lists the parts with the following columns:

- `QTY (Left)` and `QTY (Right)` — quantities for the left and right arms.
  `-` means that the part is not used on that side. The pedestal BOM has a
  single `QTY` column.
- `Shape Origin` — `OpenArm v1.1` for unmodified upstream parts,
  `OpenArm v1.1 modified` for modified upstream parts, and `sb intuitions`
  for new designs or parts selected by SB Intuitions Corp.
- `Procurement` — how the part is obtained:
  - `3d-printed`: printed from the STL files in `stl/` (see
    [3D printing](#3d-printing) for the filaments). In the arm BOM, each
    cover is listed as one item consisting of two STL files (`_A` and `_B`).
  - `manufacturing`: machined or sheet-metal part. The `Model Number` is the
    part number on meviy (MISUMI). The geometry is also included in the STEP
    file.
  - `off-the-shelf`: commercially available part. The `Model Number` is the
    manufacturer's part number.

The off-the-shelf parts with `sb intuitions` as `Shape Origin` are modelled in
the STEP file as simplified geometry created by SB Intuitions Corp., not as
data provided by the manufacturers. The camera meshes in `urdf/meshes/camera/`
are also simplified models created by SB Intuitions Corp. Their dimensions are
for reference only.

## 3D printing

SB Intuitions Corp. printed the parts in `stl/` with the following Bambu Lab
filaments:

| Files | Filament |
|---|---|
| `stl/gripper/int_ee_soft_finger.stl` | Bambu Lab TPU 68D (Blue) |
| All other files in `stl/` | Bambu Lab PLA Matte (Charcoal) |

## Contributing

Bug reports and suggestions are welcome on [GitHub Issues](https://github.com/sbintuitions/open_int_arm_hardware/issues).

You are free to create your own derivative of this design under the terms of
the licenses.

## Safety and disclaimer

This design is intended for research and development use. Anyone who builds,
modifies or operates anything based on this design does so at their own risk
and is solely responsible for its safe use.

The design is provided "as is", without warranty of any kind, and the
licensors accept no liability for any damage arising from its use, as set out
in section 6 (Disclaimer and Liability) of the CERN-OHL-S v2.

## Licence

The files in this repository are licensed under one of the following licences:

| Licence | Licence text |
|---|---|
| CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0) | `LICENSE.txt` |
| Apache License 2.0 (Apache-2.0) | `LICENSES/Apache-2.0.txt` |

The licence and copyright holders of each file are as follows:

| Licence | Copyright | Path |
|---|---|---|
| CERN-OHL-S-2.0 | 2025 Enactic, Inc. | `stl/arm/` |
| CERN-OHL-S-2.0 | 2025 Enactic, Inc.<br>2026 SB Intuitions Corp. | `step/`<br>`images/`<br>`bom/arm_bom.md`<br>`bom/int_gripper_bom.md`<br>`bom/thumbnails/arm/`<br>`bom/thumbnails/gripper/`<br>`manual/fig/arm/`<br>`manual/fig/gripper/`<br>`manual/fig/overall/`<br>`urdf/meshes/arm/visual/link0.*`<br>`urdf/meshes/gripper/` |
| CERN-OHL-S-2.0 | 2026 SB Intuitions Corp. | `stl/gripper/`<br>`stl/pedestal/`<br>`bom/int_pedestal_bom.md`<br>`bom/thumbnails/pedestal/`<br>`manual/fig/pedestal/`<br>`urdf/meshes/body/`<br>`README.md`<br>`CHANGES.txt`<br>`.gitattributes` |
| Apache-2.0 | 2025 Enactic, Inc. | `urdf/meshes/arm/` except `visual/link0.*` (copied from [openarm_description](https://github.com/enactic/openarm_description)) |
| Apache-2.0 | 2025 Enactic, Inc.<br>2026 SB Intuitions Corp. | `urdf/open_int_arm_v1.urdf` |
| Apache-2.0 | 2026 SB Intuitions Corp. | `urdf/meshes/camera/`<br>`manual/*.md` |

The authoritative per-file copyright and licensing information is provided in
`REUSE.toml`.

Source location: https://github.com/sbintuitions/open_int_arm_hardware
