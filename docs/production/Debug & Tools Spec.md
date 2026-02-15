# DEV: Debug Console & QA Hooks

These commands are exposed in the `dev_console` for automated TEA testing and manual balancing.

| Command | Syntax / Parameters | Effect |
| :--- | :--- | :--- |
| `set_signal` | `float (0-100)` | Sets current transmission progress. |
| `set_biome` | `biome_id` | Instantly swaps Environmental_Modifiers for testing. |
| `spawn_citizen` | `vocation, lvl` | Spawns a citizen at Command Core. |
| `give_res` | `res_id, qty` | Adds resources to vault. |
| `wave_trigger` | `tier (1-3)` | Forces swarm spawn. |
| `noclip` | `none` | Tactical POV flight mode. |
| `show_collision` | `none` | Visualizes the Collision Matrix layers in-game. |
| `set_heat` | `float (0-100)` | Force-sets a building's heat level to test occlusion. |
| `time_scale` | `float (0.5-5.0)` | Simulation speed control. |
