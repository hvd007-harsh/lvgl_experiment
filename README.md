# LVGL + SDL2 PC Simulator

## Project Overview
This project demonstrates how to run **LVGL (Light and Versatile Graphics Library)** examples on a PC using **SDL2** as a simulator. It allows testing embedded GUIs without real hardware, making development faster and easier.

---

## What We Did in This Project
- Integrated **LVGL** library with **SDL2** to simulate display and input devices.  
- Built multiple LVGL example applications: widgets, charts, buttons, tables, etc.  
- Tested interactive GUI functionality on PC before deploying to microcontrollers like **STM32** or **ESP32**.  
- Verified read/write operations using a simple file (`text.txt`) as a demo.  
- Resolved dependency and linking issues with SDL2 to ensure smooth execution.

---

## Packages Installed
Install the required packages using MSYS2 pacman:

```bash
pacman -S mingw-w64-x86_64-make \
          mingw-w64-x86_64-cmake \
          mingw-w64-x86_64-gcc \
          mingw-w64-x86_64-SDL2
Build Steps : 

# Go to the build folder

cd lvgl-sdl/example/build



# Generate makefiles using cmake (if not already done)

cmake ..



# Compile the project

mingw32-make -j4



Run the example :

 # Execute the compiled example

./lvgl_example.exe





Wrote: hello world!

Read back: hello world!
