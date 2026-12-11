# Minicraft

A 2D tile-based survival, exploration, and crafting game built in Java Swing using a Model–View–Controller (MVC) architecture.

![Minicraft Gameplay](view/hud/resources/screenshot.png)

## Features

- **Procedural World Generation & Exploration**: Generates 15×22 tile regions with grass, water, deep water, sand edges, and stone clusters. Walking off the edge of a region seamlessly transitions into adjacent chunks via `ChunkManager`.
- **Resource Gathering & Regrowth**: Harvest resources from apple trees, stone, and water using `E`, and pick up or place terrain tiles with `Q`. Harvested resources like apple trees regrow over time.
- **Crafting & Inventory System**: Open the in-game menu (`C`) to browse crafting recipes, inspect your inventory, equip tools/items, eat apples to restore hearts, or drop items onto the ground.
- **Mobs & Combat**: Sheep and chickens spawn across regions (`MobSpawner`). Attack adjacent mobs with `E` to defeat them and collect dropped materials such as wool and fur.
- **Day/Night Cycle & Lighting**: A 180-second day/night cycle gradually plunges the world into darkness at night. Equipping a light source (`Lighter With Fire`) illuminates nearby tiles around the player.
- **HUD**: Displays player health as hearts (`HeartsHudLayer`) along with the crafting and inventory overlay.

## Controls

### Gameplay

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` or Arrow Keys | Move player (walk off map edge to enter a new chunk) |
| `E` | Attack adjacent mob or interact with/harvest facing resource |
| `Q` | Pick up current tile (or place equipped placeable tile) |
| `C` | Open / close the Crafting & Inventory menu |

### Crafting & Inventory Menu

| Key | Action |
| --- | --- |
| `W` / `S` | Navigate up / down |
| `I` | Switch between **Recipes** and **Inventory** tabs |
| `Enter` / `Space` | Craft selected recipe |
| `R` | Equip selected item (or consume an Apple to restore health) |
| `D` | Drop selected item from inventory |
| `C` | Close menu |

## Crafting Recipes

| Item | Ingredients |
| --- | --- |
| **Backpack** | 1× Fur, 2× Wool |
| **Iron Axe** | 1× Stone, 2× Wood |
| **Shield** | 3× Stone, 1× Wood |
| **WaterBottle** | 2× Sand, 1× Stone, 1× Wood |
| **Lighter With Fire** | 2× Wool, 2× Fur, 2× Wood |
| **Super Axe** | 1× Iron Axe, 1× Stone, 1× Fur |

## Project Structure

```text
.
├── Minicraft.java          # Application entry point and game wiring
├── model/                  # Game state, entities, items, recipes, and world generation
│   ├── Items/              # Equipable, resource, and placeable tile items
│   ├── TileTypes/          # Grass, Sand, Soil, Stone, Water, DeepWater tiles & factory
│   ├── extras/             # Enums for MobType, ResourceType, EquipmentSlot, etc.
│   ├── recipe/             # Crafting recipes and RecipeRegistry
│   └── worldengine/        # Procedural terrain generation pipeline
├── view/                   # Swing UI, renderers, window, crafting menu, and HUD
│   └── hud/
│       ├── resources/      # Sprite assets (.png) and gameplay screenshot
│       ├── features/       # Cucumber BDD .feature specifications
│       └── minicraft02160/ # JUnit & Cucumber step definition test sources
└── controller/             # Input handling, game loop, combat, mobs, day/night, chunks
    └── handlers/           # Resource interaction handlers (AppleTree, Stone, Water)
```

## Getting Started

### Prerequisites

- **Java Development Kit (JDK) 17 or higher** (`javac` and `java` on your `PATH`)

### Build & Run

#### macOS / Linux

```bash
mkdir -p out
javac -d out Minicraft.java $(find model view controller -name '*.java' -not -path 'view/hud/minicraft02160/*')
java -cp out:view/hud/resources org.minicraft02160.Minicraft
```

#### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path out | Out-Null
$sources = Get-ChildItem -Recurse -Filter *.java model, view, controller |
    Where-Object { $_.FullName -notmatch 'view[\\/]hud[\\/]minicraft02160' } |
    ForEach-Object { $_.FullName }
javac -d out Minicraft.java $sources
java -cp "out;view/hud/resources" org.minicraft02160.Minicraft
```
