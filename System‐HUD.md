The system HUD displays selected client performance statistics in the
top-right corner of the screen.

## Available statistics

- **FPS:** The frame rate reported by Minecraft.
- **CPU:** The current process CPU usage reported by the Java runtime. The
  value may show `n/v` when the operating system does not provide a reading.
- **RAM:** Java heap memory in use and remaining within the maximum heap
  allocated to Minecraft. This is not a measurement of all system memory.
- **Performance mode:** Displays `PERF: ON` while BExceptMod's performance
  preset is active.

Each statistic can be enabled or disabled in **BExceptMod Settings → HUD**.
The FPS, CPU, and RAM displays are enabled by default.

## Example

```text
FPS: 120
CPU: 35%
RAM: 2048 / 4096 MB
```

The displayed values vary with the hardware, game scene, JVM configuration,
and other running mods.
