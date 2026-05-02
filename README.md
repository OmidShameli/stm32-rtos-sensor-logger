# STM32 RTOS Sensor Logger

## Overview
This project demonstrates a real-time data logging system using STM32 and FreeRTOS.

## Features
- Periodic data acquisition using RTOS software timer
- Event-driven architecture (no polling)
- Inter-task communication using message queues
- Modular multi-task design (Sensor, Processing, UART)

## Architecture
Timer → Event → SensorTask → Queue → ProcessingTask → Queue → UartTask

## Technologies
- STM32
- FreeRTOS (CMSIS V2)
- UART Communication

## Key Concepts
- Task scheduling
- Queue-based communication
- Event flags
- Software timers
- Modular embedded
