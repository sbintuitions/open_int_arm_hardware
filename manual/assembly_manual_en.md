# Assembly Manual

This manual describes how to assemble OpenIntArm.
For wiring, see the documentation in the `Wiring/` directory of the [OpenArm Hardware 1.1.0 release](https://github.com/enactic/openarm_hardware/releases/tag/1.1.0).

- [Arm Assembly](#arm-assembly)
- [Pedestal Assembly](#pedestal-assembly)
- [Gripper Assembly](#gripper-assembly)
- [Final Assembly](#final-assembly)

## Arm Assembly

Assemble the arm (OpenArm v1.1 follower arm) basically by following the [OpenArm documentation](https://docs.openarm.dev/).

> [!NOTE]
> The mounting position of `J1_B_2` differs from OpenArm. Mount it at the position for the left arm (Left) or the right arm (Right) as shown in the figure below.

<img src="fig/arm/fig01.png" width="700">

## Pedestal Assembly

See [`int_pedestal_bom.md`](../bom/int_pedestal_bom.md) for the required parts.

> [!NOTE]
> Unless otherwise noted, `HNTP5-5` nuts are assumed to be inserted into the frame slots when connecting aluminum frames to other parts.

### Steps

1. Attach two `HBLFSN5` to an `HFS5-2020-122` using 1 `M5x10` bolt each. Make 2 of these assemblies.

   <img src="fig/pedestal/fig01.png" width="600">

2. Attach four `HBLFSN5` to an `HFS5-2060-122` using 1 `M5x10` bolt each.

   <img src="fig/pedestal/fig02.png" width="600">

3. Attach the assemblies from Step 1 to both ends of an `HFS5-2040-1200`, and the assembly from Step 2 to its center, using 4 `M5x10` bolts.

   <img src="fig/pedestal/fig03a.png" width="600">

   <img src="fig/pedestal/fig03b.png" width="600">

4. Attach `HFS5-404020-1200` to the assembly from Step 3 using 4 `M5x10` bolts.

   <img src="fig/pedestal/fig04.png" width="600">

5. Attach `HBLFSDW5` and `int_arm_mount` to an `HFS5-4060-256` using 20 `M5x10` bolts.
   Align the end faces of `int_arm_mount` and `HFS5-4060-256`. Make 2 of these assemblies.

   <img src="fig/pedestal/fig05.png" width="600">

6. Attach the assemblies from Step 5 to the assembly from Step 4 using 32 `M5x10` bolts.
   Align the rear face of `HFS5-4060-256` with the face of `HFS5-404020-1200`.

   <img src="fig/pedestal/fig06a.png" width="600">

   <img src="fig/pedestal/fig06b.png" width="600">

7. Attach `HBLFSSW5` to an `HFS5-2020-488` using 4 `M5x10` bolts.
   Make sure the orientation of `HBLFSSW5` matches the figure.

   <img src="fig/pedestal/fig07.png" width="200">

8. Attach the assembly from Step 7 to the assembly from Step 6 using 4 `M5x10` bolts.
   As shown in the figure, make sure the rearmost bolt is fastened into `HFS5-404020-1200`.

   <img src="fig/pedestal/fig08.png" width="600">

9. Attach `int_distribution_board_mount`, which holds the left arm's power distribution board, using 2 `M5x6` bolts as shown in the figure.
   Attach the one for the right arm in the same way.

   <img src="fig/pedestal/fig09.png" width="600">

10. Attach `Gemini 335L` to `int_camera_mount` using 2 `M4x8` bolts as shown in the figure.

    <img src="fig/pedestal/fig10.png" width="600">

11. Attach the assembly from Step 10 using 3 `M5x10` bolts as shown in the figure.
    Push it in until the top part of `int_camera_mount` contacts the top face of `HFS5-2020-488`, then tighten the bolts.

    <img src="fig/pedestal/fig11.png" width="600">

12. Attach the `MC04-3L` toggle clamps to `HFS5-404020-1200` using 2 `M5x8` bolts each.
    Add `MC8-45` and adjust the length so that the left and right toggle clamps together secure the pedestal to the desk at 4 points.

    <img src="fig/pedestal/fig12.png" width="600">

> [!NOTE]
> This completes the **Pedestal Assembly**.

<img src="fig/pedestal/fig13.png" width="700">

## Gripper Assembly

See [`int_gripper_bom.md`](../bom/int_gripper_bom.md) for the required parts. Quantities are listed separately for the left and right arms.

> [!NOTE]
> See also the [OpenArm v1.0 Gripper Sub-Assembly guide](https://docs.openarm.dev/1.0/hardware/assembly-guide/gripper-sub-assembly) as needed.

### Steps

1. Attach `int_ee_base_plate_2` to the `J8` motor using 4 `M3x6` bolts.
   Ensure that the flanges of `int_ee_base_plate_2` are aligned with the two Power+CAN ports of `J8`.

   <img src="fig/gripper/fig01.png" width="600">

2. Carefully press two `MR126ZZ` bearings into each of the two `swivel_link` parts.
   Inserting a bearing at an angle can damage the bore.

   <img src="fig/gripper/fig02.png" width="400">

3. Attach `int_ee_cameramount` to the `J8` assembled in Step 1 using 2 `M3x6` ultra-low head socket cap screws (`CBSTBR3-6`).

   <img src="fig/gripper/fig03.png" width="600">

4. Attach the two `int_ee_rail_block_2` parts to `int_ee_base_plate_2` using 2 `M3x6` bolts each.

   |  |  |
   |:--:|:--:|
   | <img src="fig/gripper/fig04a.png" width="400"> | <img src="fig/gripper/fig04b.png" width="400"> |

5. Attach `swivel_rotor` to the rotor of `J8` using 4 `M3x8` bolts.

   <img src="fig/gripper/fig05.png" width="600">

6. Attach the `SSEBLZ10-80` slide guides to the two `int_ee_rail_block_2` parts using 2 `M3x5` bolts each.

   <img src="fig/gripper/fig06.png" width="600">

7. Attach the two `int_ee_rod_rail_connector` parts to the carriage blocks of the `SSEBLZ10-80` slide guides using 4 `M3x6` low small head cap screws (`KBBS3-6`) each.

   <img src="fig/gripper/fig07.png" width="600">

8. Attach the two `swivel_link` parts to `swivel_rotor` using `DBSY4-5-4` low head stepped screws.
   Make sure the exposed (open) side of each bearing faces `swivel_rotor`. If the orientation is wrong, the linkage will not move smoothly.

   <img src="fig/gripper/fig08.png" width="600">

9. Connect the two `swivel_link` parts to `int_ee_rod_rail_connector` using `DBSY4-5-4` low head stepped screws.

   |  |  |
   |:--:|:--:|
   | <img src="fig/gripper/fig09a.png" width="400"> | <img src="fig/gripper/fig09b.png" width="400"> |

10. Attach the two `int_ee_finger_mount` parts to `int_ee_rod_rail_connector` using 4 `M3x8` bolts each.

    <img src="fig/gripper/fig10.png" width="600">

11. Attach the two `int_ee_soft_finger` parts to `int_ee_rod_rail_connector` using 3 `M3x30` bolts and 3 `M3` nuts each.
    Be careful not to overtighten the bolts and nuts.

    <img src="fig/gripper/fig11.png" width="600">

12. Attach `realsense_d405` to `int_ee_cameramount` using 2 `M3x12` bolts.

    <img src="fig/gripper/fig12.png" width="600">

13. Mount the subassembly made of `J8_A_2` and `J8_B_2` to the rear face of the `J8` motor using 4 `M3x8` bolts.

    <img src="fig/gripper/fig13.png" width="600">

> [!NOTE]
> This completes the **Gripper Assembly**.

<img src="fig/gripper/fig14.png" width="700">

## Final Assembly

### Steps

1. Attach `J8_A_2` of the gripper to the `J7` motor of the arm using 6 `M3x15` bolts.
   Do this for each of the left and right arms.

   <img src="fig/overall/fig01.png" width="600">

2. Attach the left and right arms to `int_arm_mount` of the pedestal using 4 `M6x12` bolts each. Make sure that `J1_B_2` (the physical lock for `J1`) is in the correct position on each of the left and right arms (red boxes in the figure below).

   <img src="fig/overall/fig02.png" width="600">

   <img src="fig/overall/fig02b.png" width="600">

> [!NOTE]
> This completes the **Final Assembly**.

<img src="fig/overall/fig03.png" width="700">
