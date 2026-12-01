---
title: "Roblox Zone C Omoide Yokocho Area Design Spec"
type: "specification-zone-c-omoideyokocho"
status: "approved"
tags:
- roblox-spatial-design
- zone-c
- omoide-yokocho
- info-board-02
- 3d-object-placement
links:
- "../index.md"
- "../object-deployment-plan.md"
- "./room-spatial-dimension-spec.md"
- "./info-board-featured-spots.md"
- "./info-board-specific-shops.md"
- "./workspace-hierarchy.md"
description: "Zone C の InfoBoard_02_OmoideYokocho 前地区における立体空間レイアウト、案内板立面・平面仕様、および赤提灯プロップ等の3D配置トランスフォーム・動的出現・光源制御演出仕様書"
---

# Roblox Zone C Omoide Yokocho Area Design Spec

本ドキュメントは room-spatial-dimension-spec.md および info-board-featured-spots.md に基づき、Zone C の MainWall に位置する **InfoBoard_02_OmoideYokocho** 前地区の立体空間デザイン、立面・平面レイアウト仕様、ならびに周辺に配置する3D提灯プロップ（赤提灯オブジェクト等）の配置トランスフォームおよび動的出現・光源制御アニメーション仕様を定義する。

## Area Overview & Spatial Concept

InfoBoard_02_OmoideYokocho 前地区は、新宿思い出横丁のノスタルジックな路地・赤提灯カルチャーを体験・視認できる Zone C の主要展示エリアである。
壁面に備え付けられた主要観光案内板（InfoBoard_02）を中心に、案内板前の上方空間（Y = 12.0 studs）に立体的な提灯プロップ（Prop_Lantern_Red_01〜08 3D Model / BasePart）を展開する。
プレイヤーが案内板および提灯エリア周辺へ接近した際、2個1組（ペア）で順次提灯が出現・発光し、全提灯が出揃った段階で歓迎アテンション音（SE_Welcome_Izakaya）が再生される演出を構築し、空間の臨場感を高める設計とする。

## Elevation & Plan Layout Specifications

本エリアの立面および平面の構成・寸法仕様は、アセットとして管理されている以下の SVG 設計図面に準拠する。

### 1. 立面仕様 (Elevation Spec)
- 参照アセット: omoideyokocho-outer-market-elevation-spec.svg (./roblox-world/assets/omoideyokocho-outer-market-elevation-spec.svg)
  ![Roblox Omoide Yokocho Elevation Diagram](../assets/omoideyokocho-outer-market-elevation-spec.svg)
- 主要構造:
  - MainWall: 高さ 30.0 studs / 厚み 2.0 studs / 木目調仕上げ
  - InfoBoard_02_OmoideYokocho:
    - Wall Mount 中心高さ: Y = 7.00 studs
    - Size: 12.0, 9.0, 0.4 studs
    - 表面 Display_Surface (SurfaceGui 1024x768): 左側エリア解説文 / 右側思い出横丁ビジュアル画像
  - Floor Placement Level: Zone C 床面 Top Elevation Y = 0.20 studs （空中提灯プロップ設置基準面: Y = 12.00 studs）

### 2. 平面仕様 (Plan Spec)
- 参照アセット: omoideyokocho-outer-market-plan-spec.svg (./roblox-world/assets/omoideyokocho-outer-market-plan-spec.svg)
  ![Roblox Omoide Yokocho Plan Diagram](../assets/omoideyokocho-outer-market-plan-spec.svg)
- レイアウト軸:
  - InfoBoard_02 配置位置: X = 22.00 studs, Z = 105.00 studs
  - 展示プロップ群展開領域: InfoBoard_02 周辺の上空領域（Y = 12.0 studs）

## 3D Object & Prop Deployment Transform Table

InfoBoard_02 前地区の上方空間（Y = 12.0 studs）に調整・配置された 3D オブジェクト（提灯プロップ群）の座標一覧。
2個1組（ペア）の順次出現シーケンスが組まれている。

### Prop Placement Table

| Prop Name / Object ID | Item Type / Description | Position (X, Y, Z) | Orientation (Rx, Ry, Rz) | Parent Folder / Workspace Hierarchy | Sequential Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Prop_Lantern_Red_01 | Red Lantern / 赤提灯 (ペア1) | (-74.00, 12.00, -30.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_01 | Step 1 (同時) |
| Prop_Lantern_Red_02 | Red Lantern / 赤提灯 (ペア1) | (-68.00, 12.00, -43.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_02 | Step 1 (同時) |
| Prop_Lantern_Red_03 | Red Lantern / 赤提灯 (ペア2) | (-82.00, 12.00, -34.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_03 | Step 2 (同時) |
| Prop_Lantern_Red_04 | Red Lantern / 赤提灯 (ペア2) | (-76.00, 12.00, -46.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_04 | Step 2 (同時) |
| Prop_Lantern_Red_05 | Red Lantern / 赤提灯 (ペア3) | (-89.00, 12.00, -38.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_05 | Step 3 (同時) |
| Prop_Lantern_Red_06 | Red Lantern / 赤提灯 (ペア3) | (-82.00, 12.00, -50.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_06 | Step 3 (同時) |
| Prop_Lantern_Red_07 | Red Lantern / 赤提灯 (ペア4) | (-94.00, 12.00, -41.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_07 | Step 4 (同時) |
| Prop_Lantern_Red_08 | Red Lantern / 赤提灯 (ペア4) | (-87.00, 12.00, -52.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_08 | Step 4 (同時) |

## Dynamic Appearance & Audio System Architecture

本エリアのプロップ出現ギミックは、モバイル環境を含むマルチプレイ時のパフォーマンス最適化およびネットワーク負荷低減のため、クライアント制御（LocalScript）によって構築・実行される。

### 1. 検出およびトリガー制御 (XZ矩形バウンディングボックス・マージン個別調整判定)
- スクリプト配置: StarterPlayer.StarterPlayerScripts 配下に LocalScript（OmoideYokocho_PropController）として配置。
- 対象オブジェクト参照: Workspace.Featured_Sightseeing_Spots_Boards.InfoBoard_02_OmoideYokocho を動的に参照（見つからない場合は警告を出して終了）。
- 感知ロジック (XZ平面の最小・最大境界 + 個別マージン):
  - ログインしている各プレイヤー自身のキャラクター（HumanoidRootPart）の位置（pPos）を RunService.Heartbeat で監視する。
  - 以下の基準ポイント群（targetPoints）から X 座標および Z 座標の最小値・最大値（minX, maxX, minZ, maxZ）を算出する。
    - (-90.93, 7, -52.5) / InfoBoard_02_OmoideYokocho 基準点
    - (-94, 12, -41) / Prop_Lantern_Red_07 基準点
    - (-87, 12, -52) / Prop_Lantern_Red_08 基準点
    - (-74, 12, -30) / Prop_Lantern_Red_01 基準点
    - (-68, 12, -43) / Prop_Lantern_Red_02 基準点
  - 隣接エリアや隣の看板前での誤反応を抑えつつ提灯エリアをカバーするため、X方向マージン（MARGIN_X = 3）および Z方向マージン（MARGIN_Z = 3）を上下左右に加減算し、minX <= pPos.X <= maxX かつ minZ <= pPos.Z <= maxZ の範囲内にあるかを判定する（全18エリアで判定ロジックを比較検証するための実験的実装の一つとして位置づける）。
- トリガー条件: 範囲内（isInArea = true）に入った際、アニメーション中でなければ出現シーケンス（showLanternSequence）を開始し、範囲外（isInArea = false）へ出た場合は全プロップを非表示・消灯状態にリセット（hideAllLanterns）する。

### 2. ポップアップアニメーション & SE再生・光源制御メカニズム
- 初期状態管理:
  - スクリプト起動時に全対象プロップ（Prop_Lantern_Red_01〜08）の初期 Scale または Size と初期 CFrame を originalData に記録する。
  - hideAllLanterns() により、全プロップの BasePart 透明度を Transparency = 1 に設定し、子孫に含まれる Light（PointLight 等）を Enabled = false に消灯したうえで初期スケール・サイズへ戻す。
- 光源（Light）のオン/オフ切り替え:
  - ヘルパー関数 setPropLightEnabled(prop, enabled) により、プロップ配下の子孫（GetDescendants）から IsA("Light") のオブジェクトを走査し、Enabled プロパティを一括で true（点灯）または false（消灯）に切り替える。
- サウンド一括管理:
  - Workspace.AudioAssets フォルダ配下にポップサウンドアセット SE_Pop_Common（SoundId: rbxassetid://100517105966579, Volume: 0.8, RollOffMaxDistance: 50）および歓迎用アセット SE_Welcome_Izakaya を配置して参照する。
- 浮き出るアニメーション演出 (animatePopIn):
  - プロップ出現時に透明度を 0 に戻し、setPropLightEnabled(prop, true) でライトを点灯する。
  - Model の場合は初期位置から下方向へ -1.5 studs オフセットした開始 CFrame（startCF = origCF * CFrame.new(0, -1.5, 0)）および縮小スケール（origScale * 0.2）から、TWEEN_TIME（0.35 秒）をかけて Enum.EasingStyle.Back / Enum.EasingDirection.Out のイージング補間（RunService.Heartbeat）で元のスケール・位置へポップアップさせる。
  - BasePart の場合は下方向へ -5 studs オフセットおよびサイズ 0.2 倍から、TweenService（popTweenInfo: 0.35 秒, Back / Out）で元の Size と CFrame へ補間する。
  - 各ステップのポップアップ開始時に SE_Pop_Common の TimePosition を 0 に戻して再生し、全 4 ステップ完了後に SE_Welcome_Izakaya を再生する。

### 3. 時間差出現シーケンス (ペア2個ずつ順次出現)
プレイヤーの接近に合わせて、以下の 4 ステップ（各ステップ間隔: DELAY_TIME = 0.25 秒）で時間差出現・点灯を行う。

    Step 1: SE_Pop_Common 再生 -> Prop_Lantern_Red_01 & Prop_Lantern_Red_02 ポップアップ出現・点灯 -> 0.25秒待機
    Step 2: SE_Pop_Common 再生 -> Prop_Lantern_Red_03 & Prop_Lantern_Red_04 ポップアップ出現・点灯 -> 0.25秒待機
    Step 3: SE_Pop_Common 再生 -> Prop_Lantern_Red_05 & Prop_Lantern_Red_06 ポップアップ出現・点灯 -> 0.25秒待機
    Step 4: SE_Pop_Common 再生 -> Prop_Lantern_Red_07 & Prop_Lantern_Red_08 ポップアップ出現・点灯 -> SE_Welcome_Izakaya 再生

## Service & Workspace Hierarchy Integration

思い出横丁エリアの全オブジェクト、クライアントスクリプト、およびサウンドアセットは、以下の階層構造に従って整理・格納する。

    Workspace
    ├── Featured_Sightseeing_Spots_Boards
    │   └── InfoBoard_02_OmoideYokocho
    ├── Props
    │   └── OmoideYokocho
    │       ├── Prop_Lantern_Red_01
    │       ├── Prop_Lantern_Red_02
    │       ├── Prop_Lantern_Red_03
    │       ├── Prop_Lantern_Red_04
    │       ├── Prop_Lantern_Red_05
    │       ├── Prop_Lantern_Red_06
    │       ├── Prop_Lantern_Red_07
    │       └── Prop_Lantern_Red_08
    └── AudioAssets
        ├── SE_Pop_Common (Sound)
        └── SE_Welcome_Izakaya (Sound)

    StarterPlayer
    └── StarterPlayerScripts
        └── OmoideYokocho_PropController (LocalScript)

## Related Documentation & Links

- メインインデックス: ../index.md
- 全体オブジェクト配置計画: ../object-deployment-plan.md
- 空間座標・寸法計算仕様書: ./room-spatial-dimension-spec.md
- 主要観光スポット案内板仕様書: ./info-board-featured-spots.md
- ワークスペース階層仕様書: ./workspace-hierarchy.md
