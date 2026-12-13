## Context
The demo clones GameState before every step. Enemy order and fixed ticks are deterministic.
## Decisions
Use a copied charm state, not globals. Reserve 7/8/9 for chaining, return flight, and a delayed close-range pulse. Preserve upgrade IDs 1..6 and normal projectile/orbit damage. Resolve all contacts through the same lethal guard and hit stream. Output at most 14 extra effect points for renderer adapters.
## Risks
Restart after changing layouts; old snapshots are incompatible. The release template remains pinned until this repo has a published commit.
