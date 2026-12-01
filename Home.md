## Pac-Man on FPGA

We built Pac-Man in Verilog on a DE1-SoC FPGA board for our ECE 287 final project. There's no processor running code. The whole game is hardware: the maze, the ghosts and their AI, the score, and the graphics on the VGA monitor. You can play with the push buttons on the board or with an analog joystick hooked up through an Arduino.

**Course:** ECE 287 (Digital Systems Design), Miami University, Fall 2026<br>
**Team:** Evan Sabol and Ash Carr<br>
**Source code:** [evv-an/Pacman-On-FPGA](https://github.com/evv-an/Pacman-On-FPGA)<br>
**Download:** [v2.4 release](https://github.com/evv-an/Pacman-On-FPGA/releases/latest) (full Quartus project plus a `.sof` file you can program right away)

### Demo Video

<table>
  <tr>
    <td align="center">
      <a href="https://www.youtube.com/watch?v=Aa9k9lls-U0"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/level_1.jpg" alt="Pac-Man on FPGA demo video" height="300"></a><br>
      <b><a href="https://www.youtube.com/watch?v=Aa9k9lls-U0">Watch the demo on YouTube</a></b>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/full.jpg"><img src="https://raw.githubusercontent.com/evv-an/Pacman-On-FPGA/main/docs/images/full.jpg" alt="Project setup" height="300"></a><br>
      <em>Our setup, with the monitor turned sideways like an arcade cabinet</em>
    </td>
  </tr>
</table>

### Report

- [A. Problem Description](A.-Problem-Description): what we were trying to build
- [B. Background](B.-Background): FPGAs, VGA, and how the original game works
- [C. Design](C.-Design): how everything works, module by module
- [D. Results](D.-Results): compile results, timing, and the problems we ran into
- [E. Conclusion](E.-Conclusion): what we learned
- [F. Citations and AI Usage](F.-Citations-and-AI-Usage): starter code and tools we used

### What's in the game

- Two levels, each with its own maze stored in a ROM
- Four ghosts that each chase Pac-Man in their own way, just like the arcade
- Power pellets that turn the ghosts blue for 6 seconds so you can eat them
- Score on the seven-segment displays, three lives, and win and game-over screens
- Full 640×480 sprites drawn on top of a 160×120 frame buffer
- Push buttons or a joystick for controls
- A hidden easter egg on each level