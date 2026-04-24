# SPLIT FATE

A split-screen co-op action-RPG built in **Godot 4.6** where two players share one keyboard and fight through parallel timelines simultaneously.

---

## Concept

Two warriors — **Ren** (Past) and a future-echo counterpart — are trapped in diverging timelines. One player controls the Past timeline; the other controls the Future. Both timelines are rendered side-by-side in real time. What one player does can ripple across time — puzzles require coordination across both screens to solve.

A **Sync Meter** tracks how in-tune the two timelines are. It charges when both players occupy the same room index and decays when they drift apart. High sync unlocks cooperative abilities and story beats.

---

## Features

- **True split-screen co-op** — each viewport has its own independent `World2D` so physics, collisions, and entities are fully isolated between timelines
- **Shared keyboard, two players** — Past uses WASD controls; Future uses arrow keys; no gamepad required (controller support included)
- **Sync Meter** — cross-timeline mechanic that rewards coordination
- **Dialogue system** — JSON-driven cutscenes with speaker portraits (Solen, Mira, and more)
- **Room-based world** — declarative room definitions with doors, enemies, NPCs, and environmental colors; boss room at the end of each area
- **Enemy roster** — Orcs, Skeleton Archers, Armored Enemies, Werebears, Werewolves, Knights, and more
- **Boss encounters** — Demon King with full animation set (idle, walk, light/heavy attack, hurt, death, victory)
- **Gear puzzle system** — TimeLink gear pieces that must be collected across both timelines to progress
- **Echo Communicator** — mid-stage trigger that lets players communicate across time

---

## Controls

| Action       | Past (Player 1) | Future (Player 2) |
|--------------|-----------------|-------------------|
| Move         | `W A S D`       | Arrow Keys        |
| Attack       | `Space`         | `Enter`           |
| Heavy Attack | `Q`             | `,`               |
| Dash         | `Shift`         | `/`               |
| Interact     | `E`             | `.`               |
| Advance Dialogue | `Space`     | `Enter`           |

---

## Getting Started

**Requirements:** [Godot 4.6](https://godotengine.org/)

```bash
# Clone the repo
git clone https://github.com/STRYKE00/SPLIT_FATE.git
cd SPLIT_FATE

# Open in Godot editor
godot --path .

# Or run the main menu directly
# Press F5 in the editor
```

To jump straight into gameplay:
```bash
godot --path . scenes/Main.tscn
```

To reimport assets without launching the window:
```bash
godot --path . --headless --quit
```

> The `.godot/` cache directory is gitignored. On first run, let the editor (or a headless import) regenerate it.

---

## Project Structure

```
SPLIT_FATE/
├── scenes/
│   ├── Main.tscn              # Core split-screen gameplay scene
│   ├── main_menu.tscn
│   ├── prologue.tscn
│   ├── characters/            # Player and NPC scenes
│   └── characters/Enemies/    # Enemy scenes
├── scripts/
│   ├── Main.gd                # Split-screen viewport setup, room management
│   ├── PlayerBase.gd          # Shared player logic (state machine, combat, dash)
│   ├── EnemyBase.gd
│   └── Room.gd                # Procedural room builder
├── autoloads/
│   ├── GameState.gd           # Puzzle flags, room index, input map setup
│   ├── TimelineManager.gd     # Cross-timeline event bus + Sync Meter
│   ├── DialogueManager.gd     # JSON dialogue loader
│   └── AudioManager.gd
├── assets/
│   └── Character/             # Sprite sheets (Ren, Solan, Mira, Demon King, Enemies)
├── data/
│   └── dialogue/              # JSON dialogue scripts
└── docs/
    └── prds/                  # Design documents
```

---

## Architecture Notes

- Each viewport gets its own `World2D` — players in different timelines cannot collide with each other
- All cross-system communication goes through `TimelineManager` signals
- Input actions are registered at runtime in `GameState._setup_input_map()` using the `past_<verb>` / `future_<verb>` naming convention
- Room content is defined as dictionaries in `Main.gd._define_rooms()` — no per-room scene files

---

## Built With

- [Godot 4.6](https://godotengine.org/) — GDScript, `gl_compatibility` renderer
- [Jolt Physics](https://github.com/godot-jolt/godot-jolt) — 3D physics engine (used for 2D Jolt integration)
- [Dialogue Manager addon](https://github.com/nathanhoad/godot_dialogue_manager) — dialogue autoload

---

## License

This project is currently unlicensed. All rights reserved.
