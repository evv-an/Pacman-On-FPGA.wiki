### 1. Course Starter Code

**Source:** Dr. Peter Jamieson, ECE 287, Miami University ([drpeterjamieson.com](http://www.drpeterjamieson.com/teaching.html))

The VGA driver, the double-buffered frame buffer and its block RAM, and the switch debouncer all come from the ECE 287 frame buffer starter project. Our top module, `vga_driver_to_frame_buf.v`, also started from the starter project's shell, which gave us the `START` and `CLEAR` states and the frame buffer write signals. All of the game logic in the top module is ours. The starter files haven't changed since our first commit ([v0.1](https://github.com/evv-an/Pacman-On-FPGA/tree/v0.1)), other than comments.

| File | What it does |
|---|---|
| [`vga_frame_driver.v`](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/vga_frame_driver.v) | Double-buffered frame buffer and VGA output |
| [`vga_driver.v`](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/vga_driver.v) | VGA sync signals and pixel position |
| [`vga_frame.v`](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/vga_frame.v), `vga_frame_bb.v`, `vga_frame_inst.v`, `vga_frame.qip` | Block RAM for the frame buffer |
| [`debounce.v`](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/debounce.v) | Switch debouncer |
| `vga_driver_to_frame_buf.qpf`, `.qsf`, `c5_pin_model_dump.txt`, `IMAGES/` | Quartus project, pin assignments, and example images |

Here are the two parts of the starter code we talk about in [D. Results](D.-Results#6-problems-we-ran-into):

```verilog
// vga_frame_driver.v (starter code): outputs white when not drawing
if (S == RFM_INIT_WAIT || S == RFM_INIT_START || S == RFM_DRAWING)
    {VGA_R, VGA_G, VGA_B} = read_buf_mem_q;
else
    {VGA_R, VGA_G, VGA_B} = 24'hFFFFFF;
```
[View in the code](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/vga_frame_driver.v#L141-L150)

```verilog
// debounce.v (starter code): a stable 0 goes to ONE instead of ZERO
MAYBE_ZERO:
    if (SW == 1'b0 && count > 8'd100)
        NS = ONE;
```
[View in the code](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/debounce.v#L78-L80)

### 2. Other References

| Reference | What we used it for |
|---|---|
| [DE1-SoC User Manual](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/DE1-SoC_User_manualv.1.2.2_revE.pdf) (Terasic) | Board features, pin assignments, the GPIO header, and the VGA output |

### 3. AI Usage

We used AI tools to help with debugging, repetitive code, turning some of our pixel art into Verilog, the Arduino sketch, and documentation. The game design, game logic, ghost AI, mazes, and sprite art are our own work.

| Area | How AI was used |
|---|---|
| Verilog game logic | Google Gemini helped with debugging and repetitive work, like instantiating modules and repeating logic we had already written for each ghost and sprite. |
| Sprite modules | We drew the sprites by hand as pixel art. Google Gemini helped turn a few of the drawings into Verilog `case` statements, each in its own sprite module. |
| Arduino joystick code | [`joystick_to_fpga.ino`](https://github.com/evv-an/Pacman-On-FPGA/blob/abb560072d0f86223df4d55be6ba21bc162b32d5/arduino/joystick_to_fpga/joystick_to_fpga.ino) was generated with Google Gemini. |
| Repository cleanup | Claude (Anthropic) helped clean up code comments and organize the GitHub repository and releases.  |
| Documentation | Claude (Anthropic) was used to assist in writing parts of the README and parts of this wiki. |

---

<sub>Pac-Man is a trademark of Bandai Namco Entertainment. Mario, Princess Peach, Goomba, and Shy Guy are trademarks of Nintendo. This is a student project and isn't affiliated with either company.</sub>