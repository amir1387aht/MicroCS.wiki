# MicroCS documentation

**New here?** Read the [main README](MicroCS) first: it shows the two ways to use
MicroCS (a library inside your firmware, or the whole firmware as a C# REPL).

| | Guide | What you will find |
|---|---|---|
| 🧭 | [Step-by-step guides](Guides) | from nothing to C# on your board: PC, ESP32, ESP32-C3 + OLED, Raspberry Pi Pico, STM32, Arduino, Zephyr |
| 🚀 | [Getting started](Getting-Started) | build, first script, simulator, REPL, precompiling, embedding — in 10 minutes |
| 🔌 | [Hardware API](Hardware-API) | GPIO, UART, I²C, SPI, ADC, DAC, PWM, timers, I²S, QSPI, CAN, watchdog, RTC; interrupts; writing a board table |
| 🎚️ | [Rotary encoders](Rotary-Encoders) | hardware-first PCNT / TIM / PIO counting, GPIO fallback, wiring, button handling and backend capabilities |
| 🚍 | [CAN bus](CAN-Bus) | classic CAN, native controllers and MCP2515, wiring, capabilities and per-port setup |
| 💤 | [Power management](Power-Management) | cooperative sleep, wake-input selection, light/deep sleep, shutdown; per-port capabilities and Studio/recovery precautions |
| 🎛️ | [Peripheral configuration](Peripheral-Configuration) | `GpioConfig`, `SpiConfig`, `UartConfig` …: pins, pulls, drive strength, filters, board options; what each board supports; implementing it in a port |
| ⚡ | [DMA](DMA) | `DmaBuffer`, `SPI.WriteAsync` & co., `DmaTransfer`, memory DMA; ordering and lifetime rules; per-board support; implementing it in a port |
| 📶 | [Wi-Fi & networking](Wi-Fi-and-Networking) | `Wifi` (station, soft AP, scan, events, static IP, saved networks), ESP-NOW, NTP, mDNS, ping, `TcpClient` / `TcpListener` / `UdpClient`, `Http` + HTTPS, `Json`; ESP32 setup; the `--sim` radio |
| 🔵 | [Bluetooth LE](Bluetooth-LE) | opt-in `Ble`: advertising and beacons, scanning, GATT server (`BleService`) and client (`BleConnection`), pairing / bonding, `BleUart`; ESP32 NimBLE, Pico W BTstack, Zephyr, ArduinoBLE; the `--sim` radio |
| 🖥️ | [U8g2 displays](U8g2-Displays) | optional C# `U8g2` / `U8x8` on olikraus' u8g2: turning it on in each build, choosing displays and fonts, fonts from files, the whole API, the `--oled` simulator |
| 🎨 | [LVGL graphics](LVGL-Graphics) | optional C# access to LVGL 8.x / 9.x with the C names: turning it on in each build, what the firmware ports, type rules, events / timers / animations, images and fonts from files, the `--lvgl` host display, Studio completion and templates |
| 🧩 | [Device drivers](Device-Drivers) | the driver registry, the built-in `ws2812` (`LedStrip`) and `servo` (`Servo`) drivers and their backends, writing your own, turning drivers off |
| ⚙️ | [Configuration](Configuration) | the project config header `mcs_user_config.h`, `-D` options, profiles, precedence, per build system |
| 🧭 | [Porting & build systems](Porting-and-Build-Systems) | Make, CMake, ESP-IDF, Zephyr, NuttX, PlatformIO, Arduino, CubeIDE/Keil/IAR; the vendor ports; new chips |
| 📟 | [Standalone firmware](Standalone-Firmware) | `mcs_runtime`, the REPL, boot sequence, upload protocol, `mcs_remote.py` |
| 🔧 | [Embedding](Embedding) | the C API: VMs, running code, C bindings, calling scripts, limits, GC rules |
| 🧩 | [Language](Language) | the supported C# subset, feature by feature, and every known difference from .NET |
| 📄 | [JSON](JSON) | Parse/serialize nested data, fields and computed properties, `TryParse`, HTTP JSON APIs, memory and precision limits |
| 📚 | [Standard library](Standard-Library) | generated reference of every class and member a script can call |
| 💾 | [Filesystem](Filesystem) | VFS mounts, RAM / POSIX / TinyFS / LittleFS / YAFFS2 backends, flash ports, `File` / `Directory` / `Path`, bounded-memory `FileStream` byte reads/writes and seeking |
| ⏱️ | [Scheduler](Scheduler) | startup / once / periodic jobs, `jobs.cfg` |
| 🧵 | [Threads](Threads) | optional real OS threads: FreeRTOS / Zephyr / NuttX / POSIX, second core, `Channel` |
| 🪫 | [Small MCUs](Small-MCUs) | running in 24–64 KB of RAM: profiles, execute-in-place images, GC tuning, measured results |
| 🧮 | [Memory budgets](Memory-Budgets) | VM vs device heap counters, reserves, application replacement and reproducible low-RAM tests |
| 📊 | [Performance](Performance) | benchmarks, Cortex-M footprint, memory findings — with commands to reproduce |
| 🏗️ | [Architecture](Architecture) | pipeline, VM, GC, modules, invariants for contributors |
| 🧱 | [Bytecode](Bytecode) | `.mcsb` image format, loader validation, full instruction set |
| 🛡️ | [Security](Security) | what the sandbox guarantees and what it does not |
| 🧪 | [Testing](Testing) | test matrix, port checks, fuzzing, sanitizers, .NET parity, adding tests |

Port guides: [STM32](Port-STM32) · [ESP32](Port-ESP32) ·
[RP2040/RP2350](Port-RP2040-RP2350) · [Zephyr](Port-Zephyr) ·
[Arduino](Port-Arduino) · [STM32 firmware](Port-STM32-Firmware)

Tools and examples: [Studio](MicroCS-Studio) ·
[Template authoring](Studio-Template-Authoring) ·
[Examples](Examples) · [Low-RAM firmware](Low-RAM-Firmware-Example) ·
[Runtime benchmark comparison](Runtime-Benchmark-Comparison) ·
[Repeat-upload OLED regression](Repeat-Upload-OLED-Regression)

The same pages are on the [wiki](https://github.com/amir1387aht/MicroCS/wiki) (published from
the repository on every documentation push to `main` by `tools/wiki_sync.py`;
edit the source files, not generated wiki pages). See [wiki publishing](Wiki-Publishing)
for the full coverage check, preview generation and publishing workflow.

Project: [Changelog](Changelog) · [Contributing](Contributing) ·
[Code of conduct](Code-of-Conduct) · [Security policy](Security-Policy) ·
[Pull request checklist](Pull-Request-Template)
