# 11. Routing Algorithm — 0b51da59

**Algorithm:** Custom A* on 3D grid (lat × lon × alt) discretized to 50 m × 50 m × 30 m cells
**Cost function:** distance + battery_cost + wind_penalty + density_penalty

## Constraints
- Must stay within VLOS of authorized observer location (v1)
- Altitude 100-400 ft AGL
- Must avoid all NFZ polygons (FAA UAS Facility Maps + custom local NFZs)
- Wind > 25 kts at any waypoint → re-route or abort
- Battery margin >= 30% at destination + RTL

## Invariants (property-based tested)
- Generated path never crosses NFZ polygons (PROPERTY: ∀ wp in path, not in any NFZ)
- Generated path altitude in [100, 400] ft AGL (PROPERTY)
- Sum of leg energies ≤ 70% of battery capacity (PROPERTY)

## Tests
- Property: route(NFZ-bounded city) never produces NFZ-crossing path
- Property: route(start, dest, wind) always satisfies battery margin
- Unit: A* terminates within N node-expansions for a 5 km grid
- Integration: routing → flight execution end-to-end on SITL simulator

## Fallback
- Decline order; notify dispatcher; suggest customer pickup