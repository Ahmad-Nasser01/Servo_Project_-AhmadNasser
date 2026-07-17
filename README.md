# Servo Motor Sweep and Hold Control

## Project Description
This project demonstrates the control of 4 Micro Servo motors using an Arduino Uno. The system is designed to perform two distinct actions:

* **Sweep Motion:** All four motors simultaneously execute a "sweep" pattern (moving from 0° to 180° and back to 0°) for a duration of exactly 2 seconds.
* **Hold Position:** After the 2-second interval, all motors stop and maintain a fixed position at 90 degrees.

## Hardware Components
* Arduino Uno R3
* Breadboard
* 4x Micro Servo Motors
* External 5V Power Supply
* Jumper Wires

## Circuit Connections
The signal wires for the servos are connected to the Arduino digital pins as follows:
* **Servo 1:** Pin 6
* **Servo 2:** Pin 9
* **Servo 3:** Pin 10
* **Servo 4:** Pin 11
* **Power:** All servos are connected to an external 5V Power Supply, with a common ground (GND) connected to the Arduino GND pin.

## Logic Implementation
The code utilizes the `millis()` function to precisely measure the 2-second time window for the sweep action. Once the timer exceeds 2000ms, the code exits the loop and issues the `write(90)` command to all servo objects.

## Simulation
* **Platform:** Tinkercad
* **Result:** The simulation runs successfully, with all 4 motors performing the required sweep movement and locking at 90 degrees as specified.
