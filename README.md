# multiTimerSTM

## Description
I was doing 100 meter sprint races with a friend, and realized we need a third person to time us and tell us when to start, I wanted to try making a device that could do this for us.

Features:
- in stopwatch mode, after pressing start, a random time between 2-5 seconds passes before the device will start the stopwatch
- interval timer mode for workouts 
- Uses a menu-driven state machine for mode changes and control
- Drives an OLED display through the SSD1306 driver
- Supports simple output feedback via buzzer and haptic-style output paths

Video Demonstration:
https://drive.google.com/file/d/16z4KxHUYy8rXcmrOj_2vOF_finLPhyB3/view?usp=sharing

## Hardware and Connections
- STM32 Nucleo-F401RE development board
- haptic/vibrational motor
- buzzer
- transistors (limit current supplied from dev board)
- push buttons
- 0.98" OLED Display

Connections: 
- ok button = PA4 = A2
- back button = PA6 = D12 
- OLED SDA = PB9 = D14
- OLED SCL = PB8 = D15 
- buzzer output = PB4 = D5
- haptic output = PC7 = D9

## Firmware binary and ELF workflow
The firmware is built as an ELF binary and can be flashed to the board from the generated output in the build directory.

Typical workflow:
- Build the firmware with Ctrl+Shift+B
- Flash the firmware using the VS Code task named "Flash firmware"
- Start debugging with F5 when you want to step through code on the target

The main firmware image is produced at the location build/Debug/multi_timer.elf.
This file is to be flashed to the STM32 dev board.

## VS Code Setup
This repository includes a minimal VS Code setup so the project can be built and debugged from the editor:
- .vscode/tasks.json defines build and flash tasks
- .vscode/launch.json defines a Cortex-Debug launch profile for the STM32 target
- STM32CubeMX used for GUI and generating code

Shortcuts
- Ctrl+Shift+B: build the firmware
- F5: start debugging the firmware on the target board
- Ctrl+Shift+P -> "Tasks: Run Task" -> "Flash firmware": flash the firmware without starting a debug session

STM32 setup walkthrough video is here:
- https://www.youtube.com/watch?v=aWMni01XGeI

## Notes

- Source files live under Core and the CMake build system is defined in CMakeLists.txt
- Generated build artifacts are intentionally excluded from source control
- If you change the build configuration, make sure the debug configuration still points at the correct ELF binary
