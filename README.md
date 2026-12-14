# Treasure Hunt

A 2D top-down adventure game built with Python and Pygame. Pick a digger, explore the island, mine treasure, carry it home and upgrade at the shop through three levels.

Year 1 course project at Chulalongkorn University (Nov 2024), by team Sam Tua Baht (3 members). I wrote the game code.

![Title screen](screenshots/title.jpg)

| Island | Snow area | Desert area |
| --- | --- | --- |
| ![Island](screenshots/world.jpg) | ![Snow area](screenshots/snow-area.jpg) | ![Desert area](screenshots/desert-area.jpg) |

## Download

Windows build (.exe): [Google Drive](https://drive.google.com/file/d/1EsuRwGFjCxd6XEuN_Hfm2XsGM4QSUspt/view?usp=sharing)

## How to play

| Key | Action |
| --- | --- |
| Arrow keys | Move |
| Left Shift | Sprint (uses energy) |
| Enter | Dig at the mine |
| E | Use the energy station, the shop or your house |
| Esc | Quit |

1. Choose one of three diggers on the start screen.
2. Dig at the mine until your backpack is full.
3. Take the treasure home, then go to the shop to reach the next level.
4. Refill energy at the energy station when it runs low.
5. Finish all three levels to win.

## Run from source

Requires Python 3 and Pygame.

```bash
pip install pygame
python main.py
```

The game runs at 1920×1080 on Windows and 1920×1200 on macOS.

## How it works

| File | What it does |
| --- | --- |
| `main.py` | Game loop, start screen and character selection |
| `map.py` | Builds the world from layered CSV tile maps; camera that follows the player and draws sprites sorted by depth |
| `entity.py` | Movement and hitbox collision, checked one axis at a time |
| `journey.py` | Player input, sprint energy and directional animations (idle, walk, attack) |
| `dig.py` | Mining progress, levels and the backpack display |
| `display.py` | On-screen UI: energy bar, job list, minimap and hints |
| `loadingscreen.py`, `pick.py` | Title screen with fade, and the digger picker |
| `settings.py` | Screen size per operating system, tile size and hitbox offsets |

The map is made of four CSV layers (boundaries, grass, objects and entities) on a 64 px grid. Each layer becomes Pygame sprites, and the obstacle sprites drive collision.
