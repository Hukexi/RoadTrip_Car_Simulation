# RoadTrip Car Simulation — STM32 Personal Game

RoadTrip Car Simulation is Game 1 in the shared STM32 multi-game console project. It is a retro arcade-style pseudo-3D racing game built for the STM32 Nucleo-L476RG and a 240 × 240 ST7789 LCD. The player drives a car along a scrolling road, avoids obstacles, collects coins, chooses between different scenes and game modes, and uses a physical FSR pressure sensor to trigger a Nitro Boost.

This package is based on the original `Unit_4_1_Menu_Template`, but the main personal contribution is inside `game_1/`.

---

## Main Features

- **Pseudo-3D racing road** with moving lane markers, perspective road boundaries, roadside scenery and road-edge warnings.
- **Three selectable scenes**:
  - Forest
  - Desert
  - Coast
- **Two game modes**:
  - **Survival Mode**: keep driving, avoid obstacles, collect coins and maximise score.
  - **Challenge Mode**: drive towards the finish line; the progress bar appears and a finish gate is shown near the end.
- **Rolling card-style UI** for scene and mode selection, redesigned to match the shared group menu style.
- **Gameplay systems**:
  - joystick steering, acceleration and braking;
  - AABB collision detection;
  - three lives;
  - obstacle spawning;
  - coin collection and scoring;
  - pause and resume screen;
  - game over / win result screen.
- **Hardware interaction**:
  - FSR-triggered Nitro Boost;
  - seven-segment Nitro countdown;
  - three LEDs showing lives, crash feedback and finish-line chase effect;
  - sound effects buzzer;
  - second buzzer for low-volume scene background music.

---

## Hardware Platform

- **Board**: STM32 Nucleo-L476RG
- **Display**: ST7789V2 LCD, 240 × 240
- **Main input**: joystick + BTN2 + BTN3
- **Extra RoadTrip peripherals**:
  - FSR pressure sensor
  - single-digit common-cathode seven-segment display
  - three external LEDs
  - sound effects buzzer
  - background music buzzer

---

## Controls

### Group Menu

| Control | Action |
|---|---|
| Joystick left / right | Move between game cards |
| Joystick up / down | Switch focus between card and START button |
| BTN3 | Open game information or start selected game |

### RoadTrip Start Screen

| Control | Action |
|---|---|
| BTN3 | Start RoadTrip |
| BTN2 | Return to group menu |

### Scene and Mode Selection

| Control | Action |
|---|---|
| Joystick left / right or up / down | Scroll through cards |
| BTN3 | Confirm selected scene or mode |

### During Race

| Control / Sensor | Action |
|---|---|
| Joystick left / right | Steer the car |
| Joystick up | Accelerate |
| Joystick down | Brake / slow down |
| FSR pressure sensor | Trigger Nitro Boost if Nitro is available |
| BTN2 | Pause / resume game |

### Result Screen

| Control | Action |
|---|---|
| Joystick up / down | Choose PLAY AGAIN or RETURN MENU |
| BTN3 | Confirm selection |

---

## Pin Map Used by RoadTrip

| Peripheral | STM32 Pin(s) | Purpose |
|---|---|---|
| FSR pressure sensor | PA0 / ADC1_IN5 | Nitro trigger input |
| Sound effects buzzer | PB10 / TIM2_CH3 | Coin, crash, countdown, Nitro, win and game-over sounds |
| Background music buzzer | PA1 / TIM2_CH2 | Scene/menu background music |
| Seven-segment segment a | PC7 | Top segment |
| Seven-segment segment b | PC8 | Upper-right segment |
| Seven-segment segment c | PC9 | Lower-right segment |
| Seven-segment segment d | PC10 | Bottom segment |
| Seven-segment segment e | PC11 | Lower-left segment |
| Seven-segment segment f | PC12 | Upper-left segment |
| Seven-segment segment g | PD2 | Middle segment |
| Seven-segment COM | GND | Common cathode connection |
| LED 1 | PB6 | Life display / crash flash / win chase |
| LED 2 | PB8 | Life display / crash flash / win chase |
| LED 3 | PB9 | Life display / crash flash / win chase |
| BTN2 | PC2 | Back / pause / resume |
| BTN3 | PC3 | Confirm / start |
| Joystick X | PC0 / ADC1_IN1 | Horizontal movement |
| Joystick Y | PC1 / ADC1_IN2 | Vertical movement |
| USART2 TX/RX | PA2 / PA3 | Debug UART support through `printf` redirection |

> Note: the seven-segment display is configured for a common-cathode single digit. Each segment line should be connected through a suitable current-limiting resistor.

---

## Project Structure

```text
RoadTrip_GameWindow_Carousel_UI/
├── Core/                         # STM32CubeMX-generated HAL setup
├── Drivers/                      # STM32 HAL/CMSIS drivers
├── ST7789V2_Driver_STM32L4/      # LCD driver
├── Joystick/                     # Joystick driver
├── Buzzer/                       # PWM buzzer driver
├── PWM/                          # PWM helper driver
├── shared/                       # Shared group menu and button input system
│   ├── Menu.c / Menu.h
│   └── InputHandler.c / InputHandler.h
├── game_1/                       # RoadTrip personal game implementation
│   ├── Game_1.c / Game_1.h       # RoadTrip screens and top-level game flow
│   ├── RacingEngine/             # Main racing game logic
│   ├── Road/                     # Pseudo-3D road, scenery and road boundary logic
│   ├── Player/                   # Player car state, movement and drawing
│   ├── Obstacle/                 # Obstacle spawning, drawing and collision
│   ├── Sprites/                  # Sprite data for RoadTrip visuals
│   ├── NitroSensor.c / .h        # FSR input filtering and trigger detection
│   ├── SevenSeg.c / .h           # Seven-segment Nitro countdown
│   ├── RoadTrip_LED.c / .h       # LED lives, crash and win effects
│   ├── RoadTrip_Sound.c / .h     # RoadTrip sound effects
│   └── BGMusic.c / .h            # Non-blocking background music sequencer
├── game_2/                       # Other group game slot
├── game_3/                       # Other group game slot
├── CMakeLists.txt                # Project build configuration
├── CMakePresets.json             # Debug/Release CMake presets
└── Unit_4_1_Menu_Template.ioc    # STM32CubeMX configuration
```

---

## Main Code Modules

### `game_1/Game_1.c`
Controls the RoadTrip user flow:

1. RoadTrip title screen
2. scene carousel selection
3. mode carousel selection
4. countdown screen
5. gameplay loop
6. win/game-over screen

It also links the LCD, joystick, buttons, FSR, seven-segment display, LED effects and sound effects into one playable game loop.

### `game_1/RacingEngine/RacingEngine.c`
Implements the core racing logic:

- player speed and steering;
- obstacle and coin updates;
- scoring;
- lives and collision events;
- road-edge penalty;
- Challenge Mode progress;
- finish-line state;
- Nitro state and active countdown.

### `game_1/Road/Road.c`
Draws the pseudo-3D road and scene backgrounds. It also provides the road-boundary helper functions used to keep the car and obstacles aligned with the tapered road.

### `game_1/NitroSensor.c`
Reads the FSR through ADC, filters the signal and detects a stable press event using press and release thresholds.

### `game_1/SevenSeg.c`
Displays the active Nitro countdown on a single-digit seven-segment display. The display is normally blank, shows `5 → 4 → 3 → 2 → 1` while Nitro is active, briefly shows `0`, then turns off again.

### `game_1/RoadTrip_LED.c`
Controls three LEDs:

- number of lit LEDs represents remaining lives;
- crash causes a short flash;
- reaching the finish line starts a running-light chase effect.

### `game_1/RoadTrip_Sound.c` and `game_1/BGMusic.c`
Separate event sound effects from background music. Event sounds use PB10, while low-volume background music uses PA1 and is advanced by the TIM6 10 ms interrupt.

---

## Build and Flash

### Option 1: STM32CubeIDE / STM32Cube extension workflow

1. Open the project folder in STM32CubeIDE or VS Code with the STM32 extension.
2. Check that the target board is STM32L476RG.
3. Configure or import the CMake project.
4. Build the `Debug` configuration.
5. Flash the generated binary or ELF to the Nucleo board.

### Option 2: CMake preset workflow

From the project root:

```bash
cmake --preset Debug
cmake --build --preset Debug
```

Expected build output is generated under:

```text
build/Debug/
```

The executable target is named:

```text
Unit_4_1_Menu_Template
```

A `.bin` file is also generated after build by the post-build command in `CMakeLists.txt`.

---

## Demonstration Guide

A clear demo sequence is:

1. Power the STM32 board and wait for the shared menu.
2. Select **RoadTrip car simulation** from the game carousel.
3. Start the RoadTrip title screen with BTN3.
4. Select one scene: Forest, Desert or Coast.
5. Select one mode: Survival or Challenge.
6. Show normal driving with joystick steering, acceleration and braking.
7. Collect coins and avoid obstacles.
8. Press the FSR to trigger Nitro Boost:
   - car speed increases;
   - flame animation appears behind the car;
   - the car becomes temporarily invincible;
   - seven-segment display counts down;
   - Nitro sound effect plays.
9. Show LED life display and crash feedback.
10. In Challenge Mode, reach the finish gate and show the LED chase plus win screen.

---

## Important Implementation Notes

- The game uses a self-contained `Game1_Run()` loop rather than a simple frame callback. It returns to the shared menu when the player chooses to exit.
- `TIM6` is started in `main.c` and used as a 10 ms scheduler for background music through `BGMusic_Tick()`.
- RoadTrip drives PB6, PB8 and PB9 LEDs directly as GPIO outputs. TIM4 PWM is not started for these LEDs in the current RoadTrip version to avoid pin conflicts.
- The FSR Nitro trigger uses ADC channel 5 on PA0 with thresholding and debounce-style stability checks.
- The HUD shows score, speed, lives and remaining Nitro uses. The physical seven-segment display shows only the active Nitro time countdown.
- The uploaded project may contain an existing `build/` folder. It is generated output and can be deleted and rebuilt from source if needed.

---

## Personal Contribution Summary

This personal game contribution focuses on turning the shared STM32 menu template into a complete embedded racing game. The key work includes:

- designing the RoadTrip racing gameplay loop;
- implementing pseudo-3D road rendering and scene-specific visuals;
- adding Survival and Challenge modes;
- adding coins, obstacles, collision detection, score and lives;
- redesigning scene/mode selection into a rolling carousel style consistent with the group menu;
- integrating multiple physical peripherals into meaningful gameplay events;
- making the Nitro Boost the central hardware interaction through FSR input, LCD flame animation, seven-segment countdown, LED feedback and sound effects.
