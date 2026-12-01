## A. Problem Description

Our goal was to build a playable Pac-Man game as a digital circuit on an FPGA. The game logic, ghost AI, and graphics are all designed in Verilog and built directly out of the FPGA's logic.

In Pac-Man, the player moves through a maze eating pellets while four ghosts chase them. Each ghost has its own way of picking where to go. Eating a power pellet scares the ghosts for a few seconds, and the player can eat them for extra points. A level ends when every pellet is gone.

Doing all of this in hardware meant solving a few problems that software usually handles for you:

1. **Graphics.** The board has to send a 640×480 VGA signal to the monitor in real time. The FPGA doesn't have enough memory to store a full-resolution color image, so we had to work with a smaller frame buffer.
2. **Timing.** The game has to update in step with the monitor's 60 Hz refresh so movement looks smooth and the picture doesn't tear.
3. **Ghost AI.** Each ghost has to choose a direction at every intersection using only registers and logic, with no program to run.
4. **Game state.** Every position, every eaten pellet, the score, lives, timers, and the current level all have to be stored in registers and updated correctly every frame.
5. **Input.** We wanted both the push buttons and an analog joystick to work. The joystick puts out analog voltages at 5 V, but the FPGA's GPIO pins only take 3.3 V digital signals.

### Goals

By the end, we wanted the game to:

1. Show the maze, Pac-Man, all four ghosts, and the pellets on a VGA monitor.
2. Keep Pac-Man and the ghosts from moving through walls.
3. Give each ghost its own chase behavior, based on the original arcade game.
4. Have power pellets, eating ghosts, scoring, lives, and win and lose screens.
5. Have more than one level.
6. Work with both the push buttons and the joystick.