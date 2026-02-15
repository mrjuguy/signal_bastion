# AI: Behavior & Sensory Specifications

Defines the logic for automated citizens (Mules/Commanders) and the adaptive "Swarm" AI.

## 1. The "Mule" Logistics Logic

- **States:** IDLE, FETCH, DELIVER, BLOCKED, RETREAT.
- **Pathfinding:** A* with dynamic cost updating. Buildings = Infinite Cost. Enemy Proximity = High Cost.
- **Edge Case: 100% Path Blockage:**
  - Mule waits for 5 seconds.
  - If path remains blocked, Mule triggers Alert_Player("Logistics Jammed").
  - If Panic_State triggered (Enemies within $3m$), Mule drops crate and moves to nearest "Safe Zone" (Command Core).

## 2. The "Swarm" Sensory Cones

Enemies do not "cheat" for player location; they use sensory data.

### A. Heat Detection

- **Detection Radius:** $R = \sqrt{Heat\_Generated} \times 2$.
- **Logic:** A turret firing at 100% heat has a detection radius of $20m$. A cooled turret at 10% heat has a radius of $6.3m$.

### B. Signal Tracking

- **Detection:** Global. The Swarm spawns at the perimeter and moves toward the highest $S_{total}$ concentration.
- **Targeting Priority:**
  - Active Weapons (High Heat).
  - Power Relays (Logistics Snapping).
  - Citizens (High Bio-Sign).

## 3. Evolutionary Adaptation (The Counter-Play)

- **Data Analysis:** Every 5 minutes, the AI calculates the $DamageType\_Ratio$.
- **Mutation Trigger:** If $Damage_{Fire} > 60\%$ of total damage taken, next wave gains Thermal_Chitin (+40% Fire Resistance).
- **Strategic Response:** If the player stays in Top-Down view for $>80\%$ of a wave, the AI increases "Flyer" spawns to target the player's physical Commander unit, forcing a transition to 3rd-person.
