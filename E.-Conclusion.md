We built a complete, two-level Pac-Man game in Verilog on the DE1-SoC FPGA board. These pages covered what we set out to build, the background behind it, how the design works, and how it turned out.

The main ideas behind the design are:

- **A state machine locked to the monitor.** All of the game logic updates once per frame, and every timer counts frames.
- **A maze ROM built from logic.** The same ROM is used for wall collisions, drawing the maze, and the ghost AI.
- **One ghost controller for all four ghosts.** Each ghost only differs in how it picks its target tile, which is enough to recreate the personalities of the original arcade ghosts.
- **Two layers of graphics.** The maze is drawn into a low-resolution frame buffer, and the sprites are drawn at full resolution on top. This kept the design within the FPGA's on-chip memory.

The final design uses 12% of the FPGA's logic and 58% of its block memory. The two main things we would still fix are meeting timing at 50 MHz on paper and synchronizing the reset switch. Both are covered in [D. Results](D.-Results).

This project showed us how much state even a simple game has to keep track of, how to design around a display that never stops refreshing, and how real-world inputs like noisy switches and 5 V signals affect a digital design. Since the maze, ghost targets, and sprites are all separate pieces, new mazes, ghost behaviors, sprites, or levels could be added without reworking the rest of the project.