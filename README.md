# 🔥 Fire Fighting Robot using Arduino

## 📌 Project Overview

The **Fire Fighting Robot** is an Arduino-based automated robot designed to detect and extinguish fire. The robot uses sensors to identify flames, moves towards the fire source using DC motors, and activates a water pump system to put out the fire.

This project demonstrates the use of robotics, embedded systems, motor control, and automation for safety applications.

---

## 🚀 Features

* 🔥 Automatic fire detection
* 🤖 Robot movement using DC motors
* 💧 Water spraying mechanism using submersible pump
* 🎯 Servo-controlled nozzle direction
* ⚡ Battery-powered portable system
* 🧠 Arduino-based control system
* 🔌 Simple hardware connections using jumper wires

---

## 🛠️ Components Used

| Component                         | Purpose                            |
| --------------------------------- | ---------------------------------- |
| Arduino UNO                       | Main controller of the robot       |
| Flame Sensor                      | Detects fire/flame source          |
| DC Motors                         | Provides robot movement            |
| Motor Driver Module (L298N/L293D) | Controls motor speed and direction |
| Servo Motor                       | Rotates water nozzle               |
| Submersible Water Pump            | Pumps water to extinguish fire     |
| Battery / Power Supply            | Provides power to the robot        |
| Jumper Wires                      | Circuit connections                |
| Robot Chassis                     | Robot body structure               |
| Wheels                            | Movement support                   |
| Water Container                   | Stores water                       |

---

## ⚙️ Working Principle

1. The flame sensor continuously scans the surroundings.
2. When fire is detected, the Arduino processes the sensor data.
3. The motor driver moves the robot toward the fire location.
4. After reaching the fire source:

   * Robot stops movement.
   * Servo motor adjusts the water pipe direction.
   * Submersible pump turns ON.
5. Water is sprayed until the flame is extinguished.

---

## 🔌 Circuit Connections

### Motor Driver

* Motor Driver IN pins → Arduino Digital Pins
* Motor Driver OUT pins → DC Motors
* Motor Driver Power → External Battery

### Flame Sensor

* VCC → Arduino 5V
* GND → Arduino GND
* Signal → Arduino Input Pin

### Servo Motor

* VCC → 5V
* GND → GND
* Signal → Arduino PWM Pin

### Water Pump

* Connected through motor driver/relay module
* Powered using external supply

---

## 💻 Software Requirements

* Arduino IDE
* Arduino C/C++
* Servo Library

---

## 🔋 Power Supply

The robot uses an external battery pack to provide sufficient power for:

* Arduino board
* DC motors
* Servo motor
* Water pump module

Separate power supply for motors is recommended to avoid voltage drops.

---

## 🎯 Applications

* Fire safety demonstration projects
* Robotics learning
* Automation experiments
* Embedded system projects
* Mini rescue robot prototypes

---

## 🔮 Future Improvements

* Add ultrasonic obstacle detection
* Add wireless control using Bluetooth/WiFi
* Improve fire detection range
* Add camera monitoring
* Implement autonomous navigation

---

## 👨‍💻 Developed By

**Sazid Sheikh**

Arduino Based Fire Fighting Robot Project
