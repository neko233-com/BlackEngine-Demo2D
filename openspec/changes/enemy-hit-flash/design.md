## Context

Projectiles, orbits and charms already share a single damage gate. Dead enemies leave the live list at the end of combat resolution.

## Goals / Non-Goals

Use the simulation clock for a short, repeatable flash without changing gameplay or adding GPU dependencies.

## Decisions

Refresh flash to six only inside the accepted damage path. Age previously active flashes on each play step, before new hits. Copy retained defeats deeply, oldest first, bounded to 96 entries. Keep them out of targeting and collision lists. Paint through the enemy mask rather than tinting its bounding box.

Reserve three integer IDs for every tick, enough for a full wave. No random draws or global counters are needed. Composite white over the live sprite or (for defeats) the background, using two white frames followed by four descending levels.

## Risks / Trade-offs

Flash snapshots require extra bounded storage. Restart rather than transplanting pre-change saves. Software evidence is not a GPU or device verification.
