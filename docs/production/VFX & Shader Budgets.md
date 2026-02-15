# TECH: VFX Shader & Instruction Budgets

Technical constraints for the "Industrial Grit" aesthetic to maintain the 60 FPS target.

## 1. Primary Shaders

Focusing on the "Signal" and "Heat" visual feedback loops.

| Shader Name | Type | Max Instruction Count | Features |
| :--- | :--- | :--- | :--- |
| **Industrial Glow** | Surface PBR | 256 (Pixel) | Emissive pulse, metallic weathering, tri-planar dirt. |
| **Heat Pulse** | Overlay | 128 (Pixel) | Vertex-offset shimmer, color-shift based on Turret_Heat. |
| **Signal Wave** | Post-Process | 192 (Pixel) | Scanline jitter, chromatic aberration based on S_total. |
| **Lead/Ore** | Surface | 96 (Pixel) | Specular shimmer, procedural node "sweet spots." |

## 2. Global VFX Limits

- **Draw Calls (VFX)**: Maximum 150 unique particle draw calls per frustum.
- **Instruction Count (Vertex)**: Max 64 for all shaders to ensure high-speed POV transitions.
- **Alpha Blending**: Overdraw limit of 3.0x per pixel (strictly monitored during Ion Storm events).
