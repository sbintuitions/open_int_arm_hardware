# 組み立て手順書

本書では、OpenIntArm の組み立て方を説明します。
配線については、[OpenArm Hardware 1.1.0 release](https://github.com/enactic/openarm_hardware/releases/tag/1.1.0) の `Wiring/` ディレクトリにある資料を参照してください。

- [アームの組み立て方](#アームの組み立て方)
- [台座の組み立て方](#台座の組み立て方)
- [グリッパーの組み立て方](#グリッパーの組み立て方)
- [全体の組み立て方](#全体の組み立て方)

## アームの組み立て方

アーム（OpenArm v1.1 follower arm）は、基本的に [OpenArm documentation](https://docs.openarm.dev/) の手順に従って組み立ててください。

> [!NOTE]
> `J1_B_2` の取り付け位置が OpenArm と異なります。下図のように、左腕用（Left）と右腕用（Right）それぞれの位置に取り付けてください。

<img src="fig/arm/fig01.png" width="700">

## 台座の組み立て方

必要な部品は [`int_pedestal_bom.md`](../bom/int_pedestal_bom.md) を参照してください。

> [!NOTE]
> 以下、特に断りのない限り、アルミフレームとその他部品の接続時には、`HNTP5-5` が溝に挿入されているものとします。

### 手順

1. `HFS5-2020-122` に 2 つの `HBLFSN5` を `M5x10` ボルト 1 本ずつで取り付けます。これを 2 セット用意します。

   <img src="fig/pedestal/fig01.png" width="600">

2. `HFS5-2060-122` に 4 つの `HBLFSN5` を `M5x10` ボルト 1 本ずつで取り付けます。

   <img src="fig/pedestal/fig02.png" width="600">

3. `HFS5-2040-1200` の両端に手順 1 で組んだものを、中央に手順 2 で組んだものを `M5x10` ボルト 4 本で取り付けます。

   <img src="fig/pedestal/fig03a.png" width="600">

   <img src="fig/pedestal/fig03b.png" width="600">

4. 手順 3 で組んだものに `HFS5-404020-1200` を `M5x10` ボルト 4 本で取り付けます。

   <img src="fig/pedestal/fig04.png" width="600">

5. `HFS5-4060-256` に `HBLFSDW5` と `int_arm_mount` を `M5x10` ボルト 20 本で取り付けます。
   `int_arm_mount` と `HFS5-4060-256` の端面が揃うように取り付けます。これを 2 セット用意します。

   <img src="fig/pedestal/fig05.png" width="600">

6. 手順 4 で組んだものに手順 5 で組んだものを `M5x10` ボルト 32 本で取り付けます。
   `HFS5-4060-256` の後端の面と、`HFS5-404020-1200` の面が揃うように取り付けます。

   <img src="fig/pedestal/fig06a.png" width="600">

   <img src="fig/pedestal/fig06b.png" width="600">

7. `HFS5-2020-488` に `HBLFSSW5` を `M5x10` ボルト 4 本で取り付けます。
   `HBLFSSW5` の取り付け向きが図と一致するように注意してください。

   <img src="fig/pedestal/fig07.png" width="200">

8. 手順 6 で組んだものに手順 7 で組んだものを `M5x10` ボルト 4 本で取り付けます。
   図のように、最も後ろ側のねじが `HFS5-404020-1200` で止まるように注意してください。

   <img src="fig/pedestal/fig08.png" width="600">

9. 左腕用の分電基板を固定するための `int_distribution_board_mount` を、図のように `M5x6` ボルト 2 本で取り付けます。
   右腕用についても同様に取り付けます。

   <img src="fig/pedestal/fig09.png" width="600">

10. `Gemini 335L` と `int_camera_mount` を、図のように `M4x8` ボルト 2 本で取り付けます。

    <img src="fig/pedestal/fig10.png" width="600">

11. 手順 10 で組んだものを、図のように `M5x10` ボルト 3 本で取り付けます。
    `int_camera_mount` の天井部と `HFS5-2020-488` の上面が接するように押し込んでからねじ止めします。

    <img src="fig/pedestal/fig11.png" width="600">

12. `MC04-3L` を `HFS5-404020-1200` に `M5x8` ボルト 2 本ずつで取り付けます。
    `MC8-45` を追加し、左右のトグルクランプ合わせて 4 点で机に固定できるよう長さを調整します。

    <img src="fig/pedestal/fig12.png" width="600">

> [!NOTE]
> これで **台座の組み立て** は完了です。

<img src="fig/pedestal/fig13.png" width="700">

## グリッパーの組み立て方

必要な部品は [`int_gripper_bom.md`](../bom/int_gripper_bom.md) を参照してください。個数は左腕用と右腕用で分けて記載しています。

> [!NOTE]
> 必要に応じて [OpenArm v1.0 のエンドエフェクターの組み立て方](https://docs.openarm.dev/1.0/hardware/assembly-guide/gripper-sub-assembly) も参照してください。

### 手順

1. `int_ee_base_plate_2` を `J8` モーターに `M3x6` ボルト 4 本で取り付けます。
   `int_ee_base_plate_2` のフランジが `J8` の Power+CAN ポート 2 つに揃っていることを確認します。

   <img src="fig/gripper/fig01.png" width="600">

2. ベアリング `MR126ZZ` を 2 つの `swivel_link` に 2 個ずつゆっくり圧入します。
   ベアリングを斜めに入れると穴を傷めるので注意してください。

   <img src="fig/gripper/fig02.png" width="400">

3. `int_ee_cameramount` を手順 1 で組んだ `J8` に極低頭ボルト `M3x6`（`CBSTBR3-6`）2 本で固定します。

   <img src="fig/gripper/fig03.png" width="600">

4. 2 つの `int_ee_rail_block_2` を `int_ee_base_plate_2` に `M3x6` ボルト 2 本ずつで取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="fig/gripper/fig04a.png" width="400"> | <img src="fig/gripper/fig04b.png" width="400"> |

5. `swivel_rotor` を `J8` のローターに `M3x8` ボルト 4 本で固定します。

   <img src="fig/gripper/fig05.png" width="600">

6. スライダー `SSEBLZ10-80` を 2 つの `int_ee_rail_block_2` に `M3x5` ボルト 2 本ずつで固定します。

   <img src="fig/gripper/fig06.png" width="600">

7. 2 つの `int_ee_rod_rail_connector` をスライダー `SSEBLZ10-80` のブロックに小頭低頭ボルト `M3x6`（`KBBS3-6`）4 本ずつで固定します。

   <img src="fig/gripper/fig07.png" width="600">

8. 2 つの `swivel_link` を `swivel_rotor` に段付きボルト `DBSY4-5-4` で取り付けます。
   ベアリングの露出している側（開いている側）が `swivel_rotor` 側を向くようにします。向きを誤るとリンクがスムーズに動きません。

   <img src="fig/gripper/fig08.png" width="600">

9. 2 つの `swivel_link` を `int_ee_rod_rail_connector` に段付きボルト `DBSY4-5-4` で接続します。

   |  |  |
   |:--:|:--:|
   | <img src="fig/gripper/fig09a.png" width="400"> | <img src="fig/gripper/fig09b.png" width="400"> |

10. 2 つの `int_ee_finger_mount` を `int_ee_rod_rail_connector` に `M3x8` ボルト 4 本ずつで固定します。

    <img src="fig/gripper/fig10.png" width="600">

11. 2 つの `int_ee_soft_finger` を `int_ee_rod_rail_connector` に `M3x30` ボルトと `M3` ナット 3 組ずつで固定します。
    ボルトとナットを締め付けすぎないように注意してください。

    <img src="fig/gripper/fig11.png" width="600">

12. `realsense_d405` を `int_ee_cameramount` に `M3x12` ボルト 2 本で固定します。

    <img src="fig/gripper/fig12.png" width="600">

13. `J8_A_2` と `J8_B_2` を組み合わせたサブアセンブリを `J8` モーターの背面に `M3x8` ボルト 4 本で取り付けます。

    <img src="fig/gripper/fig13.png" width="600">

> [!NOTE]
> これで **グリッパーの組み立て** は完了です。

<img src="fig/gripper/fig14.png" width="700">

## 全体の組み立て方

### 手順

1. グリッパーの `J8_A_2` を、アームの `J7` モーターに `M3x15` ボルト 6 本で取り付けます。
   左右のアームそれぞれについて行います。

   <img src="fig/overall/fig01.png" width="600">

2. 左右のアームを、台座の `int_arm_mount` に `M6x12` ボルト 4 本ずつで取り付けます。このとき、`J1_B_2`（`J1` の物理ロック）の位置が左右で正しいことを確認してください（下図赤枠）。

   <img src="fig/overall/fig02.png" width="600">

   <img src="fig/overall/fig02b.png" width="600">

> [!NOTE]
> これで **全体の組み立て** は完了です。

<img src="fig/overall/fig03.png" width="700">
