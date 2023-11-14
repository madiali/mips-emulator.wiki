# Known bugs and limitations

## Table of contents

- Bugs
  - [Exiting program](#exiting-program)
- Limitations
  - [UnmappedAddressException](#UnmappedAddressException)
  - [Render speed](#render-speed)
  - [Some keys don't work in the GUI](#some-keys-dont-work-in-the-GUI)
  - [Sprites bigger than 16x16](#sprites-bigger-than-16x16)
  - [Configurable clock speed](#configurable-clock-speed)
  - [Sound](#sound)
  - [img/](#img)

### Exiting program

If you click the close button in the window, the application might hang (you can Ctrl/Cmd+C in the terminal to actually exit).

Please use File > Exit instead, or use Ctrl/Cmd+C after closing via the window's close button.

### UnmappedAddressException

If you encounter an UnmappedAddressException and the error message displays an address between `0x100100FC` and `0x10020000` or between `0x100212BC` and `0x10030000`, this is because those addresses are unmapped in the project specification and probably your JSON file as well. For reference, here's the memory mapping scheme from the project.

<img width="812" alt="image" src="https://user-images.githubusercontent.com/69875698/210907304-238f1ae2-0b6d-43bc-b055-a3f5be8bb65d.png">

Note the gaps after data mem and screen mem. On the board, mapping to these locations will not cause any errors. But the emulator will throw an UnmappedAddressException because it uses arrays to store elements of dmem and smem, so it's not possible to load or store to an unmapped address.

#### Solution

Map the gap(s) in your JSON file. For example, if your program accesses an address in the gap after data memory, you can add `"endAddr" : "0x1001FFFC"` to the `DataMemory` object, which will then allow loads and stores within the gap. To our knowledge, this doesn't cause any unintended behavior, and your dmem `initFile` functions as it would otherwise.

```
{
  "type": "DataMemory",
  "startAddr": "0x10010000",
  "endAddr": "0x1001FFFC",
  "length": "0x00001000",
  "initFile": {
      "filepath": "dmem.mem",
      "format": "hex"
  }
}
```

### Render speed

When you press Go, the tabs (Registers, Instruction/Data/Other Memory) are disabled and not updated because re-rendering any one of those tabs after each instruction executed slows execution to an unusable speed. In general, re-rendering anything in the GUI after **each** instruction executed slows execution immensely. The screen is able to be updated live during execution because only one sprite of the screen is changed when there is a `sw` to an address within Screen Memory. On the other hand, even if similar optimizations for tab rendering cause a speedup of similar magnitude (in our experience, they did not), speeds above 1 MHz are too fast to gain much valuable information from seeing tabs render live.

In paused mode, everything is refreshed after a Step Forward.

We hope to support breakpoints in the future to allow you to see values in Registers and Memory after execution of a specific instruction.

### Some keys don't work in the GUI

Known affected keys:

* All arrow keys
* Spacebar
* Home
* End
* Page up
* Page down
* Tab

The JavaFX GUI uses the above keys, and perhaps others, for some actions in the GUI. For example, when the accelerometer sliders are active in the GUI, the left and right arrow keys will move the sliders **instead of** sending a scancode to the Keyboard object in the program. There doesn't seem to be a way around this besides not selecting GUI elements (try clicking the VGA screen) when intending to use these keys. We may add GUI buttons to replace these keys.

### Sprites bigger than 16x16

We don't support sprites bigger than 16x16.

### Configurable clock speed

We don't support configurable clock speed. We currently throttle all programs to around 12.5 MHz, the clock speed used in project deployment on the board, using a hardcoded constant not configurable from the GUI. This constant is `TARGET_CONSTANT` in [this file](https://github.com/madiali/mips-emulator/blob/main/src/main/java/GUI/controller/ExecuteAllThrottled.java) (src/main/java/GUI/controller/ExecuteAllThrottled.java).

The clock speed is printed out to the terminal (assuming you started the program with `java -jar`) when you press the Pause button.

### Sound

We don't yet support sound.

### img

We use the `img/` directory to store `.bmp` files generated from the bitmap memory file. Since it's transient storage, the `img/` directory is deleted pretty much immediately ([source code](https://github.com/madiali/mips-emulator/blob/main/src/main/java/GUI/controller/VgaDisplayBMPController.java)). However, everything in the folder is deleted, so if you have a `img/` directory in the same location as the `JAR` executable, it will be deleted.