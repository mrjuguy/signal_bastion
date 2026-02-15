# Project Signal Bastion: Master Instructions

## 1. The Golden Rule

Every agent action must begin by scanning the `/docs` directory. No code, assets, or logic may be proposed that contradicts the "Integers" and "Formulas" defined in the Master Production Specification.

## 2. Quantitative Enforcement

- **No Adjectives**: If a task mentions "fast," "strong," or "efficient," the agent must immediately consult `docs/systems/ECON_Master_Formulas.md` to find the corresponding integer or formula.
- **Formula Priority**:
  - XP must follow the exponential curve: $$XP(L) = \sum_{n=1}^{L-1} \lfloor n + 300 \cdot 2^{n/7} \rfloor$$
  - Reliability must follow the Jam Rate: $$J = B_{jam} \times (1 - \frac{S_{ballistics}}{100}) \times (1 + (1 - P_{purity}))$$

## 3. Spatial & Technical Constraints

- **Grid Lock**: All buildings must adhere to the 2m/4m grid defined in `docs/technical/TECH_System_Architecture.md`.
- **Performance Budget**: No asset or VFX may be added that exceeds the 1.5M triangle view-frustum limit or the instruction counts defined in `docs/production/ASSET_Manifest.md`.
- **Networking**: All state-critical variables (XP, Resources) are Server-Authoritative. Movement and Projectiles use Client-Side Prediction.

## 4. Documentation Hand-off (Sharding)

- **Technical Tasks**: Refer to `/docs/technical/`.
- **Math/Balancing Tasks**: Refer to `/docs/systems/`.
- **UI/Strings**: Refer to `/docs/technical/localization/`.
- **Creative/Lore**: Refer to `/docs/design/`.

## 5. Implementation Protocol

Before submitting code:

1. **Verify Collision**: Check the Collision Matrix in `TECH_System_Architecture.md`.
2. **Verify Strings**: Ensure all UI text uses keys from `strings_en.json`.
3. **Adversarial Pass**: "Will this formula break at Level 99?" If yes, recalibrate.
