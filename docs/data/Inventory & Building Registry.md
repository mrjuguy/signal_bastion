# Inventory & Building Registry

Decoupled data source for the fabrication and inventory systems.

## 1. Biome Modifier Table (Environmental_Modifier)

These multipliers affect the $Yield$ formula defined in ECON_Master_Formulas.

| Biome ID | Ferrous Scrap | Bio-Sludge | Lead / Ore | Heat Dissipation |
| :--- | :--- | :--- | :--- | :--- |
| Tundra | +0.10 | -0.25 | +0.15 | +0.20 (Cooler) |
| Volcanic | +0.20 | -0.80 | +0.10 | -0.30 (Hotter) |
| Jungle | -0.15 | +0.40 | -0.10 | -0.15 (Humid) |
| Dead Zone | +0.50 | -1.00 | +0.05 | +0.00 (Neutral) |

## 2. Resource Metadata

| ID | Key | Tier | Stack | Mass (kg) | Value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RES_01 | SCRAP_FERROUS | 1 | 100 | 0.5 | 1 |
| RES_02 | LEAD_PURE | 2 | 50 | 2.0 | 5 |
| RES_03 | BIO_SLUDGE | 1 | 200 | 0.1 | 0.5 |

## 3. Building Metric Registry

| Building ID | Grid Size | Base HP | Power Req | Signal Gen | Base Slot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BLD_CORE | 4x4 | 5000 | -100 (Gen) | 10 | 2 |
| BLD_SCRAP | 2x2 | 500 | 10 | 2 | 5 |
| BLD_TURRET | 1x1 | 300 | 15 | 15 (Active) | 0 |
