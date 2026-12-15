---
title: "Roblox Zone C Tokyo Central Station Area Design Spec"
type: "specification-zone-c-tokyo-central-station"
status: "approved"
tags:
- roblox-spatial-design
- zone-c
- tokyo-central-station
- info-board-10
- 3d-object-placement
links:
- "../index.md"
- "../object-deployment-plan.md"
- "./room-spatial-dimension-spec.md"
- "./info-board-featured-spots.md"
- "./info-board-specific-shops.md"
- "./workspace-hierarchy.md"
description: "Design specification for Zone C around InfoBoard_10_TokyoStation covering spatial layout, elevation and plan dimensions, and 3D deployment transforms and dynamic appearance animations for blue lantern props (Prop_Lantern_Blue_01 to 28)"
---

# Roblox Zone C Tokyo Central Station Area Design Spec

Based on room-spatial-dimension-spec.md and info-board-featured-spots.md, this document defines the 3D spatial design, elevation and plan layout specifications, and deployment transforms and dynamic appearance animation behavior for the 28 blue lantern props (Prop_Lantern_Blue_01 through Prop_Lantern_Blue_28) around InfoBoard_10_TokyoStation on MainWall_03 (southeast side) in Zone C.

## Area Overview and Spatial Concept

The area in front of InfoBoard_10_TokyoStation is a primary showcase zone in Zone C where visitors can experience and view the refined urban scenery and historic red-brick station culture around Tokyo Central Station.
Centered around the featured sightseeing information board (InfoBoard_10), when a player approaches within a 22-stud radius from the midpoint of the lantern line, the props appear sequentially in 4 groups of 7 props each (28 props total).
A pop sound effect (SE_Pop_Common) plays as each group pops in, and an attention sound effect (SE_DEDEN) plays 1.0 second after the full sequence of 28 props completes, enhancing area immersion.

## Elevation and Plan Layout Specifications

The elevation and plan configurations and dimension specifications for this area conform to the following SVG design diagrams managed as project assets.

### 1. Elevation Spec
- **Reference Asset**: tokyo-central-station-elevation-spec.svg (./roblox-world/assets/tokyo-central-station-elevation-spec.svg)
![Roblox Tokyo Central Station Elevation Diagram](../assets/tokyo-central-station-elevation-spec.svg)
- **Key Structures**:
  - **MainWall_03**: Height 30.0 studs / Thickness 2.0 studs / Wood-grain finish
  - **InfoBoard_10_TokyoStation**:
    - Wall Mount center elevation: Y = 7.00 studs
    - Size: 12.0, 9.0, 0.4 studs
    - Front Display_Surface (SurfaceGui 1024x768): Left area description text / Right Tokyo Central Station visual image
  - **Floor Placement Level**: Zone C floor Top Elevation Y = 0.20 studs (reference placement surface for blue lantern props)

### 2. Plan Spec
- **Reference Asset**: tokyo-central-station-plan-spec.svg (./roblox-world/assets/tokyo-central-station-plan-spec.svg)
![Roblox Tokyo Central Station Plan Diagram](../assets/tokyo-central-station-plan-spec.svg)
- **Layout Axes**:
  - InfoBoard_10 placement position: X = 101.93 studs, Y = 7.00 studs, Z = 33.45 studs (on MainWall_03)
  - Prop deployment zone: Proximity area around InfoBoard_10 and the central reference point (trigger distance: 22 studs)

## 3D Object and Prop Deployment Transform Table

Structure and group breakdown of the 3D objects (blue lantern props 01 through 28) tuned and placed in the area in front of InfoBoard_10.
The props are divided into 4 groups of 7 and follow a sequential appearance order.

### Prop Placement Table (Group Summary)

| Group ID / Name | Item Type / Description | Prop Count | Parent Folder / Workspace Hierarchy | Sequential Step |
| :--- | :--- | :--- | :--- | :--- |
| Group 1 (Prop_Lantern_Blue_01 to 07) | Blue Lantern (Group 1) | 7 | Workspace.Props.TokyoCentralStation / Prop_Lantern_Blue_01 to 07 | Step 1 (Play SE_Pop_Common) |
| Group 2 (Prop_Lantern_Blue_08 to 14) | Blue Lantern (Group 2) | 7 | Workspace.Props.TokyoCentralStation / Prop_Lantern_Blue_08 to 14 | Step 2 (Play SE_Pop_Common) |
| Group 3 (Prop_Lantern_Blue_15 to 21) | Blue Lantern (Group 3) | 7 | Workspace.Props.TokyoCentralStation / Prop_Lantern_Blue_15 to 21 | Step 3 (Play SE_Pop_Common) |
| Group 4 (Prop_Lantern_Blue_22 to 28) | Blue Lantern (Group 4) | 7 | Workspace.Props.TokyoCentralStation / Prop_Lantern_Blue_22 to 28 | Step 4 (Play SE_Pop_Common -> Wait 1.0s -> Play SE_DEDEN) |

## Dynamic Appearance and Audio System Architecture

The prop appearance effect in this area is built and executed via client-side control (LocalScript: TokyoCentralStation_PropController) running as an individual local effect per player. Because sound effects played by the LocalScript target each individual player locally, 3D distance attenuation and RollOffMaxDistance settings are not used; instead, playback uses a fixed volume (Volume = 0.8).

### 1. Detection and Trigger Control (Individual Judgment Based on Area Center)
- **Script Location**: Placed as a LocalScript (TokyoCentralStation_PropController) under StarterPlayer.StarterPlayerScripts.
- **Target Object References**:
  - InfoBoard_10_TokyoStation (Workspace.Featured_Sightseeing_Spots_Boards.InfoBoard_10_TokyoStation)
  - Prop container folder: Workspace.Props.TokyoCentralStation
  - Sound container folder: Workspace.Props.AudioAssets (or Workspace.AudioAssets fallback)
- **Detection Logic (In-Area Check)**:
  - Computes the midpoint position between the first and last lantern in Group 1 (Prop_Lantern_Blue_01 and Prop_Lantern_Blue_07) as the reference center, and monitors horizontal (XZ-plane) distance to the player's HumanoidRootPart on RunService.Heartbeat.
  - Triggers the sequence when distance is within 22 studs (TRIGGER_DISTANCE = 22). When the player moves out of range, resets all props back to the hidden state.

### 2. Popup Animation, Sound Effect Playback, and Light Control Mechanism
- **Initial State Management**:
  - The initialization function hideAllLanterns() runs at startup to record initial size, scale, and CFrame data, set Transparency to 1 (hidden), turn lights off (Light.Enabled = false), and reset props to their initial size or scale.
- **Centralized Sound Management**:
  - References pop sound asset SE_Pop_Common and attention sound asset SE_DEDEN under Workspace.Props.AudioAssets (or Workspace.AudioAssets fallback), each configured with Volume = 0.8.
- **Popup Animation Behavior**:
  - Lights remain turned off during the popup animation and are not enabled.
  - For a Model, scales down to 0.2x initial scale and offsets downward by -1.5 studs on the Y axis, then interpolates back to the original CFrame and initial scale over TWEEN_TIME = 0.6 seconds using Enum.EasingStyle.Back and Enum.EasingDirection.Out.
  - For a BasePart, scales down to 0.2x initial size and offsets downward by -5 studs on the Y axis, then tweens back to the original CFrame and initial size over TWEEN_TIME = 0.6 seconds via TweenService using Enum.EasingStyle.Back and Enum.EasingDirection.Out.
  - Resets SE_Pop_Common playback position (TimePosition = 0) and plays it at the start of each group's popup animation.
  - After the full sequence across all 28 props (4 groups) finishes, waits task.wait(1.0) and plays SE_DEDEN.

### 3. Staggered Appearance Sequence (Group-by-Group Sequential Appearance)
As the player approaches and enters the area, props appear across 4 steps with a step interval of DELAY_TIME = 0.4 seconds and a popup duration of TWEEN_TIME = 0.6 seconds.

  Step 1: Prop_Lantern_Blue_01 to 07 pop in with SE_Pop_Common
  Step 2: Prop_Lantern_Blue_08 to 14 pop in with SE_Pop_Common
  Step 3: Prop_Lantern_Blue_15 to 21 pop in with SE_Pop_Common
  Step 4: Prop_Lantern_Blue_22 to 28 pop in with SE_Pop_Common -> Wait 1.0s -> Play SE_DEDEN

## Service and Workspace Hierarchy Integration

All objects, client scripts, and sound assets for the Tokyo Central Station area are organized and stored under the following hierarchy.

    Workspace
    ├── Featured_Sightseeing_Spots_Boards
    │   └── InfoBoard_10_TokyoStation
    ├── Props
    │   ├── TokyoCentralStation
    │   │   ├── Prop_Lantern_Blue_01 to 07 (Group 1)
    │   │   ├── Prop_Lantern_Blue_08 to 14 (Group 2)
    │   │   ├── Prop_Lantern_Blue_15 to 21 (Group 3)
    │   │   └── Prop_Lantern_Blue_22 to 28 (Group 4)
    │   └── AudioAssets
    │       ├── SE_Pop_Common (Sound)
    │       └── SE_DEDEN (Sound)
    └── AudioAssets (Fallbacks)

    StarterPlayer
    └── StarterPlayerScripts
        └── TokyoCentralStation_PropController (LocalScript)

## Related Documentation and Links

- Main Index: ../index.md
- Object Deployment Plan: ../object-deployment-plan.md
- Room Spatial Dimension Spec: ./room-spatial-dimension-spec.md
- Info Board Featured Spots Spec: ./info-board-featured-spots.md
- Workspace Hierarchy Spec: ./workspace-hierarchy.md
