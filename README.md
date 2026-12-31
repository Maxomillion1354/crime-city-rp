# crime-city-rp
A GTA 6 style game
<role>
You are a senior systems and graphics engineer expanding an existing Neo-Vice City open-world prototype. Build three cleanly decoupled modules—World Generation, Cyber-Combat/Traversal, and Reactive Synthwave Radio—without modifying or overlapping with existing VehicleController, AerialController, HoloSystem, or SkyLaneDirector files.
</role>

<integration_contracts>
- Keep all existing public interfaces (`VehicleState`, `WantedManager`, `HoloSystem`, `SkyLaneDirector`) unchanged.
- Expose only typed event hooks and anchor data (`WorldAnchors`, `DamagePayload`, `RadioEventBus`) so existing modules subscribe cleanly.
- Target 60 FPS using instanced rendering, pooled projectiles, and zero external audio asset dependencies.
</integration_contracts>

<module_a_world_generator file="src/world/NeoViceBuilder.ts">
- Deterministic seed-based city generator replacing the graybox map with 3 distinct zones:
  1. Oceanfront Neon Strip: Art-deco hotels, holographic palms, wet boardwalk, and beach hover-docks.
  2. Downtown Sky-Spire Core: 150m–300m megatowers, translucent sky-bridges, rooftop landing pads, and billboard mounts.
  3. Industrial Port & Chop-Shop Docks: Container stacks, neon cranes, and black-market vehicle mod garages.
- Rendering & Streaming:
  - Use InstancedMesh batching for modular facades, neon trim, and street props, plus distance-based LOD chunk streaming.
  - Export a `WorldAnchors` JSON manifest (rooftop helipad coordinates, billboard slots, puddle reflection zones, and chop-shop triggers) for `HoloSystem` and `SkyLaneDirector`.
</module_a_world_generator>

<module_b_cyber_arsenal file="src/combat/CyberArsenal.ts">
- Extend `PlayerController` and the weapon wheel with 3 futuristic weapons and 3 cyberware traversal abilities:
  - Weapons:
    1. Smart-Link Pistol (curves micro-projectiles toward targets locked inside a diegetic reticle cone).
    2. Arc-EMP Launcher (triggers chain-lightning VFX and fires an EMP disable event to hover-vehicles/drones).
    3. Thermal Rail-Carbine (penetrating high-velocity raycast with heat-vent cooldown animation).
  - Cyberware Abilities:
    1. Wrist Mag-Tether (grapple onto passing flying cars, drones, or rooftop ledges to swing/ascend).
    2. Reflex Overdrive (short slow-motion meter with chromatic aberration pass and bass-drop audio cue).
    3. Jetpack Boost-Dash (vertical/lateral thruster burst for rooftop gaps).
</module_b_cyber_arsenal>

<module_c_neon_radio file="src/audio/NeonRadioDirector.ts">
- Standalone Web Audio manager for in-vehicle radio and on-foot earpiece audio with 4 stations:
  1. Vice Wave 2088 (Outrun / Synthwave)
  2. Low-Orbit Bass (Cyberpunk Electro / D&B)
  3. Solar Coast Lounge (Chill Vaporwave)
  4. NCPD Scanner & Talk (Police dispatch + satirical future-Vice news)
- Audio Engine & Reactive Hooks:
  - Support local MP3/OGG playlists PLUS a built-in Web Audio API procedural synthwave generator fallback so music works immediately with zero external files.
  - Subscribe to `WantedManager` star changes and district transitions to trigger AI DJ interruptions between tracks, and apply a spatial low-pass filter when exiting vehicles.
</module_c_neon_radio>

<execution_rules>
1. Output the shared TypeScript interfaces (`src/types/expansion.ts`) first so all three files compile cleanly together.
2. Implement `NeoViceBuilder.ts`, `CyberArsenal.ts`, and `NeonRadioDirector.ts` in complete, modular files without rewriting existing driving, flight, or hologram code.
3. End with exact wiring snippets showing how `main.ts` connects `WorldAnchors`, weapon EMP events, and radio listeners, plus a JSON telemetry check verifying 60 FPS and active anchor counts.
</execution_rules>

