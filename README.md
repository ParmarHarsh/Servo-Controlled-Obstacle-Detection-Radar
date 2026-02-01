# Servo-Controlled Obstacle Detection Radar

## Project Overview

This project implements a servo-controlled obstacle detection system using an ultrasonic sensor to scan a 150-degree arc for nearby objects. The system consists of an Arduino microcontroller that controls a servo motor to sweep the sensor, measures distances, and provides local alerts via an LCD display, LED, and buzzer. Real-time data is transmitted to a computer where a Processing application visualizes the scan results as a radar display.

The system demonstrates basic robotics concepts including sensor integration, motor control, and serial communication for creating an interactive obstacle detection radar.

## Features

- 150-degree servo sweep (15° to 165°) for obstacle scanning
- Ultrasonic distance measurement with 2-400cm range
- Local alerts when obstacles are detected within 19cm
- LCD display showing system status ("Base: Safe" or "Base: Attacked")
- LED and buzzer activation for proximity warnings
- Real-time radar visualization in Processing
- Serial communication between Arduino and computer
- Color-coded radar display (green for safe distances, red for danger zone)

## Tech Stack

### Languages
- C++ (Arduino)
- Java (Processing)

### Frameworks / Libraries
- Arduino Servo library
- Arduino Wire and LiquidCrystal_I2C libraries
- Processing Serial library

### Tools / Platforms
- Arduino IDE
- Processing IDE
- Arduino Uno (or compatible microcontroller)

### Hardware
- Servo motor
- HC-SR04 ultrasonic sensor
- 20x4 I2C LCD display
- LED
- Buzzer

## Project Architecture / Workflow

The system operates with a dual-component architecture:

1. **Arduino Component**: The microcontroller continuously sweeps the servo motor from 15° to 165° and back, taking ultrasonic distance measurements at each position. When an obstacle is detected within 19cm, it activates local alerts (LCD message, LED, buzzer). Distance and angle data is sent via serial communication in the format "angle,distance."

2. **Processing Component**: The visualization application reads serial data from the Arduino and renders a radar display. It shows concentric distance circles (5cm intervals), angle reference lines, a rotating sweep line indicating current scan position, and detected objects as colored blips on the radar.

Data flows from the ultrasonic sensor through the Arduino to the Processing application, enabling real-time visualization of the obstacle detection process.

## Setup & Installation

### Prerequisites
- Arduino IDE (version 1.8 or later)
- Processing IDE (version 3.0 or later)
- Arduino Uno or compatible microcontroller
- Required hardware components (servo, ultrasonic sensor, LCD, LED, buzzer)

### Hardware Setup
1. Connect the servo motor to Arduino pin 8
2. Connect ultrasonic sensor trigger to pin 9, echo to pin 10
3. Connect LED to pin 4, buzzer to pin 5
4. Connect I2C LCD display (address 0x27)
5. Connect Arduino to computer via USB

### Software Installation
1. Open `arduino_code.ino` in Arduino IDE
2. Select the correct board and port
3. Upload the code to Arduino
4. Open `processing_software_code.pde` in Processing IDE
5. Update the serial port in line 22 to match your Arduino's port (e.g., "/dev/tty.usbmodem101" for macOS)
6. Run the Processing sketch

## Usage

1. Power on the Arduino (code runs automatically)
2. Launch the Processing application
3. The radar display will show the scanning process
4. The servo will continuously sweep while measuring distances
5. Objects within 19cm will trigger local alerts on the Arduino hardware
6. The Processing radar shows real-time position and distance of detected objects

## Results / Output

The system provides both hardware and software outputs:

- **Hardware Output**: LCD displays status messages, LED illuminates, and buzzer sounds when obstacles are within 19cm range
- **Software Output**: 600x600 pixel radar visualization showing:
  - Concentric circles representing 5cm, 10cm, 15cm, and 20cm ranges
  - Radial lines at 30-degree intervals
  - Yellow rotating sweep line indicating current scan angle
  - Green/red circular blips showing detected objects (green = safe, red = danger zone)
  - Status text and angle/distance readings when objects are detected

## Key Learnings / Concepts Demonstrated

- Embedded systems programming with Arduino
- Sensor integration and data acquisition (ultrasonic ranging)
- Motor control using PWM and servo libraries
- Serial communication protocols for device-to-computer data transfer
- Real-time data visualization and GUI development
- Hardware-software integration for robotics applications
- Trigonometric calculations for radar-style positioning
- Event-driven programming for alert systems

## Future Improvements

- Implement adjustable detection thresholds via serial commands
- Add support for multiple ultrasonic sensors for wider coverage
- Include data logging capabilities for scan history
- Enhance radar visualization with trail effects or 3D representation