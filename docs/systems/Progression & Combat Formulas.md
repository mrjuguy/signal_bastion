# ECON: Progression & Combat Formulas

This document defines the mathematical backbone for balancing player growth, citizen efficiency, and weapon reliability.

## 1. XP Scaling Formula

To ensure a consistent "RuneScape-style" grind that rewards long-term play without hitting a premature ceiling.

**Skill XP Required for Level ($XP(L)$):**

$$XP(L) = \sum_{n=1}^{L-1} \lfloor n + 300 \cdot 2^{n/7} \rfloor$$

- **Base Offset:** Level 2 requires ~83 XP.
- **Level 99 Total:** Approximately 13,034,431 XP.
- **Level 50 (AI Cap) Total:** Approximately 101,333 XP.
- **Logic:** The curve is exponential, ensuring the gap between Level 50 (Manager) and Level 99 (Master) represents a significant time investment.

## 2. Reliability & Economy Formulas

### A. Turret/Weapon Jam Rate ($J$)

$$J = B_{jam} \times (1 - \frac{S_{ballistics}}{100}) \times (1 + (1 - P_{purity}))$$

The jam rate is determined by the purity of the material used and the Ballistics skill of the fabricator.

- **$B_{jam}$**: Base Jam Chance (Default: 0.05 or 5%).
- **$S_{ballistics}$**: The player/citizen's skill level (0-99).
- **$P_{purity}$**: Material purity float (0.5 to 1.0).
- **Example:** A Level 10 Smith using 60% purity scrap ($J \approx 0.063$) results in a ~6.3% jam rate. A Level 99 Master using 100% purity lead ($J \approx 0.0005$) results in a ~0.05% jam rate.

### B. Signal Escalation ($S_{total}$)

$$S_{total} = \sum (B_{signal} \times A_{multiplier}) - D_{decay}$$

- **$B_{signal}$**: Base Signal of building (e.g., Factory = 50, Housing = 10).
- **$A_{multiplier}$**: Activity Multiplier (Idle = 0.5, Active = 1.0, Overclocked = 2.0).
- **$D_{decay}$**: Passive decay rate (10 units/minute during "low noise" periods).

**Thresholds:**

- $S_{total} > 500$: Triggers Tier 1 Swarm.
- $S_{total} > 2500$: Triggers Tier 3 Titan.

### C. Extraction Yield Formula

**Yield ($Y$):**

$$Y = B_{yield} \times (1 + \frac{S_{extraction}}{100})$$

- **$B_{yield}$**: Base units per node (e.g., 100 Lead).
- **$S_{extraction}$**: Mastery Level.

**Critical Success:**
$$P_{crit} = S_{extraction} \times 0.005$$
*(At Level 99, there is a 49.5% chance for a 2x "Sweet Spot" harvest).*

### B. The "Swarm" Sensory Cones

- Enemies use sensory data rather than cheating for player location.

**Heat Detection:**

- **Detection Radius ($R$):**

  $$R = \sqrt{Heat\_Generated} \times 2$$

- **Logic:**
  - A turret firing at 100% heat has a detection radius of 20m.
  - A cooled turret at 10% heat has a radius of 6.3m.

**Signal Tracking:**

- **Detection:**
  - Global. The Swarm spawns at the perimeter and moves toward the highest $S_{total}$ concentration.
- **Targeting Priority:**
  - Active Weapons (High Heat) > Power Relays > Citizens.

### C. Evolutionary Adaptation (Counter-Play)

- **Data Analysis:**
  - Every 5 minutes, AI calculates the $DamageType\_Ratio$.
- **Mutation Trigger:**
  - If $Damage_{Fire} > 60\%$ of total damage taken, next wave gains Thermal_Chitin (+40% Fire Resistance).
- **Strategic Response:**
  - If the player stays in Top-Down view for > 80% of a wave, AI increases "Flyer" spawns to force 3rd-person transition.

## 3. Damage Calculation Pipeline

To ensure combat scaling remains consistent with the "Industrial" theme, damage is calculated via a subtraction model (Flat Armor) rather than a percentage reduction model. This makes high-caliber rounds (Armor Penetration) essential for late-game armored enemies.

### A. The Master Damage Formula

$$Damage_{Final} = \max(1, (D_{base} \times M_{barrel} \times F_{dist}) - (A_{enemy} \times (1 - P_{pen})))$$

**Variables Defined:**

- **$D_{base}$ (Base Damage):** The raw integer damage of the ammo type.
  - *Example:* `Ammo_9mm_Standard` = 15 dmg.
  - *Example:* `Ammo_Railgun_Slug` = 250 dmg.
- **$M_{barrel}$ (Barrel Modifier):** Multiplier derived from the weapon's tier/quality.
  - *Tier 1 (Rusty):* 0.9
  - *Tier 2 (Standard):* 1.0
  - *Tier 3 (Precision):* 1.25
- **$F_{dist}$ (Range Falloff):** Linear interpolation based on distance ($d$) in meters.
  - $$F_{dist} = \text{clamp}(1 - \frac{d - Range_{optimal}}{Range_{max} - Range_{optimal}}, 0.1, 1.0)$$
- **$A_{enemy}$ (Enemy Armor):** Flat integer resistance value.
  - *Swarm_Drone:* 0 Armor.
  - *Swarm_Tank:* 50 Armor.
- **$P_{pen}$ (Armor Penetration):** The percentage of enemy armor ignored (0.0 to 1.0).
  - *Standard Ammo:* 0.0 (0%)
  - *AP Ammo:* 0.75 (75%)

### B. Time-To-Kill (TTK) Targets

Using the formula above, we enforce the following TTK benchmarks to maintain tension:

| Enemy Type | HP | Armor | Player Weapon | Shots to Kill (Ideal) | TTK (ms) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Drone (Trash)** | 30 | 0 | SMG (15 dmg) | 2 | 200ms |
| **Hunter (Medium)** | 150 | 10 | Rifle (35 dmg) | 5 | 750ms |
| **Tank (Heavy)** | 1200 | 50 | Railgun (250 dmg) | 5 | 6000ms |
| **Tank (Heavy)** | 1200 | 50 | Rifle (35 dmg) | **Invulnerable** | N/A |

*Note: The "Invulnerable" state forces players to switch to Heavy Weapons or Stratagems, reinforcing the Logistics Loop (must craft AP ammo).*
