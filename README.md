# Smart Hand Glove for Paralyzed People Using Arduino

## Project Overview
The Smart Hand Glove is an assistive technology project developed using Arduino and five flex sensors. It detects finger movements and recognizes predefined hand gestures to identify assistance requests. The recognized request is displayed on a 16×2 LCD and transmitted to a caregiver's mobile phone through an HC-05 Bluetooth module. An LED and buzzer provide additional visual and audio alerts, especially during emergencies.

## Objectives
- Detect finger movements using five flex sensors.
- Read and process sensor values using Arduino.
- Recognize predefined hand gestures based on finger positions.
- Display assistance requests on an LCD.
- Send recognized messages to a mobile phone using Bluetooth.
- Provide visual and audio alerts using an LED and buzzer.

## Hardware Components
- Arduino Uno
- 5 Flex Sensors
- 5 × 10kΩ Resistors
- HC-05 Bluetooth Module
- 16×2 LCD Display
- 10kΩ Potentiometer for LCD contrast
- LED
- 220Ω Resistor for LED
- Buzzer
- Breadboard and jumper wires
- Hand glove

## Working Principle
1. Five flex sensors are attached to the fingers of the glove.
2. When a finger bends, the resistance of its corresponding flex sensor changes.
3. Arduino reads the analog voltage values using its ADC pins.
4. The program compares the readings with calibrated threshold values to recognize predefined gestures.
5. The corresponding assistance request is displayed on the LCD.
6. The HC-05 Bluetooth module transmits the recognized message to a paired caregiver's mobile phone.
7. The LED indicates an active assistance request, while the buzzer provides an alert for an emergency gesture.

## Gesture Recognition
- Thumb bent – NEED WATER
- Index finger bent – NEED WASHROOM
- Middle finger bent – EMERGENCY
- Ring finger bent – NEED MEDICINE
- Little finger bent – NEED HELP
- All fingers straight – SYSTEM READY

## Technologies Used
- Arduino IDE
- Embedded C/C++
- Flex Sensor Interfacing
- Analog-to-Digital Conversion (ADC)
- Sensor Calibration
- Gesture Recognition
- Bluetooth Serial Communication
- LCD Interfacing
- Digital Input and Output Control

## Applications
- Gesture-based assistive communication
- Wearable electronics
- Accessibility-focused prototypes
- Human-machine interaction
- Assistive technology for people with limited mobility

## Future Enhancements
- Develop a dedicated mobile application to receive and display assistance requests.
- Improve gesture recognition accuracy through advanced calibration and filtering.
- Add more customizable hand gestures and assistance commands.
- Develop a compact and wearable circuit design.
- Explore wireless notification systems for caregivers.

## Project Outcome
This project demonstrates the integration of flex sensors, Arduino, Bluetooth communication, LCD display, LED and buzzer to develop a gesture-based assistive communication prototype. It provides a practical demonstration of embedded systems, sensor interfacing, gesture recognition and wireless communication.
