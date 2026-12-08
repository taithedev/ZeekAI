# ZeekAI — by Zuzify

Creature navigation and procedural animation toolkit for Unity VR and GTAG-style fangames.

**Version:** 1.1.0 preview • **Target:** Unity 2021.3 LTS through Unity 6 • **Networking:** optional Photon PUN 2 and Voice

## Download

The release files are being prepared for this repository. Once the two original V1.1 archives have been uploaded, download them from [Releases](https://github.com/taithedev/ZeekAI/releases) or the repository root.

- `ZeekAI-1.1.unitypackage` — importable Unity package
- `ZeekAI-1.1-Source.zip` — full source and documentation

## Features

- 12 AI modes: Normal, Weeping Angel, Hearing Only, Vision Only, Hybrid, Patrol, Wander, Guard, Stalker, Ambush, Flee and Custom.
- Collision-checked direct movement, runtime grid A*, custom baked graphs and Unity NavMesh path integration.
- Configurable walk/chase speed, acceleration, steering, vision, gaze, sound and VR hand contact.
- Optional PUN 2 master-client simulation and remote interpolation; optional opt-in voice loudness detection, not raw audio recording.
- Procedural two-bone IK, limb placement, terrain adaptation, configurable gait, body animation and freeze poses.
- Simple, Pro and Master editor workspaces, custom profiles, Project Settings and an offline demo.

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
11730a24aaadf3fcbb5adec26a634d7f0e12dc5934fe04656e2fecaf391c24d2  ZeekAI-1.1.unitypackage
6921b9dcf2c1091dc1044451e38c5376008dc0668c4def875e8d6454a74ea4d1  ZeekAI-1.1-Source.zip
```

Full documentation is included in the source ZIP under Assets/ZeekAI/Documentation.

Developed by Zuzify. License terms have not yet been specified.
