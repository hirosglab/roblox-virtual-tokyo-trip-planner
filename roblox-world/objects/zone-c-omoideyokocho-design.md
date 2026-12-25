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
description: "Spatial layout specification for the area in front of InfoBoard_02_OmoideYokocho in Zone C, covering elevation and plan layout specs, 3D red lantern prop placement transforms, and dynamic appearance and lighting control sequences"
---

# Roblox Zone C Omoide Yokocho Area Design Spec

Based on room-spatial-dimension-spec.md and info-board-featured-spots.md, this document defines the 3D spatial design, elevation and plan layout specifications, 3D prop placement transforms, and dynamic appearance and lighting animation specifications for the area in front of **InfoBoard_02_OmoideYokocho** along MainWall in Zone C.

## Area Overview & Spatial Concept

The area in front of InfoBoard_02_OmoideYokocho is a primary showcase zone in Zone C where visitors can experience and view the nostalgic alleyway and red lantern culture inspired by Shinjuku Omoide Yokocho.
Centered around the featured sightseeing information board (InfoBoard_02) mounted on the wall, 3D lantern props (Prop_Lantern_Red_01 through 08 3D Models / BaseParts) are deployed in the upper space (Y = 12.0 studs) in front of the board.
When a player approaches the board and surrounding lantern zone, pairs of lanterns appear and light up sequentially, and once all lanterns are visible, a welcome attention sound effect (SE_Welcome_Izakaya) plays to heighten spatial immersion.

## Elevation & Plan Layout Specifications

Elevation and plan configurations and dimensional specifications for this area follow the SVG reference drawings managed as project assets.

### 1. Elevation Spec
- Reference Asset: omoideyokocho-outer-market-elevation-spec.svg (./roblox-world/assets/omoideyokocho-outer-market-elevation-spec.svg)
  ![Roblox Omoide Yokocho Elevation Diagram](../assets/omoideyokocho-outer-market-elevation-spec.svg)
- Key Structures:
  - MainWall_06: Height 30.0 studs (Y = 0.0–30.0) / Thickness 2.0 studs / Length 76.0 studs / Wood-grain finish (Material: Wood, CGA brown)
  - InfoBoard_02_OmoideYokocho:
    - Model Pivot Height: Y = 7.00 studs (WorldPivot: -90.93, 7. -52.5) — Note: this is the Model pivot reference, also used as the area-detection anchor in OmoideYokocho_PropController. The physical board assembly (Border) is centered at Y = 9.50 studs, spanning Y = 5.00–14.00
    - Size: 12.0, 9.0, 0.4 studs (outer Border part; inner structure: Frame 10.0 × 8.0 × 0.3, Display_Surface 9.0 × 7.0 × 0.1)
    - Orientation: Y-rotation 60° (wall-mounted on MainWall_06 face)
    - Front Display_Surface (SurfaceGui 1024x768, FixedSize): Left area description text (Left_Frame) / Right Omoide Yokocho visual illustration (Right_Frame)
  - Floor Placement Level: Zone C floor Top Elevation Y = 0.10 studs (ZoneC_Base_Floor: cylinder, thickness 0.2 studs, center at Y = 0.0)
  - Aerial lantern prop reference elevation: Y = 12.00 studs (Prop_Lantern_Red_01 pivot: -74, 12, -30; all lantern anchor points in OmoideYokocho_PropController use Y = 12.00)

### 2. Plan Spec
- Reference Asset: omoideyokocho-outer-market-plan-spec.svg (./roblox-world/assets/omoideyokocho-outer-market-plan-spec.svg)
  ![Roblox Omoide Yokocho Plan Diagram](../assets/omoideyokocho-outer-market-plan-spec.svg)
- Layout Axes:
  - Omoide Yokocho Introduction Area Outer Boundary: MainWall_06 lateral length 76.0 studs, divided into 3 sections on the plan → approx. 25.33 studs per section (design-plan zoning of the introduction area perimeter)
  - InfoBoard_02 Horizontal Size: 12.0 studs (outer Border width)
  - Prop Deployment Zone: Upper space around InfoBoard_02 (Y = 12.0 studs)
## 3D Object & Prop Deployment Transform Table

Coordinate list of 3D objects (lantern props) positioned in the upper space (Y = 12.0 studs) in front of InfoBoard_02, organized into a sequential appearance sequence of pairs (2 props per step).

### Prop Placement Table

| Prop Name / Object ID | Item Type / Description | Position (X, Y, Z) | Orientation (Rx, Ry, Rz) | Parent Folder / Workspace Hierarchy | Sequential Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Prop_Lantern_Red_01 | Red Lantern (Pair 1) | (-74.00, 12.00, -30.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_01 | Step 1 (Simultaneous) |
| Prop_Lantern_Red_02 | Red Lantern (Pair 1) | (-68.00, 12.00, -43.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_02 | Step 1 (Simultaneous) |
| Prop_Lantern_Red_03 | Red Lantern (Pair 2) | (-82.00, 12.00, -34.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_03 | Step 2 (Simultaneous) |
| Prop_Lantern_Red_04 | Red Lantern (Pair 2) | (-76.00, 12.00, -46.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_04 | Step 2 (Simultaneous) |
| Prop_Lantern_Red_05 | Red Lantern (Pair 3) | (-89.00, 12.00, -38.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_05 | Step 3 (Simultaneous) |
| Prop_Lantern_Red_06 | Red Lantern (Pair 3) | (-82.00, 12.00, -50.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_06 | Step 3 (Simultaneous) |
| Prop_Lantern_Red_07 | Red Lantern (Pair 4) | (-94.00, 12.00, -41.00) | (0, -22, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_07 | Step 4 (Simultaneous) |
| Prop_Lantern_Red_08 | Red Lantern (Pair 4) | (-87.00, 12.00, -52.00) | (0, 0, 0) | Workspace.Props.OmoideYokocho / Prop_Lantern_Red_08 | Step 4 (Simultaneous) |

## Dynamic Appearance & Audio System Architecture

To optimize client performance and reduce network overhead in multiplayer sessions including mobile devices, the prop appearance gimmick is implemented and executed on the client via a LocalScript.

### 1. Detection & Trigger Control (XZ Bounding Box with Individually Tuned Margins)
- Script Location: Placed as a LocalScript (OmoideYokocho_PropController) under StarterPlayer.StarterPlayerScripts.
- Target Object Reference: Dynamically looks up Workspace.Featured_Sightseeing_Spots_Boards.InfoBoard_02_OmoideYokocho (logs a warning and exits if not found).
- Detection Logic (XZ Min/Max Bounds + Individual Margins):
  - Monitors the local player's character HumanoidRootPart position (pPos) on RunService.Heartbeat.
  - Computes minimum and maximum X and Z bounds (minX, maxX, minZ, maxZ) from the following reference points (targetPoints):
    - (-90.93, 7, -52.5) / InfoBoard_02_OmoideYokocho reference point
    - (-94, 12, -41) / Prop_Lantern_Red_07 reference point
    - (-87, 12, -52) / Prop_Lantern_Red_08 reference point
    - (-74, 12, -30) / Prop_Lantern_Red_01 reference point
    - (-68, 12, -43) / Prop_Lantern_Red_02 reference point
  - Applies X-axis margin (MARGIN_X = 3) and Z-axis margin (MARGIN_Z = 3) to cover the lantern zone while reducing false triggers near adjacent boards or zones, checking whether minX <= pPos.X <= maxX and minZ <= pPos.Z <= maxZ (serving as one of the experimental detection implementations compared across all 18 areas).
- Trigger Conditions: Starts the appearance sequence (showLanternSequence) when entering the area (isInArea = true) while not currently animating, and resets all props to hidden and unlit (hideAllLanterns) when leaving the area (isInArea = false).

### 2. Pop-Up Animation, Sound Effects & Light Control Mechanism
- Initial State Management:
  - Records each target prop's (Prop_Lantern_Red_01 through 08) initial Scale or Size and initial CFrame in originalData upon script startup.
  - Calls hideAllLanterns() to set BasePart Transparency = 1, disable descendant Light objects (such as PointLight) with Enabled = false, and restore initial scale or size.
- Light (PointLight, etc.) Toggle:
  - Uses helper function setPropLightEnabled(prop, enabled) to scan descendants (GetDescendants) for IsA("Light") and toggle Enabled to true (on) or false (off).
- Centralized Sound Management:
  - References sound assets organized under Workspace.AudioAssets, including SE_Pop_Common (SoundId: rbxassetid://100517105966579, Volume: 0.8, RollOffMaxDistance: 50) and SE_Welcome_Izakaya.
- Pop-Up Animation & Lighting (animatePopIn):
  - Sets prop transparency back to 0 and enables internal lights via setPropLightEnabled(prop, true) when a prop appears.
  - For Models, interpolates over TWEEN_TIME (0.35 seconds) using Enum.EasingStyle.Back and Enum.EasingDirection.Out (via RunService.Heartbeat) from an offset start CFrame (startCF = origCF * CFrame.new(0, -1.5, 0)) and scaled-down size (origScale * 0.2) back to the original scale and CFrame.
  - For BaseParts, interpolates over TWEEN_TIME (0.35 seconds) using TweenService (popTweenInfo: Back / Out) from a -5 stud vertical offset and 0.2x size back to the original Size and CFrame.
  - Resets SE_Pop_Common TimePosition to 0 and plays it at the start of each step's pop-up animation, and plays SE_Welcome_Izakaya after all 4 steps complete.

### 3. Staggered Appearance Sequence (2 Props per Pair)
As the player approaches, lanterns appear and light up across 4 steps with DELAY_TIME = 0.25 seconds between steps.

    Step 1: Play SE_Pop_Common -> Pop up and light Prop_Lantern_Red_01 & Prop_Lantern_Red_02 -> Wait 0.25s
    Step 2: Play SE_Pop_Common -> Pop up and light Prop_Lantern_Red_03 & Prop_Lantern_Red_04 -> Wait 0.25s
    Step 3: Play SE_Pop_Common -> Pop up and light Prop_Lantern_Red_05 & Prop_Lantern_Red_06 -> Wait 0.25s
    Step 4: Play SE_Pop_Common -> Pop up and light Prop_Lantern_Red_07 & Prop_Lantern_Red_08 -> Play SE_Welcome_Izakaya

## Service & Workspace Hierarchy Integration

All objects, client scripts, and audio assets for the Omoide Yokocho area are organized under the following hierarchy.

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

- Main Index: ../index.md
- Overall Object Deployment Plan: ../object-deployment-plan.md
- Spatial Coordinates & Dimension Spec: ./room-spatial-dimension-spec.md
- Featured Sightseeing Spots Info Board Spec: ./info-board-featured-spots.md
- Workspace Hierarchy Spec: ./workspace-hierarchy.md
