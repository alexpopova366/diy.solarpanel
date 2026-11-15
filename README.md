<h1 align="center">diy.solarpanel</h1>

<p align="center">
  <b>Servo control for a do-it-yourself solar panel, on an STM32F429ZI</b><br>
  Project of the 3rd semester, RWTH Aachen University
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F429ZI" src="https://img.shields.io/badge/MCU-STM32F429ZI-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="STM32CubeIDE" src="https://img.shields.io/badge/IDE-STM32CubeIDE-03234B">
</p>

## Overview

The panel is turned by a hobby servo. This first version (V0.0.1) drives the servo with a PWM signal
and moves it through fixed positions; the light-following control was developed further in
[`servo_90_degree`](https://github.com/alexpopova366/servo_90_degree) and
[`Servo_LoRa`](https://github.com/alexpopova366/Servo_LoRa).

## How it works

- **PWM:** timer TIM2, channel 1.
- **Angle to pulse:** `set_servo_angle(angle)` maps 0° to 180° onto a pulse of 1 ms to 2 ms and writes
  it to `TIM2->CCR1`.
- **Sequence:** 90° for 5 s, 180° for 1 s, back to 0° for 5 s, repeated.

## Running it

1. Open `Servo.ioc` / the project in STM32CubeIDE.
2. Connect the servo signal line to the TIM2 channel 1 pin, and power the servo from 5 V.
3. Build and flash (launch configuration `Servo Debug.launch`).

## Repository layout

```
diy.solarpanel/
├── Core/          application code (Core/Src/main.c)
├── Drivers/       STM32 HAL and CMSIS
├── Debug/         build output of STM32CubeIDE
├── Servo.ioc      STM32CubeMX configuration
└── STM32F429ZITX_FLASH.ld, STM32F429ZITX_RAM.ld
```

## Author

**Aleksandra Popova**, RWTH Aachen University.
