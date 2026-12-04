
This page explains how the game works, in enough detail that someone else could pick up the project and change or extend it. Section 11 lists every source file.

### Contents

1. [System Overview](#1-system-overview)
2. [Coordinate Systems](#2-coordinate-systems)
3. [Main State Machine](#3-main-state-machine)
4. [Maze](#4-maze)
5. [Pac-Man Movement and Wall Collision](#5-pac-man-movement-and-wall-collision)
6. [Pellets and Scoring](#6-pellets-and-scoring)
7. [Ghost AI](#7-ghost-ai)
8. [Frightened Mode, Lives and Levels](#8-frightened-mode-lives-and-levels)
9. [Graphics](#9-graphics)
10. [Inputs](#10-inputs)
11. [File Descriptions](#11-file-descriptions)
12. [Building the Project](#12-building-the-project)

---

### 1. System Overview

```mermaid
flowchart TD
    IN["Inputs"] --> GL["Game logic"]
    GL <--> GC["Ghost AI"]
    GL --> FB["Frame buffer"]
    GL --> SPR["Sprites"]
    GL --> HEX["Score display"]
    FB --> VGA["VGA monitor"]
    SPR --> VGA
```

Most of the design lives in the top module, `vga_driver_to_frame_buf.v`. It has the main state machine, all of the game state logic, the maze drawing, and the final color selection. The parts we reuse are split into their own modules: the maze ROM, the ghost controller (one module, `ghost_controller.v`, instantiated four times, once for each ghost), one module per sprite, and the score display.

The picture on the screen is built from two layers:

- **Background layer.** The maze walls, pellets, and the win or game-over text are drawn into the 160×120 frame buffer once per frame.
- **Sprite layer.** Pac-Man, the ghosts, and the life hearts aren't stored in memory at all. Each sprite module looks at the pixel the monitor is drawing right now and outputs a color if that pixel is part of its sprite. This is how the sprites get the full 640×480 resolution.

---

### 2. Coordinate Systems

The design uses three different coordinate systems:

| System | Size | Used for | Conversion |
|---|---|---|---|
| Screen pixels | 640 × 480 | VGA scan position (`x`, `y`) and sprite drawing | virtual pixel × 4 |
| Virtual pixels | 160 × 120 | Frame buffer and character positions (`pacman_x_pos`, `ghost_x_pos`, ...) | – |
| Tiles | 20 × 15 | Maze, pellets, and ghost targeting | virtual pixel ÷ 8 (`>> 3`) |

Each tile is 8×8 virtual pixels (32×32 on the screen). Pac-Man and the ghosts are also 8×8 virtual pixels, so each character is exactly one tile. A character is lined up with a tile when the lowest three bits of its x and y positions are both zero.

**Display orientation.** The game is meant to be played with the monitor turned to portrait, like an arcade cabinet. The VGA signal itself is a standard 640×480 landscape image, so the code works in landscape coordinates, and the picture is rotated 90° clockwise on the portrait screen. That means directions in the code are different from directions on the screen:

| Direction in the code | Direction on screen (as played) |
|---|---|
| Up (`00`, y decreasing) | Right |
| Down (`01`, y increasing) | Left |
| Left (`10`, x decreasing) | Up |
| Right (`11`, x increasing) | Down |

**Note:** When this page says "up," "down," "left," or "right," or gives tile positions, it means the direction in the code. The photos show the game the way it's played, on the portrait screen.

---

### 3. Main State Machine

```mermaid
flowchart TD
    S["START"] -->|SW9 on| C["CLEAR"]
    C --> D["DRAW_WALL"]
    D --> W["Wait for frame"]
    W --> M["MOVE"]
    M --> D
    D -->|won or lost| G["GAME_OVER"]
```

| State | What it does |
|---|---|
| `START` | Waits for SW9 to be turned on. |
| `CLEAR` | Writes black to all 19,200 frame buffer pixels. |
| `DRAW_WALL` | Draws the whole maze into the frame buffer, one pixel per clock cycle (19,200 cycles, about 0.38 ms). |
| `SYNC_HIGH`, `WAIT`, `SYNC_LOW` | Shown as "Wait for frame" in the diagram. These wait for the next vertical sync pulse, which comes once per frame. |
| `MOVE` | Lasts one clock cycle. All of the game logic updates here. |
| `GAME_OVER` | Reached after the frame with the win or game-over text is drawn. The game stops updating. |

Since `MOVE` happens once per frame, the game logic runs at 60 Hz. We call this the **frame tick**. Every timer in the game counts frames, so 60 frames is 1 second. The level, lives, and win/lose status are registers (`level`, `lives`, `game_won_active`, `game_over_active`) that get updated in `MOVE`.

---

### 4. Maze

Both mazes are stored in `tilemap_rom.v` as a `case` statement, with one 20-bit value for each of the 15 rows. A `1` is a wall and a `0` is an open path. You give it a level and a tile position, and it outputs `is_wall`. Since the ROM is combinational logic instead of block RAM, we can make as many copies as we need. The top module uses 17 copies (8 for Pac-Man's collision checks and 9 for drawing walls), and each ghost controller uses 8 more.

| Level 1 | Level 2 |
|---|---|
| ![Level 1 tile map](https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/map_1.jpg) | ![Level 2 tile map](https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/map_2.jpg) |

*Tile maps of both levels on the 20×15 grid, using the same tile coordinates as `tilemap_rom.v`. The maps show walls, pellets, power pellets and the starting positions of Pac-Man and the ghosts. On our portrait monitor, the game appears rotated 90° clockwise from these maps.*

**Drawing the walls.** When the top module draws a wall tile, it checks the 8 tiles around it. Each 8×8 tile is split into four 4×4 corners, and each corner gets a pattern that only draws an outline on the edges facing an open path. That's what gives the walls their rounded arcade look. Level 2 adds a second pattern that fills in the walls.

**Warp tunnel.** The open column at x = 9 runs off the top and bottom edges of the maze, so those two edges behave as if they were connected. When Pac-Man or a ghost reaches y = 0, its y position is set to 110 (the bottom edge), and when it reaches y = 111, it is set to 1. Only the y axis wraps, so the playfield works like a cylinder; wrapping both axes would make it toroidal, like the screen in Asteroids. On the portrait monitor, the tunnel appears on the left and right sides of the screen, like in the arcade game. The ghosts' direction choice does not account for the wrap. Distances to the target are measured straight across the maze, so a ghost only uses the tunnel when it is already heading that way, not as a shortcut.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/level_1.jpg" alt="Level 1" height="350"><br><em>Level 1</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/level_2.jpg" alt="Level 2" height="350"><br><em>Level 2</em></td>
  </tr>
</table>

---

### 5. Pac-Man Movement and Wall Collision

Pac-Man's position is stored in two 10-bit registers, in virtual pixels. Every frame tick, he moves 1 virtual pixel in his current direction, which works out to 7.5 tiles per second. He keeps moving after you let go of the button, until he runs into a wall.

**Collision.** Before moving, the logic checks the two tiles his leading edge would move into. For example, when he's moving up, it checks the tiles above his top-left and top-right corners. If either one is a wall, he doesn't move. That's why there are 8 copies of the ROM for this (2 corners × 4 directions).

**Turning.** A new direction is only accepted if that way is open. If you hold a direction toward a wall, the input is ignored until an opening comes up, and then Pac-Man turns. Both corners are only clear when he's lined up exactly with the opening, so turns always happen right on tile boundaries.

---

### 6. Pellets and Scoring

**Pellets.** Each level has 114 pellets and 2 power pellets. The eaten ones are tracked in two 300-bit registers, `eaten_pellet` and `eaten_super_pellet`, with one bit per tile (20 × 15 = 300). Every frame tick, the tile under Pac-Man's center gets marked as eaten. Some tiles, like the ghost house and the warp tunnel, are set to never have a pellet. When the maze is drawn, each open tile gets a pellet in the center unless its bit is set. The level is done when all 116 are eaten.

**Score.** The score isn't kept in one register. It's calculated from three values:

```
score = (10 × pellets eaten) + (50 × power pellets eaten) + ghost points
```

Ghost points come from `ghost_reg.v`, which is instantiated twice, once for each power pellet. Each instance adds 200, 400, 800, or 1600 points for the first, second, third, and fourth ghost eaten on that power pellet. `three_decimal_vals_w_neg.v` splits the score into decimal digits, and `seven_segment.v` drives `HEX4`–`HEX0`. Every score is a multiple of 10, so `HEX0` always shows 0. When level 2 starts, the level 1 values are copied into separate registers so the score carries over.

---

### 7. Ghost AI

All four ghosts use the same module, `ghost_controller.v`. The only differences between them are their target tiles and starting positions, which the top module calculates and passes in.

**Choosing a direction.** At the center of each tile, the controller works out the squared distance from each of the four neighboring tiles to the target tile. A direction gets the max value (`10'h3FF`) if it's blocked by a wall, would make the ghost turn around, or leads off the edge of the maze. The ghost then picks the direction with the smallest distance. If two directions tie, it prefers up, then left, then down, then right. Between tile centers, the ghost just keeps going the same way.

```verilog
// ghost_controller.v
wire [1:0] best_direction = (dist_up <= dist_left && dist_up <= dist_down && dist_up <= dist_right) ? 2'b00 :
                            (dist_left <= dist_down && dist_left <= dist_right) ? 2'b10 :
                            (dist_down <= dist_right) ? 2'b01 : 2'b11;
wire [1:0] next_direction = is_tile_center ? best_direction : ghost_direction;
```
[View in the code](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/ghost_controller.v#L74-L82)

This only looks one tile ahead, so it isn't a full path search like BFS. It's small in hardware and it's the same approach the original arcade game uses. Ghosts move on every other frame tick, so they're half as fast as Pac-Man. Everywhere in the project, directions are encoded as `00` up, `01` down, `10` left, and `11` right.

**Targets.** Tile positions are (x, y) on the 20 × 15 grid.

| Ghost | Chase target | Frightened target |
|---|---|---|
| Blinky | Pac-Man's tile | The corner on the opposite side of the maze from Pac-Man |
| Pinky | 4 tiles ahead of Pac-Man in his current direction | Top-left corner (0, 0) |
| Inky | 2 × (Pac-Man's tile) − (Blinky's tile) | Bottom-right corner (19, 14) |
| Clyde | Pac-Man's tile when more than 8 tiles away (distance² > 64), otherwise his corner (0, 14) | Bottom-left corner (0, 14) |

All targets are kept inside the maze.

**Leaving the ghost house.** Blinky starts outside. The other ghosts come out one at a time once both a pellet count and a timer are reached. The timer restarts at the start of a level and every time Pac-Man loses a life.

| Ghost | Pellets eaten | Frames since start or last death |
|---|---|---|
| Blinky | 0 | 0 |
| Pinky | 5 | 30 (0.5 s) |
| Inky | 30 | 60 (1 s) |
| Clyde | 60 | 90 (1.5 s) |

Once it's released, a ghost moves out of the house at 1 pixel every 4 frames and ignores walls so it can get through the gate.

---

### 8. Frightened Mode, Lives and Levels

Every game event is handled with frame counters in the `MOVE` state:

| Event | What happens | Time |
|---|---|---|
| Power pellet eaten | All released ghosts get frightened and head for their corners | 360 frames (6 s) |
| Frightened time running out | Frightened ghosts flash | Last 90 frames (1.5 s) |
| Collision check | Pac-Man and a ghost collide when they're less than 6 virtual pixels apart in both x and y | Every frame |
| Frightened ghost eaten | Points are added, the game pauses, and the ghost goes back to the ghost house | Pause: 60 frames (1 s), respawn: 180 frames (3 s) |
| Pac-Man caught by a ghost | A life is lost and Pac-Man flashes, then everyone goes back to their starting spots | 120 frames (2 s) |
| Level 1 cleared | The walls flash white, then level 2 loads with a new maze and colors, Ms. Pac-Man's bow, and an extra life | 95 frames (about 1.6 s) |
| Level 2 cleared | "YOU WON" shows up and the game stops | – |
| Last life lost | "GAME OVER" shows up and the game stops | – |

An eaten ghost is sent home by holding its controller in reset (`blinky_rst = ghost_rst && !blinky_eaten`), which puts it back at its starting position. When its 180-frame respawn timer runs out, the reset is released and the ghost comes back out.

The player starts with 3 lives, shown as hearts along the right edge of the image (the bottom of our sideways monitor). Up to 4 hearts can be shown.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/scared.jpg" alt="Frightened ghosts" height="300"><br><em>Frightened ghosts</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/gameover.jpg" alt="Game over screen" height="300"><br><em>Game over</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/youwon.jpg" alt="You won screen" height="300"><br><em>You won</em></td>
  </tr>
</table>

<details>
<summary><b>Spoiler: Easter eggs</b></summary>

If Pac-Man eats all four ghosts with one power pellet, a flag swaps in different sprites and wall colors for the rest of the level. On level 1, Pac-Man turns into Mario, the ghosts turn into Goombas, and the walls turn green. On level 2, Pac-Man turns into Princess Peach, the ghosts turn into Shy Guys, and the walls turn purple. The game logic doesn't change at all. The color mux just shows different sprites.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/ee1.jpg" alt="Level 1 easter egg" height="350"><br><em>Level 1 easter egg</em></td>
    <td align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/ee2.jpg" alt="Level 2 easter egg" height="350"><br><em>Level 2 easter egg</em></td>
  </tr>
</table>

</details>

---

### 9. Graphics

**Frame buffer.** The maze is drawn into the 160×120 frame buffer from the starter code (`vga_frame_driver.v`). Each pixel's write address is `x × 120 + y`.

**Sprites.** Each sprite module gets the current VGA scan position (`x`, `y`) and the character's position. It:

1. Converts the character's position to screen pixels (× 4) and checks if `(x, y)` is inside the sprite's 32×32 area.
2. Figures out which pixel of a 16×16 drawing that is. Each pixel of the drawing covers 2×2 screen pixels.
3. Looks up that pixel's color in a `case` statement. Black counts as transparent.

The Pac-Man sprite has one drawing for each stage of his mouth animation, and the coordinates get rotated or mirrored for each direction. The ghosts have eyes that point the way they're moving and three animation frames.

**Color mux.** The top module picks the final color for each pixel. The first layer that isn't black wins, in this order:

```
Pac-Man → easter egg enemies → Blinky → Pinky → Inky → Clyde → life hearts → frame buffer (maze)
```

---

### 10. Inputs

| Input | What it does |
|---|---|
| `SW9` | Starts the game. It's also the reset, so turning it off and back on restarts the game. |
| `SW0` | Skips to level 2. It can be turned on before or during level 1. |
| `KEY0` | Right on our monitor (up in the code) |
| `KEY1` | Up on our monitor (left in the code) |
| `KEY2` | Down on our monitor (right in the code) |
| `KEY3` | Left on our monitor (down in the code) |
| Joystick | Four directions, wired to the same code directions as the buttons |

The signal names below use the code's directions. The buttons and the joystick signals are both active low, so they're combined with an AND. Pressing either one gives a 0:

```verilog
wire joy_up    = KEY[0] && GPIO_0[0];
wire joy_down  = KEY[3] && GPIO_0[1];
wire joy_left  = KEY[1] && GPIO_0[2];
wire joy_right = KEY[2] && GPIO_0[3];
```
[View in the code](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/vga_driver_to_frame_buf.v#L783-L786)

**Joystick.** The Arduino reads the joystick's x and y axes on pins A0 and A1. When it starts up, it averages 32 readings to find the center position. After that it outputs one direction at a time. A direction turns on when the stick moves more than 180 steps (out of 1023) from the center and turns off when it comes back within 130. The gap between those two numbers keeps it from flickering near the edge.

| Joystick | Arduino | FPGA |
|---|---|---|
| VRx | A0 | – |
| VRy | A1 | – |
| – | Pin 4 (up) | `GPIO_0[0]` |
| – | Pin 5 (down) | `GPIO_0[1]` |
| – | Pin 6 (left) | `GPIO_0[2]` |
| – | Pin 7 (right) | `GPIO_0[3]` |
| GND | GND | GND |

Each of the four Arduino outputs goes through a resistor voltage divider on the breadboard to bring 5 V down to 3.3 V before it reaches the FPGA.

<p align="center"><a href="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/hardware.jpg"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/hardware.jpg" alt="Joystick wiring" height="400"></a><br><em>The joystick, Arduino, and voltage dividers</em></p>

---

### 11. File Descriptions

**11.1 Game Files**

| File | Description |
|---|---|
| `vga_driver_to_frame_buf.v` | Top module. Main state machine, Pac-Man movement and collision, pellets, score values, ghost targets and release, frightened mode, lives, levels, maze drawing, and the final color mux. Started from the course starter code. |
| `ghost_controller.v` | Moves one ghost: leaving the ghost house, wall checks, picking a direction, and the warp tunnel. Used four times. |
| `tilemap_rom.v` | Stores both 20×15 mazes and outputs whether a tile is a wall. |
| `ghost_reg.v` | Adds up the ghost points for one power pellet. Used twice. |
| `three_decimal_vals_w_neg.v` | Calculates the score and splits it into decimal digits. |
| `seven_segment.v` | Turns one decimal digit into a seven-segment pattern. |
| `life_display.v` | Draws the life hearts. |
| `game_over_text.v`, `game_won_text.v` | Draw the "GAME OVER" and "YOU WON" text into the frame buffer. |

**11.2 Sprite Files**

| File | Sprite |
|---|---|
| `pacman_sprite.v` | Pac-Man, with mouth animation (and a bow on level 2) |
| `blinky_sprite.v`, `pinky_sprite.v`, `inky_sprite.v`, `clyde_sprite.v` | The four ghosts |
| `scared_ghost_sprite.v` | Frightened ghost, including the flashing |
| `mario_sprite.v`, `goomba_sprite.v`, `scared_goomba_sprite.v` | Level 1 easter egg |
| `princess_peach_sprite.v`, `shy_guy_sprite.v`, `scared_shy_guy_sprite.v` | Level 2 easter egg |

**11.3 Starter Code Files**

| File | Description |
|---|---|
| `vga_frame_driver.v` | Double-buffered frame buffer. Reads the current frame out to the VGA port while the next one is written. |
| `vga_driver.v` | Makes the VGA sync signals and the current pixel position. |
| `vga_frame.v`, `vga_frame_bb.v`, `vga_frame_inst.v`, `vga_frame.qip` | Block RAM for the frame buffer. |
| `debounce.v` | Switch debouncer. |

**11.4 Other Files**

| File | Description |
|---|---|
| `arduino/joystick_to_fpga/joystick_to_fpga.ino` | Arduino sketch that turns the joystick position into four direction signals. |
| `vga_driver_to_frame_buf.qpf`, `vga_driver_to_frame_buf.qsf` | Quartus project and pin assignments. |

---

### 12. Building the Project

1. Open `vga_driver_to_frame_buf.qpf` in Quartus Prime Lite 23.1 and compile it, or grab the `.sof` file from the [latest release](https://github.com/evv-an/Pacman-On-FPGA/releases/latest).
2. Program the DE1-SoC with the Quartus Programmer and plug in a VGA monitor.
3. (Optional) Upload `joystick_to_fpga.ino` to an Arduino and wire it up as shown in section 10.
4. Flip SW9 on to start the game.

Every version of the project, from v0.1 (a box you could move around) to v2.4 (the final game), is tagged on the [Releases](https://github.com/evv-an/Pacman-On-FPGA/releases) page.