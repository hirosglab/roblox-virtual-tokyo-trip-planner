---
title: "Roblox Zone C Omotesando Area Design Spec"
type: "specification-zone-c-omotesando"
status: "draft"
tags:
- roblox-spatial-design
- zone-c
- omotesando
- prop-shopping-bag
- 3d-object-placement
links:
- "../index.md"
- "../object-deployment-plan.md"
- "./room-spatial-dimension-spec.md"
- "./info-board-featured-spots.md"
- "./info-board-specific-shops.md"
- "./workspace-hierarchy.md"
description: "Spatial layout and client-side rotation gimmick specification for the Omotesando shopping area in Zone C, covering InfoBoard_06_OmotesandoAvenue and Prop_Shopping_Bag_03 / Prop_Shopping_Bag_04"
---

## Roblox Zone C Omotesando Area Design Spec

Based on room-spatial-dimension-spec.md and info-board-featured-spots.md, this document defines the 3D spatial design, prop references, and client-side rotation gimmick for the Omotesando shopping area in Zone C as implemented by Omotesando_PropController.

## Area Overview & Spatial Concept

The Omotesando area in Zone C is a shopping showcase zone where visitors can immediately recognize the retail focus through two rotating shopping bags (Prop_Shopping_Bag_03 and Prop_Shopping_Bag_04) paired with InfoBoard_06_OmotesandoAvenue.
When the local player approaches within 40 studs of InfoBoard_06_OmotesandoAvenue and stands in front of it (or within 15 studs regardless of angle), both shopping bags continuously rotate around their Y axis at 45 degrees per second. Leaving the detection range or angle immediately resets both bags to their initial recorded transforms.

## Elevation & Plan Layout Specifications

Spatial detection and prop reference definitions for this area follow the Omotesando_PropController LocalScript and info-board-featured-spots.md specifications below. Coordinates not present in the script are marked as TBD pending world placement verification.

### 1. Elevation Spec

- **Key Structures**:
  * **MainWall_01**: Height `30.0 studs` (Y = 0.0–30.0) / Thickness `2.0 studs` / Length `76.0 studs` / Wood-grain finish (Material: Wood) — wall runs along the X axis at Z = -107.0 (center X = 0.0, rotY 90°), forming the south perimeter of the Omotesando introduction area
  * **InfoBoard_06_OmotesandoAvenue**:
    * Wall Mount center height: `Y = 7.50 studs` (physical board assembly / Border center at 24.31, 7.50, -103.75; Model Pivot at 22.00, 7.00, -105.00) — the board is free-standing in front of MainWall_01 at approx. 23.5 studs from the wall (not flush wall-mounted), spanning Y = 3.00–12.00
    * Size: `12.0, 9.0, 0.4 studs` (outer Border part; inner structure: Frame `10.0 × 8.0 × 0.3`, Display_Surface `9.0 × 7.0 × 0.1`)
    * Orientation: Y-rotation `-2.00°` (board pivot orientation is read dynamically at runtime via board:GetPivot() in Omotesando_PropController)
    * Front `Display_Surface` (`SurfaceGui 1024x768`): Left area description text (Left_Frame) / Right autumn Harajuku Omotesando visual illustration (Right_Frame, 512x768)
  * **Floor Placement Level**: Zone C floor Top Elevation `Y = 0.10 studs` (ZoneC_Base_Floor: cylinder, thickness 0.2 studs, center at Y = 0.0) — the Omotesando_PropController distance check projects onto the horizontal XZ plane, ignoring Y-axis elevation differences
  * **Prop Placement Reference Planes**: Shopping bag pivot plane `Y = 10.00 studs` (Prop_Shopping_Bag_03 pivot: 30.00, 10.00, -96.00 / Prop_Shopping_Bag_04 pivot: 30.00, 10.00, -99.00; each bounding box `2.50 × 3.63 × 1.00 studs`) — initial Model pivots are recorded at script startup and restored when the player leaves the trigger zone; rotation via CFrame.Angles(0, math.rad(ROTATION_SPEED × dt), 0) does not change the vertical offset

### 2. Plan Spec

- **Layout Axes**:
  - Omotesando Avenue Introduction Area Outer Boundary: MainWall_01 lateral length 76.0 studs (wall runs along the X axis at Z = -107.0, center X = 0.0, rotY 90°), divided into 3 sections on the plan → approx. 25.33 studs per section (design-plan zoning of the introduction area perimeter)
  - InfoBoard_06_OmotesandoAvenue Horizontal Size: 12.0 studs (outer Border width), free-standing in front of MainWall_01 (facing −Z + approx. 2° tilt, Y-rotation -2°; board center X = 24.31, Z = -103.75; Model Pivot at X = 22.00, Z = -105.00; approx. 23.5 studs from the wall face)
  - Prop Deployment Zone: two shopping bags in the open area in front of InfoBoard_06, toward the map center (Props / Omotesando folder)
    - Prop_Shopping_Bag_03: pivot at X = 30.00, Z = -96.00 (bounding box footprint 2.50 × 1.00 studs)
    - Prop_Shopping_Bag_04: pivot at X = 30.00, Z = -99.00 (bounding box footprint 2.50 × 1.00 studs)
    - Bags are aligned in a Z-column at X = 30.00, spaced 3.0 studs apart in Z
  - Prop Detection Zone (Omotesando_PropController): radial and frontal cone check around InfoBoard_06_OmotesandoAvenue (TRIGGER_DISTANCE = 40 studs; close-range override ≤ 15 studs ignores angle; frontal dot product > 0.9, approx. 25-degree half-angle on the XZ plane, using -boardPivot.LookVector projected onto XZ as the board forward direction) — bags rotate around local Y axis at ROTATION_SPEED = 45°/s while the player is inside the zone and reset to initial orientation on exit
  - Prop Deployment Zone elevation (cross-reference to Elevation Spec): both bags at pivot plane Y = 10.00 studs; rotation via CFrame.Angles(0, math.rad(ROTATION_SPEED × dt), 0) does not change vertical offset

## 3D Object & Prop Deployment Transform Table

List of 3D shopping bag props and reference board linked in Omotesando_PropController.

### Prop Placement Table (Summary)

| Object ID / Name | Item Type / Description | Count | Parent Folder / Workspace Hierarchy | Trigger / Rotation Behavior |
| :--- | :--- | :--- | :--- | :--- |
| InfoBoard_06_OmotesandoAvenue | Featured Sightseeing Spot Info Board (Model / Pivot 22.00, 7.00, -105.00) | 1 | Workspace / Featured_Sightseeing_Spots_Boards / InfoBoard_06_OmotesandoAvenue | Serves as distance and frontal-cone anchor for bag rotation |
| Prop_Shopping_Bag_03 | Shopping Bag Prop (Model / Pivot 30.00, 10.00, -96.00) | 1 | Workspace / Props / Omotesando / Prop_Shopping_Bag_03 | Spins at 45 deg/s while in front / Resets to initial CFrame on exit |
| Prop_Shopping_Bag_04 | Shopping Bag Prop (Model / Pivot 30.00, 10.00, -99.00) | 1 | Workspace / Props / Omotesando / Prop_Shopping_Bag_04 | Spins at 45 deg/s while in front / Resets to initial CFrame on exit |


## Dynamic Appearance & Audio System Architecture

The shopping bag rotation gimmick for this area is implemented and executed on the client as a per-player local effect via a LocalScript (Omotesando_PropController).

### 1. Detection & Trigger Control (Distance & Frontal Cone Check)

  - Script Location: Placed as a LocalScript under StarterPlayer / StarterPlayerScripts (Omotesando_PropController).
  - Target Object References:
    - Board reference: Workspace / Featured_Sightseeing_Spots_Boards / InfoBoard_06_OmotesandoAvenue (WaitForChild timeout: 10s)
    - Prop folder: Workspace / Props / Omotesando (Prop_Shopping_Bag_03, Prop_Shopping_Bag_04; WaitForChild timeout: 10s)
  - Detection Logic (In-Front Check):
    - Monitors LocalPlayer.Character.HumanoidRootPart.Position on RunService.Heartbeat and computes distance to board:GetPivot().Position.
    - Returns false if dist > 40 studs; returns true if dist <= 15 studs regardless of angle.
    - Otherwise normalizes XZ vectors for -boardPivot.LookVector and (hrp.Position - boardPos) and checks Dot > 0.9 (approx. 25 degrees).

### 2. Rotation Animation, Reset & Transform Mechanism

  - Initial State Management:
    - On startup, records initial transform for each bag into originalData using GetPivot() for Models or CFrame for BaseParts.
  - Rotation Speed Configuration:
    - Configures TRIGGER_DISTANCE = 40 studs and ROTATION_SPEED = 45 degrees per second. Audio assets are not used in this controller.
  - Rotation Loop Sequence:
    - While checkPlayerInFront() is true, sets isNear = true and applies rotationDelta = CFrame.Angles(0, math.rad(ROTATION_SPEED * dt), 0) to every bag in shoppingBags via PivotTo() or CFrame.
    - When transitioning back outside the trigger condition (isNear becomes false), resets every bag to its stored originalData transform.
  - Missing Asset Tolerance Note (Known Behavior / Design Memo):
    - Each bag lookup warns if missing and appends only found instances to shoppingBags, allowing partial operation if one bag is absent.
    - Resetting via PivotTo(originalData[bag]) or CFrame snaps orientation back immediately without easing, which can cause a visible pop when players step out of the cone.

### 3. Activation & Reset Sequence

Executes the following sequence as the local player approaches and leaves InfoBoard_06_OmotesandoAvenue.

  Step 1: Player within 40 studs and (dist <= 15 or XZ dot > 0.9) -> Set isNear = true -> Apply Y-axis rotation delta (45 deg/s * dt) each Heartbeat
  Step 2: Player remains in range/angle -> Continue accumulating Y-axis rotation on Prop_Shopping_Bag_03 and Prop_Shopping_Bag_04
  Step 3: Player exits range/angle -> Set isNear = false -> Restore originalData pivot/CFrame for all bags

## Service & Workspace Hierarchy Integration

Objects and client scripts for the Omotesando area are organized under the following hierarchy.

    Workspace
    ├── Featured_Sightseeing_Spots_Boards
    │   └── InfoBoard_06_OmotesandoAvenue
    └── Props
        └── Omotesando
            ├── Prop_Shopping_Bag_03
            └── Prop_Shopping_Bag_04

    StarterPlayer
    └── StarterPlayerScripts
        └── Omotesando_PropController (LocalScript)

## Related Documentation & Links

  - Main Index: ../index.md
  - Overall Object Deployment Plan: ../object-deployment-plan.md
  - Spatial Coordinates & Dimension Spec: ./room-spatial-dimension-spec.md
  - Featured Sightseeing Spots Info Board Spec: ./info-board-featured-spots.md
  - Workspace Hierarchy Spec: ./workspace-hierarchy.md
