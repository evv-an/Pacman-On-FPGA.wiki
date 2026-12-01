## B. Background

### 1. What is an FPGA?

An FPGA (field-programmable gate array) is a chip full of logic blocks, memory, and wiring that you can configure to act like almost any digital circuit. You describe the circuit in a hardware language like Verilog, compile it with a tool like Intel Quartus, and load it onto the chip. Unlike a program on a processor, every part of the circuit runs at the same time on every clock cycle.

### 2. The DE1-SoC Board

We used the DE1-SoC board, which has an Intel Cyclone V FPGA (5CSEMA5F31C6). These are the parts of the board we used:

| Board feature | What we used it for |
|---|---|
| 50 MHz clock (`CLOCK_50`) | Clock for all of the logic |
| Push buttons `KEY0`–`KEY3` | Moving Pac-Man |
| Switches `SW9` and `SW0` | Start/reset, and skip to level 2 |
| Seven-segment displays `HEX0`–`HEX4` | Score |
| VGA port | Game display, on a monitor turned sideways |
| GPIO header `GPIO_0` | Joystick signals from the Arduino |

The [DE1-SoC User Manual](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/DE1-SoC_User_manualv.1.2.2_revE.pdf) has more details on the board.

### 3. How VGA Works

VGA is a video standard for sending a picture to a monitor. At 640×480 and 60 Hz, the monitor draws the screen one pixel at a time, left to right and top to bottom, 60 times a second. The FPGA has to send the right red, green, and blue values for each pixel at the exact moment the monitor draws it. It also sends a horizontal sync pulse (`VGA_HS`) after each line and a vertical sync pulse (`VGA_VS`) after each full frame.

### 4. Frame Buffers and Double Buffering

A frame buffer is a block of memory that stores the color of every pixel on the screen. The VGA circuit reads from it while the monitor draws.

A full 640×480 image in 24-bit color would take about 7.4 million bits, which is more memory than the Cyclone V has on-chip. The course starter code gets around this by storing a 160×120 image and drawing each stored pixel as a 4×4 block on the screen.

The starter code also uses **double buffering**. Two memories take turns: the monitor reads from one while the other is being filled, and they swap after every frame. That way you never see a half-drawn picture.

### 5. How Pac-Man Works

In the original arcade game, the maze is split into a grid of tiles. Characters move from tile to tile, and a ghost only picks a new direction when it reaches a new tile.

Each ghost has a **target tile**. At every intersection, the ghost looks at the open tiles next to it (it can't turn around) and moves to the one closest to its target in a straight line. The ghosts don't search the whole maze for a path. Their personalities come from how each one picks its target:

| Ghost | Behavior |
|---|---|
| Blinky (red) | Chases Pac-Man directly |
| Pinky (pink) | Aims ahead of Pac-Man to cut him off |
| Inky (cyan) | Uses both Pac-Man's and Blinky's positions to flank him |
| Clyde (orange) | Chases Pac-Man from far away, but runs to his corner when he gets close |

When Pac-Man eats a power pellet, the ghosts get **frightened**. They turn blue, run away, and can be eaten for points.

### 6. Analog Joystick and Arduino

A thumbstick joystick has two potentiometers, one for each axis, that output a voltage between 0 V and 5 V depending on where the stick is. The FPGA can't read analog voltages, so we used an Arduino to read the joystick and turn it into four digital signals: up, down, left, and right. The Arduino runs on 5 V and the FPGA's GPIO pins use 3.3 V, so each signal goes through a voltage divider first.

### Further Reading

These are good places to learn more about the topics on this page:

- [The Pac-Man Dossier](https://pacman.holenet.info/) by Jamey Pittman: a deep dive into how the original game and its ghost AI work
- [VGA Video Output](https://web.mit.edu/6.111/www/labkit/vga.shtml) from MIT 6.111: VGA signal timing, with a table of timing values for common resolutions