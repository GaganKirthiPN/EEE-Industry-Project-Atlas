# 4. Industrial Robotics and Embedded Systems

## Track focus
Microcontroller firmware, embedded Linux, real-time systems, industrial communication, sensors, controls, robotics, and factory automation.

**Source-workbook budget reference:** Rs. 10,000-22,000. This is a source estimate, not a current quotation.  
**Source-workbook sectors:** automotive electronics, factory automation, robotics, and medical technology.  
**Tools listed in the source:** Embedded C/C++, STM32CubeIDE, FreeRTOS, Yocto Linux, ROS 2, and CODESYS.

## Skills to develop
- C/C++, pointers, memory, interrupts, timers, DMA, watchdogs, and peripheral drivers.
- UART, SPI, I2C, CAN, Modbus, Ethernet, and protocol debugging.
- RTOS task scheduling, queues, semaphores, timing, and fault recovery.
- Sensor calibration, signal conditioning, data logging, and control fundamentals.
- Linux basics, device interfaces, Python automation, Git, and test automation.
- PLC concepts, state machines, HMI/SCADA integration, and industrial safety principles.

## Portfolio project routes

| Level | Project | Evidence to publish |
|---|---|---|
| Foundation | Reusable MCU driver library with unit tests | Drivers, API documentation, tests, logic-analyser traces |
| Foundation | Multi-sensor data logger with calibration workflow | Firmware, raw CSV, calibration plots, fault logs |
| Intermediate | FreeRTOS condition-monitoring node | Task design, timing measurements, communication-loss recovery |
| Intermediate | Modbus RTU/TCP device simulator and HMI | Register map, simulator, HMI screens, protocol tests |
| Intermediate | CAN-based motor telemetry simulator | Message database, firmware/simulator, bus logs |
| Advanced | ROS 2 mobile-robot simulation with safety states | Node graph, launch files, simulation, test evidence |
| Advanced | Secure device provisioning and signed firmware-update demo | Threat model, boot/update flow, negative tests |

## Suggested roles to research
Embedded Firmware Engineer, Embedded Linux Engineer, Controls Engineer, PLC/SCADA Engineer, Industrial IoT Engineer, Robotics Integration Engineer, and Firmware Validation Engineer.

## Deliverables
Publish source code, architecture, pin/peripheral maps, protocol specifications, test automation, logs, timing measurements, fault-injection results, and build instructions. Identify the exact board, toolchain, RTOS, and versions used.

## Safety
Keep home prototypes at safe extra-low voltage. Do not control live industrial machinery, robot arms, vehicles, medical devices, or safety functions. Use simulation or guarded training equipment under qualified supervision.

Company names in the source datasets are research leads only; they do not establish employer endorsement or internal project requirements.
