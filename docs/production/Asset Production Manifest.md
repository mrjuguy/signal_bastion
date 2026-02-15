# ASSET: Production Manifest & Volumetrics

This document defines the 3D asset requirements and technical budgets to fit within the 1.5M triangle view-frustum limit.

## 1. Environment & Modular Kits

Standardizing modularity to ensure aggressive instancing and performance stability.

| Asset Name | Mesh Type | Triangle Budget | Texture Res | LOD Steps |
| :--- | :--- | :--- | :--- | :--- |
| Command Core (Base) | Hero / Unique | 85,000 | 4K (PBR) | 4 |
| Modular Wall Kit | 5x Pieces | 2,500 / pc | 2K (Trim) | 2 |
| Industrial Pipe Kit | 8x Pieces | 1,200 / pc | 1K (Tile) | 2 |
| Extraction Pylon | Small Unique | 12,000 | 2K | 3 |
| Conveyor Belt Seg. | Instanced | 800 | 1K | 2 |

## 2. Character & Enemy Units

Focusing detail on the "Tactical" perspective where players are closest to the meshes.

| Unit Name | Skeleton | Triangle Budget | Texture Res | VFX Hooks |
| :--- | :--- | :--- | :--- | :--- |
| The Commander | Humanoid | 45,000 | 4K | 12 (Thrusters, HUD) |
| Citizen (Vocalized) | Humanoid | 25,000 | 2K | 4 (Job Indicators) |
| The Mule (Bot) | Quadruped | 15,000 | 2K | 2 (Exhaust, Load) |
| Swarmer (Tier 1) | Arachnid | 8,000 | 1K | 1 (Acid Spit) |
| Stray Titan (Boss) | Mech | 120,000 | 4K | 20 (Heat Vents) |

## 3. VFX & Lighting Budgets

- Maximum Active Lights: 8 Per Frustum (Dynamic Shadows on 2).
- VFX Particle Budget: 5,000 active particles (GPU Accelerated).
- Decal Limit: 50 active decals (Impact marks, blood, oil).
