# TECH: Input Conflict Matrix & State Machine

Defines input priority when overlapping UI layers and Perspective Swaps are triggered.

## 1. Input Priority Hierarchy

- **System Menus (Esc/Pause)**: Overrides all inputs.
- **GM Dashboard (Q/D-Pad Up)**: Overrides Tactical movement and POV swaps.
- **Stratagem Selection (Left Ctrl/LB)**: Blocks Fire/Gather inputs.
- **Tactical/Strategic POV**: Default input state.

## 2. Conflict Matrix

| Current State | Input | Resulting Behavior |
| :--- | :--- | :--- |
| **GM Dashboard Active** | Tab (Possess) | **Denied**. User must close Dashboard (Q) before swapping POV. |
| **Tactical View** | Q (Dashboard) | **Toggle**. Opens Dashboard overlay; character stops movement. |
| **Perspective Swapping** | Any Input | **Ignored**. Input is locked during the $0.8s$ Spline Interpolation. |
| **Stratagem Menu Open** | Tab (Possess) | **Close Menu**. Swapping POV instantly cancels current Stratagem selection. |
| **Death State** | Q (Dashboard) | **Allowed**. Player can manage town while waiting for extraction/respawn. |

## 3. Toolset Pipeline

- **Grid-Snapping Tool**: Custom Unity/Unreal Editor utility. Buildings snap to the $2m/4m$ grid defined in TECH_Spatial_Standards.
- **Validation Pass**: On-place, the tool runs a "Mule Pathfinding Check." If placement creates a 100% blockage of a $1.5m$ corridor, the placement is rejected with a visual "Blocked" indicator.
