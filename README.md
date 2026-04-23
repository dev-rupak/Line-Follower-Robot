# 🤖 Autonomous Line Follower Robot (3-Mode)

This repository contains the firmware and hardware specifications for an autonomous Line Follower Robot built using an Arduino. The project is designed to be highly adaptable, featuring three distinct control architectures depending on the track environment and the required tracking precision.

## ⚙️ Modes of Operation

This project includes three separate Arduino sketches to handle different track conditions:

### 1. Black Line Follower (`Black_line_follower.ino`)
* **Sensors:** 2x IR Sensors.
* **Environment:** Tracks a black line on a white background.
* **Logic:** Utilizes standard `IF/ELSE` conditions to process sensor triggers (HIGH/LOW) for basic directional control (Forward, Left, Right, Stop).

### 2. White Line Follower (`White_Line_follower.ino`)
* **Sensors:** 2x IR Sensors.
* **Environment:** Tracks a white line on a black background.
* **Logic:** The inverse logic of the black line follower, specifically calibrated for dark environments with light pathways.

### 3. Advanced 8-Array Sensor (`My_Line_Follower.ino`)
* **Sensors:** 8-Channel IR Sensor Array.
* **Environment:** High-speed, precision tracking.
* **Logic:** Reads 8 digital inputs and maps them to an 8-bit binary value (e.g., `B00011000`). It uses a comprehensive `switch` case structure to calculate precise positional errors, applying differential motor speeds to keep the robot perfectly centered even on sharp turns.

## 🛠️ Hardware Requirements

* **Microcontroller:** Arduino Uno / Nano
* **Motor Driver:** L298N (or similar dual H-Bridge)
* **Actuators:** 2x DC Gear Motors
* **Sensors:** 2-Channel IR module OR 8-Channel IR Array (depending on the sketch used)
* **Power:** External battery pack for the motor driver

## 🔌 Circuit & Pin Mapping

The pinouts vary depending on whether you are running the basic 2-sensor code or the advanced 8-sensor array code. 

### For 2-Sensor Setups (Black/White Line Sketches)
* **IR Sensors:** `Pin 2` (IR1), `Pin 3` (IR2)
* **Motor 1 (Right):** IN1 -> `Pin 4`, IN2 -> `Pin 5`, Enable (PWM) -> `Pin 9`
* **Motor 2 (Left):** IN1 -> `Pin 6`, IN2 -> `Pin 7`, Enable (PWM) -> `Pin 10`

### For 8-Sensor Array Setup
* **IR Sensors (8 pins):** `13, A0, A2, A3, A4, A5, 9, 8`
* **Right Motor:** IN1 -> `Pin 2`, IN2 -> `Pin 4`, Enable (PWM) -> `Pin 3`
* **Left Motor:** IN1 -> `Pin 5`, IN2 -> `Pin 7`, Enable (PWM) -> `Pin 6`

## 🚀 How to Use

1. **Assemble the Hardware:** Wire the Arduino, motor driver, and sensors according to the pin mapping above based on your chosen setup.
2. **Select the Mode:** Open the specific `.ino` file that matches your track (Black line, White line, or 8-Sensor Array) in the Arduino IDE.
3. **Upload:** Connect your Arduino via USB, select the correct COM port, and upload the code.
4. **Calibrate:** For the 8-sensor array, you may need to adjust the `motorLSpeed`, `motorRSpeed`, and `error` variables in the code depending on your motor's RPM and battery voltage.

## 📷 Gallery

![Robot View 1]
<img width="720" height="1280" alt="robo1" src="https://github.com/user-attachments/assets/622e3258-a6b8-4f67-a151-9fc6aa22980f" />


![Robot View 2]
<img width="720" height="1280" alt="robo2" src="https://github.com/user-attachments/assets/1cdaeecd-91f4-4873-a0be-1972f1480829" />


![Sensor Array]
<img width="3000" height="4000" alt="robo3" src="https://github.com/user-attachments/assets/4a9ea4a4-e50b-49a6-b348-f07f015f59a7" />
