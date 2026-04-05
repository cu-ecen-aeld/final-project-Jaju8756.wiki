## Overview
This project implements an embedded Linux-based interactive Tic-Tac-Toe system using a Raspberry Pi 4 Model B platform. The system integrates hardware input (joystick over external ADC MCP3002 via SPI) and output display (OLED over I2C) with a custom Linux kernel character driver (aesdchar) to demonstrate full-stack embedded Linux design.

### Goal and motivation
The primary goal and motivation of this project are to explore and demonstrate:
- Interaction between user-space applications and kernel-space drivers
- Use of Linux system calls (read, write, ioctl, llseek)
- Integration of hardware peripherals via I2C and SPI (MCP3002 ADC)  
- Implementation of a real-time interactive application in C++

### Block diagram
<img width="991" height="521" alt="Block_diagramTictactoe" src="https://github.com/user-attachments/assets/08085020-ca78-44c2-9700-57a9a6c69ecc" />


## Target Build System
This project uses **Buildroot** as the embedded Linux build system.

## Hardware Platform
The project is implemented on the Raspberry Pi 4 Model B platform.

### Hardware Components:
- Raspberry Pi 4 Model B (ARM Cortex-A72)  
- I2C OLED Display (SSD1306-based, 128x64) 
- MCP3002 ADC (SPI-based) for joystick analog input  
- GPIO/ADC Joystick module (or equivalent input device)

## Open-Source Projects Used
[Tictactoe game using Qt](https://youtu.be/_viMccjmBBk?si=Mgl5lYTzwdCMnW1Z) as reference \
[I2C and SPI setup](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)
[Wlan configuration](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)

## Previously Discussed Content
This project builds upon the following course content:

- **aesdchar driver**
  - Character device driver with circular buffer
  - File operations: read, write, llseek
- **Threading and synchronization**
  - Mutex usage in user-space and kernel-space
- **System calls**
  - open, read, write, ioctl
- **Buildroot integration**
  - Adding custom applications and kernel modules

## New Content
- I2C communication using `/dev/i2c-*`
- SPI communication using `/dev/spidev*` (MCP3002 ADC interface)
- External ADC integration (MCP3002 via SPI, since Raspberry Pi lacks built-in ADC)  
- Real-time hardware interaction
- Input device handling (joystick navigation)
- Framebuffer-style display control (OLED)
- Event-driven input handling
- Mapping hardware input to system-level commands

## Shared Material
This project is developed individually and does not reuse content from other coursework.

## Source Code Organization
- Buildroot repository will be hosted at: [Buildroot](https://github.com/cu-ecen-aeld/final-project-Jaju8756)
- Application (Tic-Tac-Toe + I2C handling) will be hosted at: [Application](https://github.com/Jaju8756/TicTacToe_s26_AESD.git)

## Project members
Jacqulin Justin

## Schedule Page
[Project schedule](https://github.com/users/Jaju8756/projects/7/views/1?groupedBy%5BcolumnId%5D=270496046)