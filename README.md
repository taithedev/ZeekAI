# ZeekAI — by Zuzify

Creature navigation and procedural animation toolkit for Unity VR and GTAG-style fangames.

**Version:** 1.2.0 preview • **Target:** Unity 2021.3 LTS through Unity 6 • **Networking:** optional Photon PUN 2 and Voice

## Download

The V1.2 archives have been prepared locally but have not yet been uploaded. After upload, the release workflow verifies the archives, commits the source and publishes a prerelease. Download from [Releases](https://github.com/taithedev/ZeekAI/releases) or the repository root.

- `ZeekAI-1.2.unitypackage` — importable Unity package
- `ZeekAI-1.2-Source.zip` — full source and documentation

## Features

- 14 AI modes: Normal, Weeping Angel, Hearing Only, Vision Only, Hybrid, Patrol, Wander, Guard, Stalker, Ambush, Flee, Custom, Proximity and SearchAndPatrol.
- Collision-checked direct movement, runtime grid A*, custom baked graphs and Unity NavMesh path integration.
- Configurable walk/chase speed, acceleration, braking, runtime speed multiplier, pause/resume, steering, vision, gaze, sound and VR hand contact.
- Optional PUN 2 master-client simulation and remote interpolation; optional opt-in voice loudness detection, not raw audio recording.
- Procedural two-bone IK, limb placement, terrain adaptation, configurable gait, body animation and freeze poses.
- Simple, Pro and Master editor workspaces, custom profiles, Project Settings and an offline demo.

## What's new in 1.2

- Path shortcut smoothing, movement substeps, braking and blocked-route recovery.
- Runtime search keeps the previous route while replanning; path completion status is available in the inspector.
- Hearing investigates the original sound location.
- Photon packet timeout and rotation/gaze validation.
- Procedural step event authority and remote audio options.
- Existing Unity asset GUIDs preserved.

## Getting started

1. Import the Unity package with Assets > Import Package > Custom Package, or extract the source ZIP into your Unity project root. Do not import both.
2. Open Tools > Zuzify > ZeekAI Studio and create the offline demo, or set up your monster and player prefabs.
3. Assign the player's VR head and ground proxy to ZeekTarget. Configure floor and wall colliders and masks.
4. Choose an AI mode and navigation backend. Runtime Grid does not require a bake.
5. Open Tools > Zuzify > ZeekAI Animation Studio for procedural rig configuration.
6. Global options: Edit > Project Settings > Zuzify > ZeekAI.
7. Optional multiplayer: install PUN 2 and follow the included networking documentation.

## Compatibility and limitations

Preview source release: archive checks were performed, but Unity compilation, multiplayer, headset performance and cross-version compatibility have not been verified. No-bake navigation is bounded by collision queries and search budgets, not universal traversal. Photon is optional, and the master-client architecture is not cheat-proof. Procedural motion may need custom rig tuning. No claim of better performance than Unity NavMesh has been benchmarked.

## Archive integrity (SHA-256)

```
79da96ca15eb0c1e8d0e9b2c6b3f06657cc43d8f8407535993135a519e1c2dcd  ZeekAI-1.2.unitypackage
fa70e35f84630a8f22ca2b7ddaab5c4c2b4d36f11701ef584c1f95eb2aca787b  ZeekAI-1.2-Source.zip
```

Full documentation is included in the source ZIP under Assets/ZeekAI/Documentation.

Developed by Zuzify. License terms have not yet been specified.
