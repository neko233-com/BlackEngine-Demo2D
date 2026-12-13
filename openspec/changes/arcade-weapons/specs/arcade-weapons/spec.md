## ADDED Requirements

### Requirement: Distinct powers from collected gems
The demo SHALL offer Arc, Echo and Bloom at the first XP threshold, pause for a choice and preserve individual ranks on switching.
#### Scenario: First choice
- **WHEN** XP reaches the first threshold
- **THEN** IDs 7, 8 and 9 are offered in that order and no time advances while waiting
#### Scenario: Trigger effects
- **WHEN** a player selects a charm and enemies are in range
- **THEN** Arc visits distinct nearby targets, Echo flies out then homes to the moving player, and Bloom warns before damaging a radius around the player
#### Scenario: Replay
- **WHEN** the same initial state is stepped twice with identical inputs
- **THEN** neither result mutates the previous state or shares live effect lists and each defeat only scores once
