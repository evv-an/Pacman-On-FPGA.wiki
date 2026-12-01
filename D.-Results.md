
### 1. Summary

The final version (v2.4) is a complete game that runs on the DE1-SoC. It has both levels, all four ghosts with their own targeting, power pellets, scoring, lives, win and game-over screens, button and joystick controls, and both easter eggs. The game logic and graphics come out to about 3,200 lines of Verilog across the 21 game and sprite files listed in [C. Design, section 11](C.-Design#11-file-descriptions). The top module started from the course starter code. You can see it running in our [demo video](https://www.youtube.com/watch?v=Aa9k9lls-U0).

### 2. Resource Usage

These are the compile results for v2.4 in Quartus Prime Lite 23.1, on the Cyclone V 5CSEMA5F31C6:

<p align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/compilation_report.png" alt="Quartus compilation report" width="450"></p>

| Resource | Used | Percent of the chip |
|---|---|---|
| Logic (ALMs) | 3,760 | 12% |
| Registers | 965 | – |
| Block memory bits | 2,359,296 | 58% |
| DSP blocks | 26 | 30% |

- **Memory.** All of the block memory goes to the starter code's frame buffers: three memories of 32,768 × 24 bits (3 × 32,768 × 24 = 2,359,296 bits, an exact match). The game itself doesn't use any block RAM. The mazes and sprites are all built from logic, which is why we could draw the sprites at full resolution without running out of memory.
- **Registers.** The two 300-bit pellet registers can make up as many as 600 of the 965 registers. Quartus may trim some of those bits, since some tiles can never have a pellet.
- **DSP blocks.** These are most likely used for the squared-distance multiplies in the ghost controllers and the frame buffer address math.

### 3. Timing

Quartus reports a maximum clock frequency (Fmax) of **41.26 MHz**, which is lower than the 50 MHz clock the design actually runs on. Even so, the game runs correctly on our board. Our best explanation is that most of the longest logic paths start at registers that only change once per frame, like positions, targets, and the score. Those paths have thousands of clock cycles to settle before anything uses their result.

<p align="center"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/timing_analyzer.png" alt="Quartus Fmax summary" width="450"></p>

The project doesn't have a timing constraints (`.sdc`) file, so Quartus checked every path as if it had to finish in a single clock cycle. It also treated SW9 as a clock, because SW9 drives the asynchronous reset.

### 4. Game Values

| Value | Result |
|---|---|
| Pellets per level | 116 (114 pellets and 2 power pellets) |
| Max score per level | 7,240 (1,140 + 100 + 2 × 3,000 for eating all four ghosts on both power pellets) |
| Max total score | 14,480 |
| Pac-Man speed | 60 virtual pixels per second (7.5 tiles per second) |
| Ghost speed | 30 virtual pixels per second (half of Pac-Man's speed) |

The max score fits easily in the 15-bit score value and the five-digit display.

### 5. Development Process

We built the project in small steps and saved every working version. Each one is tagged on the [Releases](https://github.com/evv-an/Pacman-On-FPGA/releases) page.

| Version | Date | Change |
|---|---|---|
| v0.1 | Oct 23 | A box you can move with the push buttons, using the starter frame buffer |
| v0.2 | Oct 25 | First wall block |
| v0.3 | Oct 28 | 20×15 tile maze in a ROM with wall collision |
| v0.4 | Oct 28 | Continuous movement and warp tunnel |
| v0.5 | Oct 28 | Outlined walls |
| v0.6 | Oct 29 | Pac-Man sprite |
| v0.7 | Nov 2 | Pellets and pellet counter |
| v0.8 | Nov 3 | First ghost (Blinky) |
| v0.9 | Nov 5 | Arduino joystick and seven-segment score |
| v0.10 | Nov 5 | Pinky and the reusable ghost controller |
| v0.11 | Nov 5 | All four ghosts |
| v1.0 | Nov 8 | First playable game |
| v1.1 | Nov 9 | Animations and fixes |
| v1.2 | Nov 10 | Win and lose screens and the level 1 easter egg |
| v1.3 | Nov 12 | Lives shown on screen |
| v1.4 | Nov 13 | Final low-resolution version |
| v2.0 | Nov 15 | Full-resolution sprites and level 2 |
| v2.1 | Nov 16 | Level 2 redesign |
| v2.2 | Nov 17 | Level 2 easter egg |
| v2.3 | Nov 18 | Easter egg and animation fixes |
| v2.4 | Nov 20 | Sprite redraws and heart fix |

Two changes made the biggest difference:

1. **Reusable ghost controller (v0.10).** We first wrote Blinky's movement directly in the top module. Moving it into `ghost_controller.v`, with the target tile as an input, meant each new ghost only needed its own target math.
2. **Full-resolution sprites (v2.0).** Up through v1.4, the characters were drawn into the 160×120 frame buffer, so they were stuck at 8×8 blocky pixels. In v2.0 we moved the sprites out of the frame buffer and drew them straight from the VGA scan position. That gave us 16×16 drawings with 4 times the detail, and the frame buffer only had to hold the maze.

### 6. Problems We Ran Into

**White screen.** Flipping SW9 or SW0 would sometimes turn the whole screen white until we reset the board again. We found three things that combine to cause it:

1. SW9 drives an asynchronous reset directly (`assign rst = SW[9];`), without a synchronizer.
2. The starter frame driver outputs white (`24'hFFFFFF`) whenever it isn't in a drawing state, and its state machine sends any unexpected state to `ERROR`, which it never leaves.
3. The switches on our boards were noisy and flickered between on and off a few times while being flipped.

A noisy, unsynchronized reset can leave a state register in a value it was never designed for. Since the problem comes from the physical switches and the starter code, we left the starter code alone and documented the issue here.

### 7. What We Would Improve

- Add a reset synchronizer for SW9 to stop the white screen problem.
- Add a timing constraints (`.sdc`) file and look at the critical path in the Timing Analyzer, so the design officially meets timing at 50 MHz.