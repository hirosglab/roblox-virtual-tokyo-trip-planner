---
title: "Roblox Zone C Senso-ji Kaminarimon Area Design Spec"
type: "specification-zone-c-sensoji-kaminarimon"
status: "approved"
tags:
- roblox-spatial-design
- zone-c
- sensoji-kaminarimon
- prop-lantern-kaminarimon
- 3d-object-placement
links:
- "../index.md"
- "../object-deployment-plan.md"
- "./room-spatial-dimension-spec.md"
- "./info-board-featured-spots.md"
- "./info-board-specific-shops.md"
- "./workspace-hierarchy.md"
description: "Zone C の浅草寺・雷門地区における立体空間レイアウト、3D提灯プロップ（Prop_Lantern_Kaminarimon）の初期状態・衝突判定仕様および湧き上がりアニメーション・音響演出仕様書"
---

# Roblox Zone C Senso-ji Kaminarimon Area Design Spec

本ドキュメントは room-spatial-dimension-spec.md および info-board-featured-spots.md に基づき、Zone C に位置する浅草寺・雷門地区の立体空間デザイン、提灯プロップ（Prop_Lantern_Kaminarimon）の配置・衝突制御仕様、ならびに RunService.Heartbeat を用いた時間差湧き上がりアニメーションおよび効果音（SE_YO / SE_DEDEN）演出仕様を定義する。

## Area Overview & Spatial Concept

浅草寺・雷門地区は、江戸情緒を象徴する大提灯（Prop_Lantern_Kaminarimon）の視覚的インパクトと和風効果音（SE_YO / SE_DEDEN）の連動を体験できる Zone C の主要展示エリアである。
指定された検知ボックス（中心座標 -76.00, 7.00, 39.00 / サイズ 20.00, 15.00, 25.00 studs）内にプレイヤーが進入した際、非表示・衝突無効状態にあった雷門提灯が下方 6.00 studs から 1.2 秒かけて湧き上がり、エリア滞在継続時に一拍（0.5 秒）おいて SE_DEDEN を再生する。エリア外へ退出した場合は即座に非表示・衝突無効へリセットする。

## Elevation & Plan Layout Specifications

本エリアの空間判定およびプロップ基準座標は、以下のローカルスクリプト定義およびワールド設計仕様に準拠する。

### 1. 立面仕様 (Elevation Spec)
- 主要構造:
  - Prop_Lantern_Kaminarimon (Model / 構成パーツ 3点):
    - Lantern_Kaminarimon (MeshPart): 高さ 9.00 studs / 幅 8.00 studs / 奥行 8.00 studs / 中心 Y = 9.43 studs
    - kanagu_upper (MeshPart): 高さ 1.24 studs / 幅 3.71 studs / 奥行 3.90 studs / 中心 Y = 14.29 studs（提灯上部金具）
    - kanagu_lower (MeshPart): 高さ 1.32 studs / 幅 4.66 studs / 奥行 4.54 studs / 中心 Y = 4.66 studs（提灯下部金具）
    - モデル全体バウンディングボックス: 8.00 × 10.91 × 8.00 studs / モデル Pivot Y = 7.00 studs / Scale = 1.0
    - 全パーツ Anchored = true / 初期状態: Transparency = 1（非表示）・CanCollide = false（スクリプト起動時 hideLantern() により設定）
  - 湧き上がりアニメーション基準:
    - 開始オフセット: 初期 Pivot に対して Y 方向 -6.00 studs (startCF = origCF * CFrame.new(0, -6, 0))
    - 所要時間: 1.2 秒 / イージング: Quad Out（滑らかに減速）
  - 検知エリア Y 範囲: 中心 Y = 7.00 studs / 高さ 15.00 studs (Y = -0.50 〜 14.50 studs)

### 2. 平面仕様 (Plan Spec)
- レイアウト軸:
  - Prop_Lantern_Kaminarimon 配置位置 (Model Pivot): X = -69.00 studs, Y = 7.00 studs, Z = 34.00 studs (Workspace / Props / Senso-ji 配下)
  - 検知ボックス中心座標 (zoneCenter): X = -76.00 studs, Y = 7.00 studs, Z = 39.00 studs
  - 検知ボックスサイズ (zoneSize): X = 20.00 studs, Y = 15.00 studs, Z = 25.00 studs（判定範囲: X = -86.00 〜 -66.00 / Y = -0.50 〜 14.50 / Z = 26.50 〜 51.50 studs）
  - 連動サウンドアセット (Workspace / AudioAssets):
    - SE_YO: 湧き上がり開始時に再生（スクリプト設定 Volume = 0.4）
    - SE_DEDEN: アニメーション完了 1.2 秒 + 0.5 秒後にエリア内滞在時のみ再生（スクリプト設定 Volume = 0.8）
    - エリア退出時: stopSounds() により両SE停止、提灯は非表示・衝突無効へリセット

## 3D Object & Prop Deployment Transform Table

浅草寺・雷門地区に配置される 3D 提灯プロップおよび連動サウンドアセットの一覧。

### Prop Placement Table (Summary)

| Object ID / Name | Item Type / Description | Count | Parent Folder / Workspace Hierarchy | Trigger / Audio Behavior |
| :--- | :--- | :--- | :--- | :--- |
| Prop_Lantern_Kaminarimon | Kaminarimon Lantern / 雷門提灯 (Model 3パーツ / Pivot -69.00, 7.00, 34.00 / BB 8.00x10.91x8.00) | 1個 | Workspace / Props / Senso-ji / Prop_Lantern_Kaminarimon | エリア進入で湧き上がり (1.2秒) / 退出で非表示リセット |
| SE_YO | Japanese Accent SE / 出現前効果音 (Sound) | 1個 | Workspace / AudioAssets / SE_YO (フォールバック Workspace / Props / AudioAssets) | 湧き上がり開始時に再生 (Volume = 0.4) |
| SE_DEDEN | Attention SE / 完了後効果音 (Sound) | 1個 | Workspace / AudioAssets / SE_DEDEN (フォールバック Workspace / Props / AudioAssets) | 1.2秒待機 + 0.5秒後にエリア内なら再生 (Volume = 0.8) |

## Dynamic Appearance & Audio System Architecture

本エリアの提灯出現ギミックは、プレイヤーごとの個別ローカル演出として実行されるクライアント制御（LocalScript: Sensoji_Kaminarimon_PropController）によって構築・実行される。

### 1. 検出およびトリガー制御 (AABB ボックス判定)
- スクリプト配置: StarterPlayer / StarterPlayerScripts 配下に LocalScript (Sensoji_Kaminarimon_PropController) として配置。
- 対象オブジェクト参照:
  - プロップ格納フォルダ: Workspace / Props / Senso-ji (Prop_Lantern_Kaminarimon)
  - サウンド格納フォルダ: Workspace / AudioAssets (見つからない場合は Workspace / Props / AudioAssets を参照)
- 感知ロジック (エリア内判定):
  - RunService.Heartbeat で LocalPlayer.Character.HumanoidRootPart.Position を監視し、zoneCenter (-76.00, 7.00, 39.00) と zoneSize (20.00, 15.00, 25.00) から算出する X・Y・Z 各軸の Min/Max 範囲（X = -86.00 〜 -66.00 / Y = -0.50 〜 14.50 / Z = 26.50 〜 51.50 studs）内にあるかを判定。
  - 新規進入時に isInsideZone = true として triggerSequence() を task.spawn で起動。
  - 退出時に isInsideZone = false および isAnimating = false とし、activeAnimConnection を切断したうえで hideLantern() を実行して非表示・衝突無効へ戻す。

### 2. 湧き上がりアニメーション & SE再生・衝突判定メカニズム
- 初期状態管理:
  - スクリプト起動時の hideLantern() により、初期 Scale/CFrame（Model）または Size/CFrame（BasePart）を記録したうえで Transparency = 1、CanCollide = false、初期 PivotTo/Scale (1.0) へリセット。全パーツ Anchored = true を前提とする。
- サウンド音量設定:
  - SE_YO は Volume = 0.4、SE_DEDEN は Volume = 0.8 に設定し、再生前に TimePosition = 0 へリセット。エリア離脱時は stopSounds() で両 SE を停止。
- 湧き上がりアニメーション演出:
  - playRiseAnimation() 開始時に SE_YO を再生し、setLanternTransparency(lantern, 0) および setLanternCollision(lantern, true) を適用。
  - Model の場合は origCF * CFrame.new(0, -6, 0) から origCF（Pivot X = -69.00, Y = 7.00, Z = 34.00）まで、ANIM_TIME = 1.2 秒・Enum.EasingStyle.Quad・Enum.EasingDirection.Out による補間（Lerp）で湧き上げ表示。
  - 完了後、エリア内に留まっている場合のみ task.wait(ANIM_TIME) と追加の task.wait(0.5) を経て SE_DEDEN を再生。
- 衝突判定タイミングに関する意図的な仕様残置（既知の挙動・設計メモ）:
  - setLanternCollision(lantern, true) を呼ぶタイミングが local startCF = origCF * CFrame.new(0, -6, 0) の位置にある状態のため、提灯が湧き上がる位置にプレイヤーがいた場合、弾き飛ばされる挙動が発生する。
  - 本来ならバグとしてアニメーション終了時に Collision を true にすべきかもしれないが、弾き飛ばされた様子が面白かったため、意図的にそのまま残している。

### 3. 出現・リセットシーケンス
プレイヤーの検知ボックス出入りに応じて、以下のシーケンスを実行する。

  Step 1: エリア進入検知 -> SE_YO 再生 (Volume 0.4) -> Transparency 0 / CanCollide true 化 -> -6.00 studs 位置から 1.2 秒で湧き上がり
  Step 2: 1.2 秒待機 -> エリア内維持を確認 -> 0.5 秒待機 -> SE_DEDEN 再生 (Volume 0.8)
  Step 3: エリア退出検知 -> アニメーション接続切断 -> SE 停止 -> Transparency 1 / CanCollide false / 初期位置へリセット

## Service & Workspace Hierarchy Integration

浅草寺・雷門エリアのオブジェクト、クライアントスクリプト、およびサウンドアセットは、以下の階層構造に従って整理・格納する。

    Workspace
    ├── Props
    │   ├── Senso-ji
    │   │   └── Prop_Lantern_Kaminarimon (Lantern_Kaminarimon, kanagu_upper, kanagu_lower)
    │   └── AudioAssets (Fallback)
    └── AudioAssets
        ├── SE_YO (Sound)
        └── SE_DEDEN (Sound)

    StarterPlayer
    └── StarterPlayerScripts
        └── Sensoji_Kaminarimon_PropController (LocalScript)

## Related Documentation & Links

- メインインデックス: ../index.md
- 全体オブジェクト配置計画: ../object-deployment-plan.md
- 空間座標・寸法計算仕様書: ./room-spatial-dimension-spec.md
- 主要観光スポット案内板仕様書: ./info-board-featured-spots.md
- ワークスペース階層仕様書: ./workspace-hierarchy.md
