# System Architecture & Spatial Standards

This document defines the physical constraints of the game world and the networking/performance budgets for development.

## 1. Engine & Third-Party Lock

- **Engine**: Unreal Engine 5.4.2 (Lumen/Nanite enabled for Industrial Aesthetic).
- **Audio Middleware**: Wwise 2023.1.2 (Mandatory for Priority Bus management).
- **Scripting/Logic**: C++ (Core Systems) / Blueprint (UI & High-Level Logic).
- **VFX**: Niagara (GPU-simulated particles for Signal/Ion Storms).

## 2. Spatial Metrics & Grid Specs

- **World Unit**: 1 Unit = 1 Meter.
- **Building Grid**: $2m \times 2m$ (Small); $4m \times 4m$ (Large).
- **Standard Corridor Width**: $1.5m$ (Mule Navigation Clearance).
- **Commander Move Speed**: $5.5 m/s$ (Sprint), $3.5 m/s$ (Walk).

## 3. Collision Matrix (Layer Interaction)

Standardized collision responses to prevent pathfinding and projectile errors.

| Object Layer | Player | Mule | Enemy | Wall Kit | Proj | Trigger |
| :-------------- | :-------- | :------ | :------- | :---------- | :------ | :--------- |
| Player | Ignore | Ignore | Block | Block | Ignore | Overlap |
| Mule | Ignore | Block | Block | Block | Ignore | Overlap |
| Enemy | Block | Block | Block | Block | Block | Overlap |
| Wall Kit | Block | Block | Block | Block | Block | Ignore |
| Proj | Ignore | Ignore | Block | Block | Ignore | Ignore |
| Trigger | Overlap | Overlap | Overlap | Ignore | Ignore | Ignore |

## 4. Audio Occlusion & Falloff Spec

- **Industrial Hum (Core):** $B_{vol} = 85dB$ at source.
- **Drop-off Model:** Inverse Square Law.
- **Occlusion Factor:** $-12dB$ when obstructed by "Wall Kit" geometry.
- **Master Drop-off:** $-6dB$ per doubling of distance ($m$) from center point.

## 5. Non-Functional Requirements (NFRs)

- **Reliability**: Target MTBF (Mean Time Between Failures) $> 48$ hours of continuous uptime.
- **Scalability**: Maximum 4 Concurrent Network Connections (1 Host + 3 Guests) for Base Visitation.
- **Networking**: Listen Server Topology with Client-Side Prediction for Player Locomotion.
