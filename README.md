# Antenna-Rotator-System
For testing ANTENNA signal
📡 High-Precision Antenna Rotator System

This project implements an autonomous, high-precision antenna positioning system based on the ESP32 microcontroller, designed specifically for rigorous antenna pattern measurement and automated testing environments.

The system delivers industrial-grade rotational accuracy and high load capacity, making it an ideal, cost-effective solution for research, development, and hobbyist radio frequency (RF) projects.

🌟 Key Features

Ultra-High Rotational Accuracy: Achieves less than $0.1^\circ$ (0.1 degrees) rotational precision, essential for detailed measurement of antenna radiation patterns.

High Load Capacity: Capable of rotating loads up to 10 kg (kilograms), accommodating a wide range of testing antennas and fixtures.

Robust Stepper Drive: Utilizes a powerful NEMA23 motor and TB6600 driver for reliable, high-torque movement.

Embedded Control: Leverages the ESP32 for real-time control, connectivity (Wi-Fi/Bluetooth), and precise timing of step pulses.

⚙️ Technical Architecture

The rotator system follows a modular architecture combining high-power mechanics with low-power, precise embedded control.

Component

Role in the System

Key Specification

Microcontroller

ESP32 DevKit

Generates precise pulse train for stepping; handles control interface.

Motor

NEMA23 Stepper Motor

Provides high torque necessary to rotate up to 10 kg loads.

Driver

TB6600 Stepper Driver

Translates ESP32 logic signals into high-current pulses for the NEMA23 motor.

Mechanical Assembly

Custom Frame/Bearing

Ensures mechanical stability and minimizes backlash for high precision.

📐 Achieving Sub-0.1° Accuracy

Achieving such high accuracy involves careful calibration and hardware selection:

Microstepping: The TB6600 driver is configured to use microstepping (e.g., 1/16 or 1/32 microsteps) to divide the NEMA23's natural step angle (typically $1.8^\circ$) into much finer increments.

Gear Reduction (Implied): For a $0.1^\circ$ resolution, a significant gear ratio is required between the motor shaft and the antenna platform.

Calculation Example: A $1.8^\circ$ motor requires 200 full steps for $360^\circ$. To achieve $0.1^\circ$ resolution, $360 / 0.1 = 3600$ steps per revolution are needed. This is achieved through a combination of microstepping and/or mechanical gear reduction.

ESP32 Timing: The high-speed processing and accurate timer capabilities of the ESP32 ensure a consistent and stable pulse frequency to the TB6600 driver, preventing step loss under load.

⚡ Setup and Usage

Requirements

NEMA23 Motor (must be paired with appropriate power supply).

TB6600 Stepper Motor Driver.

ESP32 Development Board.

External Power Supply (e.g., 12V-36V) for the TB6600 Driver.

Pinout (Example)

ESP32 Pin

TB6600 Input

Function   GPIO 18

PUL+ / STEP

Generates the rotation step signal.

GPIO 19

DIR+ / DIR

Sets the direction of rotation (Clockwise/Counter-Clockwise).

GPIO 21

ENA+ / ENA

Enables/Disables the motor driver.

GPIO 22

Microstepping Pins (M1, M2)

Set the desired microstepping resolution.

Control Interface

The ESP32 firmware includes a control mechanism (likely a local web server or serial interface) to allow a user to command the rotation by specifying the target angle and the rotational speed.
