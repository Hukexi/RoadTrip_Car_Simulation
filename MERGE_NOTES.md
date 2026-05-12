# Menu integration notes

## What changed
- Kept the teacher template as the host project.
- Moved the racing game into `game_1/` as a callable module.
- Added game selection names:
  - Game 1: RoadTrip car simulation
  - Game 2: Super Mario Run
  - Game 3: game3
- Added a Game 1 start screen, countdown, gameplay loop, game-over screen, replay, and return-to-menu flow.
- Left a dedicated `run_scene_select_placeholder()` hook in `game_1/Game_1.c` so scene selection can be added later without changing the menu architecture.

## Controls
- Home menu: joystick UP/DOWN + BT3 select.
- Game 1 start page: BT3 start, BT2 back to menu.
- Game 1 gameplay: joystick drive, BT2 return to menu.
- Game 1 game-over: BT3 replay, BT2 return to menu.
