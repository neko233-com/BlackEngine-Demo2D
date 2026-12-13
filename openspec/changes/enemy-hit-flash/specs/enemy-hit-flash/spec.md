## ADDED Requirements

### Requirement: Damage feedback clock
The game SHALL show six simulation ticks of white feedback for actual damage without changing hit triples, RNG, collision, rewards or target selection.

#### Scenario: Surviving enemy
- **WHEN** a projectile, orb, Arc, Echo or Bloom damages a surviving enemy
- **THEN** its flash starts or refreshes at six, follows that enemy and counts down to zero

#### Scenario: Defeat
- **WHEN** a hit removes an enemy
- **THEN** store its final position, kind and flash in a separate visual list, expire it after six ticks and evict the oldest on overflow past 96

#### Scenario: Snapshot lifecycle
- **WHEN** the simulation pauses, accepts a choice or redraws
- **THEN** feedback does not age or mutate prior snapshots, and restarting clears it

#### Scenario: Tracking repeated damage
- **WHEN** multiple enemies spawn during one wave
- **THEN** each spawned enemy has a distinct, positive, replay-stable identity preserved through snapshots and defeat without adding fields to the hit buffer

### Requirement: Software silhouette
The offline renderer SHALL turn the damaged character white within its existing silhouette.

#### Scenario: Shape and layer order
- **WHEN** a flashing enemy or defeat is visible
- **THEN** its head and body flash at 100%, 100%, 80%, 60%, 40%, 20% without painting the empty corners of its bounding box or overwriting the player mask

#### Scenario: Offline evidence
- **WHEN** the RGB frame is saved for inspection
- **THEN** the PNG uses standard uppercase IHDR, IDAT and IEND chunks and encodes all three channels without changing white pixels
