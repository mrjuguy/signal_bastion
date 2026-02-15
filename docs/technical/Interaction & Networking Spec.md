# TECH: Interaction, UI Flow & Networking

Defines the tactile interface and the data repl ication scope for multiplayer synchronization.

## 1. Networking Delta Spec (Base Visitation)

Snapshot Frequency: 15Hz (Standard) / 30Hz (During Swarm Events).

| Variable Name | Replication Type | Sync Frequency |
| :--- | :--- | :--- |
| Current Signal | State | 1Hz |
| Citizen Job States | State | 5Hz |
| Turret Heat Levels | Float (Quantized) | 10Hz |
| Logistics Flow (Mules) | Transform | 15Hz (Interp) |
| Building Health | Event-Based | On Change |

## 2. Input Map (The Seamless Toggle)

The transition between Strategic (Top-Down) and Tactical (3rd Person) is handled by a single "Possess" key.

| Action | Keyboard/Mouse | Gamepad | Context |
| :--- | :--- | :--- | :--- |
| Perspective Swap | Tab (Hold) | Select (Hold) | Global |
| Select / Interact | Left Mouse | A / X | Strategic |
| Issue Order | Right Mouse | X / Square | Strategic |
| Fire / Gather | Left Mouse | RT / R2 | Tactical |
| Stratagem Menu | Left Ctrl (Hold) | LB (Hold) | Tactical |
| Logic/GM View | QD-Pad Up | QD-Pad Up | Global |

## 3. UI Screen Flow

- **GM Dashboard**: Spreadsheet-style overlay. Dark background, high-contrast text. Focus on "Potential" and "Output."
- **The Seamless Transition**: Upon clicking "Possess" or hitting Tab, the camera performs a Cubic Hermite Spline interpolation to the Commander's shoulder.
- **Tactical HUD**: The "Logistics Overlay" activates. Power lines glow through walls (blue). Ammo paths glow (orange). High-heat buildings pulse (red).
