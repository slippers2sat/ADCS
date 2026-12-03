# ADCS

Firmware for the satellite Attitude Determination and Control System (ADCS). This STM32F1 project combines accelerometer, gyroscope, and magnetometer measurements with attitude estimation, B-dot magnetic control, UART communication, and onboard flash storage support.

## Overview

ADCS provides embedded C firmware for a CubeSat attitude-control subsystem. The software reads inertial and magnetic sensor data, estimates spacecraft attitude, calculates magnetic moments, and drives magnetorquer actuators to perform attitude control.

The project addresses:

- Measuring angular velocity and linear acceleration.
- Reading three-axis magnetometer data.
- Estimating spacecraft attitude using EKF and complementary estimator code.
- Calculating B-dot control magnetic moments.
- Driving Y- and Z-axis magnetorquers through PWM.
- Communicating with the onboard computer through UART.
- Supporting local data storage through LittleFS and NOR flash drivers.

## Features

- MPU6500 accelerometer and gyroscope support over SPI
- LSM9DS1 magnetometer support over SPI
- IMU initialization, raw register reads, and sensor conversion
- EKF attitude estimation with accelerometer measurements
- Complementary attitude-estimator support
- B-dot detumbling control algorithm
- Forward and reverse PWM control for Y- and Z-axis magnetorquers
- OBC handshake and command reception through UART
- Six-axis sensor telemetry encoding
- Debug UART output
- LittleFS integration for onboard storage
- NOR flash read and write support
- STM32CubeIDE and STM32CubeMX project configuration

## Technologies Used

- C
- STM32CubeIDE
- STM32CubeMX
- STM32F1 HAL
- CMSIS
- STM32F103C8Tx
- SPI, UART, GPIO, timers, and PWM
- LittleFS
- GNU Make / Eclipse project configuration

## Hardware and Peripherals

The `ADCS_S2S.ioc` configuration uses the following peripherals:

| Interface | Purpose |
| --- | --- |
| SPI1 | MPU6500 and LSM9DS1 sensor communication |
| SPI2 | NOR flash interface |
| USART1 | 115200-baud debug or subsystem UART |
| USART3 | 115200-baud onboard-computer UART |
| TIM1 | One-second ADCS control and telemetry timing |
| TIM3 | Y- or Z-axis magnetorquer PWM outputs |
| TIM4 | Y- or Z-axis magnetorquer PWM outputs |

The firmware runs from an external 8 MHz oscillator with a configured 72 MHz system clock.

## Installation

### Prerequisites

- STM32CubeIDE
- STM32F1 HAL support
- ST-Link or compatible debug probe
- STM32F103C8Tx-based ADCS hardware
- MPU6500, LSM9DS1, magnetorquers, and the configured flash hardware

### Clone and Import

```bash
git clone https://github.com/slippers2sat/ADCS.git
cd ADCS
```

Open STM32CubeIDE:

1. Import the repository as an existing STM32 project.
2. Open `ADCS_S2S.ioc` to review or regenerate the CubeMX configuration.
3. Build the project with **Project → Build Project**.
4. Flash the firmware using an ST-Link or compatible programmer.

## Usage

After resetting the board, the firmware:

1. Initializes the STM32 system clock, GPIO, SPI, UART, and timers.
2. Waits for a handshake command from the onboard computer.
3. Waits for an enable command.
4. Initializes the LSM9DS1 and MPU6500 sensors.
5. Reads and filters IMU and magnetometer data.
6. Calculates attitude and attitude error.
7. Runs B-dot control and energizes the magnetorquers when required.
8. Transmits telemetry to the OBC through UART.

The telemetry packet can contain scaled 16-bit values for:

- Gyroscope angular rates
- Magnetometer field measurements
- Estimated roll, pitch, and yaw
- Magnetic-moment components
- Magnetorquer duty-cycle data

## Project Structure

```text
.
├── Core/
│   ├── Inc/                 # Application headers and HAL configuration
│   ├── Src/                 # ADCS, sensor, control, storage, and HAL sources
│   └── Startup/             # STM32 startup assembly
├── Drivers/
│   ├── CMSIS/               # ARM CMSIS and STM32 device definitions
│   └── STM32F1xx_HAL_Driver/# STM32 HAL source and headers
├── Debug/                   # Build/debug artifacts
├── ADCS_S2S.ioc             # STM32CubeMX configuration
├── ADCS_S2S Debug.cfg       # Debug probe configuration
├── ADCS_S2S Debug.launch    # STM32CubeIDE launch configuration
└── STM32F103C8TX_FLASH.ld   # Flash linker script
```

### Important Source Files

- `Core/Src/main.c` — system initialization and main control loop
- `Core/Src/IMU.c` — combined sensor acquisition and filtering
- `Core/Src/MPU_sensor.c` — MPU6500 accelerometer and gyroscope driver
- `Core/Src/Mag_sensor.c` — LSM9DS1 magnetometer driver
- `Core/Src/EKF.c` — extended Kalman filter attitude estimation
- `Core/Src/estimator.c` — additional attitude-estimator logic
- `Core/Src/Bdot.c` — B-dot magnetic-detumbling algorithm and magnetorquer control
- `Core/Src/OBC_Handshake.c` — onboard-computer communication
- `Core/Src/littlefs_driver.c` — LittleFS storage integration
- `Core/Src/nor.c` — NOR flash support

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Add or update configuration documentation for hardware-dependent changes.
4. Test sensor, UART, PWM, and estimator changes on target hardware.
5. Submit a pull request describing the implementation and test procedure.

Please verify calibration values, PWM limits, and sensor axis conventions before deploying attitude-control changes.

## License

No standalone license file is currently present in this repository. Source headers indicate use of STMicroelectronics BSD-licensed components. Project license terms should be confirmed before redistribution.

## Acknowledgements

- Antarikchya Pratisthan Nepal
- STMicroelectronics for STM32 HAL and CMSIS
- Contributors to the MPU6500, LSM9DS1, LittleFS, and ADCS implementations