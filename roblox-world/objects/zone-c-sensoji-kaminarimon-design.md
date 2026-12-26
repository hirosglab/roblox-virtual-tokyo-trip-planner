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
description: "Spatial layout specification for the Senso-ji Kaminarimon area in Zone C, covering initial visibility and collision settings for Prop_Lantern_Kaminarimon and rising animation and audio sequences"
---

# Roblox Zone C Senso-ji Kaminarimon Area Design Spec

Based on room-spatial-dimension-spec.md and info-board-featured-spots.md, this document defines the 3D spatial design, prop placement and collision control specifications for Prop_Lantern_Kaminarimon, and the staggered rising animation and sound effect (SE_YO / SE_DEDEN) sequences for the Senso-ji Kaminarimon area in Zone C.

## Area Overview & Spatial Concept

The Senso-ji Kaminarimon area is a primary showcase zone in Zone C where visitors can experience the visual impact of the iconic lantern (Prop_Lantern_Kaminarimon) synchronized with Japanese sound effects (SE_YO / SE_DEDEN).
When a player enters the designated detection box (center -76.00, 7.00, 39.00 / size 20.00, 15.00, 25.00 studs), the Kaminarimon lantern—initially hidden and non-collidable—rises from 6.00 studs below over 1.2 seconds, and after a brief pause (0.5 seconds) while remaining in the zone, SE_DEDEN plays. Exiting the zone immediately resets the lantern to hidden and non-collidable.

## Elevation & Plan Layout Specifications

Spatial detection and prop reference coordinates for this area follow the LocalScript definitions and world design specifications below.

### 1. Elevation Spec

- **Key Structures**:
  * **MainWall_05**: Height `30.0 studs` (Y = 0.0–30.0) / Thickness `2.0 studs` / Length `76.0 studs` / Wood-grain finish (Material: Wood, CGA brown) — wall runs along the Z axis at X = -92.66 (center Z = 53.5), mirroring MainWall_06 across the X axis
  * **InfoBoard_17_Sensoji**:
    * Wall Mount center height: `Y = 7.00 studs` (Model Pivot: -90.93, 7.00, 52.50) — Note: this is the Model pivot reference; the physical board assembly (Border) is centered at Y = 8.50 studs, spanning Y = 4.00–13.00
    * Size: `12.0, 9.0, 0.4 studs` (outer Border part; inner structure: Frame 10.0 × 8.0 × 0.3, Display_Surface 9.0 × 7.0 × 0.1)
    * Orientation: Y-rotation `120°` (wall-mounted on the MainWall_05 front face, board center X = -91.73, Z = 50.79)
    * Front `Display_Surface` (`SurfaceGui 1024x768`): Left area description text (Left_Frame) / Right Senso-ji Kaminarimon visual illustration (Right_Frame)
  * **Floor Placement Level**: Zone C floor Top Elevation `Y = 0.10 studs` (ZoneC_Base_Floor: cylinder, thickness 0.2 studs, center at Y = 0.0) — the board and props sit within the Zone C ring (board at radius ≈ 104.7 studs from origin, within the 115-stud Zone C floor radius)
  * **Prop Placement Reference Planes**: Kaminarimon lantern pivot plane `Y = 7.00 studs` (Prop_Lantern_Kaminarimon pivot: -69, 7, 34; bounding box 8.0 × 10.91 × 8.0 studs, rising from Y = 1.00 with a 6-stud rise animation over 1.2 s; detection zone center (-76, 7, 39), size 20 × 15 × 25 studs in Sensoji_Kaminarimon_PropController)
    
### 2. Plan Spec

- **Layout Axes**:
  - Senso-ji Introduction Area Outer Boundary: MainWall_05 lateral length 76.0 studs (wall runs along the Z axis at X = -92.66, center Z = 53.5), divided into 3 sections on the plan → approx. 25.33 studs per section (design-plan zoning of the introduction area perimeter)
  - InfoBoard_17_Sensoji Horizontal Size: 12.0 studs (outer Border width), mounted on the MainWall_05 front face (Y-rotation 120°; board center X = -91.73, Z = 50.79; Model Pivot at X = -90.93, Z = 52.50)
  - Prop Deployment Zone: single Kaminarimon lantern in the open area in front of InfoBoard_17, toward the map center (Prop_Lantern_Kaminarimon pivot at X = -69.00, Z = 34.00, bounding box footprint 8.0 × 8.0 studs)
  - Prop Detection Zone (Sensoji_Kaminarimon_PropController): box zone centered at X = -76, Z = 39, size 20 × 25 studs in plan (X range: -86.0 to -66.0, Z range: 26.5 to 51.5) — the lantern rises from below when the player enters this zone
  - Prop Deployment Zone elevation (cross-reference to Elevation Spec): lantern pivot plane at Y = 7.00 studs (rise animation starts 6 studs below at Y = 1.00)
    
## 3D Object & Prop Deployment Transform Table

List of 3D lantern props and linked sound assets deployed in the Senso-ji Kaminarimon area.

### Prop Placement Table (Summary)

| Object ID / Name | Item Type / Description | Count | Parent Folder / Workspace Hierarchy | Trigger / Audio Behavior |
| :--- | :--- | :--- | :--- | :--- |
| Prop_Lantern_Kaminarimon | Kaminarimon Lantern (Model 3 parts / Pivot -69.00, 7.00, 34.00 / BB 8.00x10.91x8.00) | 1 | Workspace / Props / Senso-ji / Prop_Lantern_Kaminarimon | Rises on zone entry (1.2s) / Resets to hidden on exit |
| SE_YO | Japanese Accent SE (Sound) | 1 | Workspace / AudioAssets / SE_YO | Plays at start of rising animation (Volume = 0.4) |
| SE_DEDEN | Attention SE (Sound) | 1 | Workspace / AudioAssets / SE_DEDEN | Plays after 1.2s + 0.5s if still inside zone (Volume = 0.8) |

## Dynamic Appearance & Audio System Architecture

The lantern appearance gimmick for this area is implemented and executed on the client as a per-player local effect via a LocalScript (Sensoji_Kaminarimon_PropController).

### 1. Detection & Trigger Control (AABB Box Check)
- Script Location: Placed as a LocalScript (Sensoji_Kaminarimon_PropController) under StarterPlayer / StarterPlayerScripts.
- Target Object References:
  - Prop folder: Workspace / Props / Senso-ji (Prop_Lantern_Kaminarimon)
  - Audio folder: Workspace / AudioAssets (falls back to Workspace / Props / AudioAssets if not found)
- Detection Logic (In-Zone Check):
  - Monitors LocalPlayer.Character.HumanoidRootPart.Position on RunService.Heartbeat and checks whether it falls within the Min/Max bounds along X, Y, and Z derived from zoneCenter (-76.00, 7.00, 39.00) and zoneSize (20.00, 15.00, 25.00) (X = -86.00 to -66.00 / Y = -0.50 to 14.50 / Z = 26.50 to 51.50 studs).
  - On new entry, sets isInsideZone = true and launches triggerSequence() via task.spawn.
  - On exit, sets isInsideZone = false and isAnimating = false, disconnects activeAnimConnection, and runs hideLantern() to restore hidden and non-collidable state.

### 2. Rising Animation, Sound Effects & Collision Mechanism
- Initial State Management:
  - On startup, hideLantern() records initial Scale/CFrame (Model) or Size/CFrame (BasePart), then resets Transparency = 1, CanCollide = false, and initial PivotTo/Scale (1.0). Assumes all parts have Anchored = true.
- Sound Volume Configuration:
  - Configures SE_YO at Volume = 0.4 and SE_DEDEN at Volume = 0.8, resetting TimePosition = 0 before playback. Stops both sound effects via stopSounds() upon leaving the zone.
- Rising Animation Sequence:
  - At the start of playRiseAnimation(), plays SE_YO and applies setLanternTransparency(lantern, 0) and setLanternCollision(lantern, true).
  - For Models, interpolates (Lerp) from origCF * CFrame.new(0, -6, 0) to origCF (Pivot X = -69.00, Y = 7.00, Z = 34.00) over ANIM_TIME = 1.2 seconds using Enum.EasingStyle.Quad and Enum.EasingDirection.Out.
  - After completion, waits task.wait(ANIM_TIME) plus an additional task.wait(0.5) and plays SE_DEDEN only if the player is still inside the zone.
- Intentional Collision Timing Note (Known Behavior / Design Memo):
  - Because setLanternCollision(lantern, true) is called while at local startCF = origCF * CFrame.new(0, -6, 0), players standing where the lantern rises can get knocked back.
  - Although enabling collision at the end of the animation might normally be considered the bug-free fix, this behavior was intentionally kept because watching players get launched was entertaining.

### 3. Appearance & Reset Sequence
Executes the following sequence as players enter and exit the detection box.

  Step 1: Zone entry detected -> Play SE_YO (Volume 0.4) -> Set Transparency 0 / CanCollide true -> Rise from -6.00 studs over 1.2s
  Step 2: Wait 1.2s -> Confirm still inside zone -> Wait 0.5s -> Play SE_DEDEN (Volume 0.8)
  Step 3: Zone exit detected -> Disconnect animation connection -> Stop sounds -> Reset to Transparency 1 / CanCollide false / initial position

## Service & Workspace Hierarchy Integration

Objects, client scripts, and audio assets for the Senso-ji Kaminarimon area are organized under the following hierarchy.

    Workspace
    ├── Props
    │   └── Senso-ji
    │   　  └── Prop_Lantern_Kaminarimon (Lantern_Kaminarimon, kanagu_upper, kanagu_lower)
    └── AudioAssets
        ├── SE_YO (Sound)
        └── SE_DEDEN (Sound)

    StarterPlayer
    └── StarterPlayerScripts
        └── Sensoji_Kaminarimon_PropController (LocalScript)

## Related Documentation & Links

- Main Index: ../index.md
- Overall Object Deployment Plan: ../object-deployment-plan.md
- Spatial Coordinates & Dimension Spec: ./room-spatial-dimension-spec.md
- Featured Sightseeing Spots Info Board Spec: ./info-board-featured-spots.md
- Workspace Hierarchy Spec: ./workspace-hierarchy.md
