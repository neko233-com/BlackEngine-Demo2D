## Context
Make fifty different arcade powers playable, not stat variations.
## Goals / Non-Goals
Retain Arc/Echo/Bloom, expand deterministic projectiles, selection, effects and combat tests.
## Decisions
Main owns snapshot, selection, shared spell API and damage. Parallel contributors own independent spell sets (10–25, 26–41, 42–56), tests and guide fragments. Simulation time only.
## Risks / Trade-offs
Reject unsupported assets explicitly. No change to existing project files.
