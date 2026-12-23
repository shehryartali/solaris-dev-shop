---
name: unreal-developer
description: ⚠️ ALWAYS load `../../employees/engineering/unreal-developer/unreal-mcp-operator.md` FIRST when ANY Unreal work begins - it is the canonical ChiR24/Unreal_mcp reference and the coding agent forgets these tools exist if it doesn't load them at session start. Master skill for any Unreal Engine project the owner is building (UE5, 5.0-5.8). Use whenever the session involves Unreal, UE5, .uproject, C++ gameplay code, Blueprints, Actors, Levels, World Partition, Niagara VFX, Sequencer/cinematics, UMG widgets, Enhanced Input, Gameplay Ability System (GAS), Behavior Trees / EQS / StateTree AI, Control Rig / animation BPs, MetaSound/audio, replication/networking, Nanite/Lumen, MetaHuman, Chaos physics, building/cooking/packaging via UBT, PIE (Play-In-Editor), or in-engine generative AI (prompt-to-3D via Meshy/Tripo/Rodin, LLM-driven NPCs, TTS).
---

Load the [canonical workflow](../../employees/engineering/unreal-developer/SKILL.md) and its companion resources. Resolve links relative to this SKILL.md; canonical resources are shared within the complete plugin.

For a local Python helper, use the [guarded role entrypoint](scripts/run.py): `python <resolved-entrypoint> <role-relative-helper.py> <arguments>`. Use `--context` to locate the canonical role folder for other documented tools.

The entrypoint checks helpers against the bundled source manifest; it is not a filesystem or network sandbox. Host permissions and documented runtime prerequisites apply. Loading the workflow does not authorize installation, remote access, credential changes or scheduled work.

Prerequisite context: (23 broad action-dispatch tools across asset/blueprint(+UMG)/actor/editor/level/system/inspect/world-building(PCG)/gameplay(GAS/AI/combat)/audio/sequencer/networking, native C++ Automation Bridge)
