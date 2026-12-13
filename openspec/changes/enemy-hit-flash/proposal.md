## Why

Damage can be hard to see when multiple enemies overlap or a defeat removes a target immediately.

## What Changes

- Show white silhouettes on damage and retain a brief visual echo on defeat.
- **BREAKING**: add an explicit remaining tick count to enemy literals and a separate defeat list to game snapshots.

## Capabilities

### New Capabilities
- `enemy-hit-flash`: deterministic, bounded hit feedback for the simulation and offline renderer.

### Modified Capabilities
None.

## Impact

The standalone demo owns state, software drawing, tests and usage notes. Consumers of the changed snapshot shape must rebuild. GPU adapters are maintained in BlackEngine.
