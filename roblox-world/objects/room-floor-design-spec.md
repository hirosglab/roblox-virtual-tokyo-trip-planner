---
title: "Roblox Room Floor Design Spec"
type: "specification"
status: "approved"
tags:
  - roblox-architecture
  - spatial-design
  - floor-design
  - level-design
links:
  - "./room-layout-design.md"
  - "./room-spatial-dimension-spec.md"
  - "./objects/info-board-featured-spots.md"
  - "./objects/info-board-specific-shops.md"
  - "./objects/workspace-hierarchy.md"
description: "Robloxワールド空間における3つの階層シリンダー床パーツの立体構造、寸法、材質、および色設定（ゾーン機能および案内板視認性最適化、ZONE A中央プラットフォームへの東京23区色分け白地図ImageLabel実装）の設計書"
---

# Roblox Room Floor Hardware & Spatial Design Spec

本ドキュメントは room-layout-design.md および room-spatial-dimension-spec.md に基づき、空間のベースとなる同心円状シリンダー床(ZONE A, ZONE B, ZONE C)の3Dパーツ構成、寸法、材質、およびカラーリング仕様を定義する。さらに、最上層 ZONE A の中央プラットフォーム上面には、指定された配色ルール(新宿区・渋谷区の緑系、千代田区・港区・中央区・台東区・墨田区の暖色系、海の青色、および黒い境界線を持つ白地図)を反映したテクスチャ画像をUI Corner・UI Stroke付きの ImageLabel として実装する。

## Floor 3D Part Hierarchy & Spatial Stacking Logic

床面は3つの円柱パーツ(Cylinder)を垂直方向に重ね合わせるステップ構造(段階的プラットフォーム)として構築する。中央の ZONE A は厚みを持つ中央プラットフォームとして機能し、最下層の ZONE C は空間全体の基盤として機能する。ZONE A の上面には東京23区の指定色分け白地図を表示する ImageLabel を配置する。

    Workspace
    └── Floors
        │
        ├── ZoneC_Base_Floor (Part / Cylinder)      --> Size: 0.2, 230.0, 230.0
        │                                             (最下層・外周メイン展示層)
        │
        ├── ZoneB_Middle_Floor (Part / Cylinder)    --> Size: 0.4, 130.0, 130.0
        │                                             (中間層・交流・ホテルボード層)
        │
        └── ZoneA_Base_Floor (Part / Cylinder)       --> Size: 2.0, 50.0, 50.0
             │                                        (最上層・中央プラットフォーム)
             └─ SurfaceGui_TokyoMap (note: instance name has a trailing space) --> Face: Right, CanvasSize: 1024 x 1024
                 └─ ImageLabel_TokyoMap            --> Size: Scale (1.0, 1.0) filling the 1024 x 1024 canvas, Circle Mask via UICorner & UIStroke

    Workspace
    └── SpawnLocation                               --> Size: 12.0, 1.0, 12.0
                                                     (ワークスペース直下に可視配置 / Transparency = 0)

> **高さ設定(Stacking)**:
> 3つの床パーツはいずれも中心 Position (0.00, 0.00, 0.00) に配置され、厚みの違いにより中心に向かってステージ状に一段高くなる立体感を生み出す。
> 床面の高位差(ZONE C: Top Y = 0.10, ZONE B: Top Y = 0.20, ZONE A: Top Y = 1.00)により、中心に向かって段差が形成される。
> なお、SpawnLocation は ZONE A 内部に内包されておらず、Workspace 直下に可視状態で配置されている(設計意図との差異に関する改修履歴は本ドキュメントの対象外)。

---

## Color & Material Setup

各ゾーンの床面は、展示オブジェクト(案内板・店舗ボード)の視認性を損なわず、かつ空間全体のテーマに馴染む色・材質を設定する。

### Hardware Floor Parts Specifications

| Zone Object | Material | Color (RGB) | BrickColor Name | Design Rationale & Visual Effect |
| :--- | :--- | :--- | :--- | :--- |
| **ZoneA_Base_Floor (中央)** | `Wood` | `[0, 0, 0]` | Really black | 中央プラットフォームの基調となる黒基調のウッドマテリアル。上面に配置される「東京23区地図」のカラーリングとラインを引き立てるダークベース。 |
| **ZoneB_Middle_Floor (中間)** | `Wood` | `[188, 155, 93]` | Cork | 中間の繋ぎとなる落ち着いたコルク色のウッドマテリアル。ZONE A と ZONE C の段差・境目をクリアに視認させる。 |
| **ZoneC_Base_Floor (最下層)** | `SmoothPlastic` | `[0, 20, 26]` | Really black (dark tone) | 上部に配置される案内板・店舗ボードのビジュアルおよび文字・発光パーツが最も際立つ超低明度のダークスレートトーン。 |

> **ZONE C におけるオブジェクト視認性補足**:
> ZONE C の床面を極めて明度の低い [0, 20, 26] に設定することで、空中に浮遊する店舗ボードのネオンリングや鮮やかな赤背景カテゴリバッジとの間に強力なコントラストを生み出し、プレイヤー視点での視認性を極大化させる。

---

## Dimensional Data & Transform Summary

| Zone Name | Shape | Radius (R) | Diameter (D) | Size (X, Y, Z) | Position (X, Y, Z) | Orientation (Rx, Ry, Rz) | Top Elevation (Y) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ZoneA_Base_Floor** | Cylinder | `25.0 studs` | `50.0 studs` | `2.0, 50.0, 50.0` | `(0.00, 0.00, 0.00)` | `(0, -174, 90)` | `Y = 1.00` |
| **ZoneB_Middle_Floor** | Cylinder | `65.0 studs` | `130.0 studs` | `0.4, 130.0, 130.0` | `(0.00, 0.00, 0.00)` | `(0, 0, 90)` | `Y = 0.20` |
| **ZoneC_Base_Floor** | Cylinder | `115.0 studs` | `230.0 studs` | `0.2, 230.0, 230.0` | `(0.00, 0.00, 0.00)` | `(0, -12, 90)` | `Y = 0.10` |
---

## Tokyo 23-Ward Map SurfaceGui & ImageLabel Spec (ZoneA Top Surface)

ZONE A 中央プラットフォームの上面（Top面）には、指定された色分け条件を満たす東京23区の白地図を表示する SurfaceGui を配置する。

### 🎨 地図の色分けおよびデザイン仕様
- **ベースカラー**: ソリッドホワイト（`Solid White`）を背景色とし、色分けのない地区はすべて白地とする。
- **境界線**: 色分けのない地区の境界線はすべて明確な黒い実線（`Solid Black Lines`）で構成する。
- **海域**: 東京湾および水域エリアはソリッドな青色（`Solid Blue Color`）で塗り分ける。
- **緑系グループ（新宿区・渋谷区）**:
  - 新宿区: 濃いディープグリーン（`Darker, deeper green`）
  - 渋谷区: 薄めのライトグリーン（`Lighter green`）
- **暖色系グループ（千代田区・港区・中央区・台東区・墨田区）**:
  - 千代田区: 最も濃い最も際立つ赤・暖色（`Darkest, most prominent red/warm tone`）
  - 港区・中央区・台東区・墨田区: 綺麗に階調分けされたオレンジ・コーラル等の暖色系グラデーション
- **不要要素の排除**: 文字、ラベル、キャラクター、ウォーターマークは一切含まないフラットな2Dグラフィックデザインとする[cite: 1]。

### 📐 SurfaceGui & ImageLabel 構成詳細
- **SurfaceGui_TokyoMap**:
  - `Face`: `Top`
  - `SizingMode`: `FixedSize`
  - `CanvasSize`: `1024 x 1024`
- **ImageLabel_TokyoMap**:
  - `Size`: `{1.0, 0}, {1.0, 0}` (512 x 512 px)
  - `Position`: `{0, 0}, {0, 0}` (Centered)
  - `BackgroundTransparency`: `1`
  - `ScaleType`: `Fit`
  - **Child Components**:
    - `UICorner`: `CornerRadius = {1, 0}` (正円形マスクを適用し、円柱の天面に美しくフィットさせる)
    - `UIStroke`: `Thickness = 3`, `Color = [30, 30, 30]`, `ApplyStrokeMode = Border` (円形の輪郭を引き締める黒のストローク)

---

## Spatial Visual Layout (Floor Layer Profile)

    ===================================================================================
    [ZONE C: Base Floor (R=115, Y_top=0.2) - Deep Dark Slate [18, 20, 26]]
    - 上部配置: Featured Spots 案内板 (外壁沿い) & 浮遊 Specific Shop Boards
    ---------------------------------------------------------------------------------
        [ZONE B: Middle Floor (R=65, Y_top=0.4) - Charcoal Gray [45, 48, 55]]
        - 上部配置: Hotel Boards, 交流チャットBOX, ランドマークゲート
        -----------------------------------------------------------------
            [ZONE A: Center Platform (R=25, Y_top=2.0) - Light Gray [220, 222, 225]]
            - 内部: Embedded SpawnLocation (非可視化・隠蔽)
            - 上面: 東京23区色分け白地図 ImageLabel (UICorner/UIStroke付円形投影)
    ===================================================================================
