# AttendX
I created a Smart attendance taking system using ESP32 sensor when we tap a rfid card the sensor reads the unique uid and provide details of attendance through website the faculty are able to modify the present or absent incase provide od also 
# AttendX – Smart RFID Attendance Management System

## Overview
AttendX is an RFID-based Smart Attendance Management System designed to automate student attendance tracking. The system uses an ESP32 microcontroller and an RC522 RFID reader to identify students through RFID cards.

When a student scans their RFID card, the system identifies the student and displays their name and attendance status on an LCD screen. A buzzer and LED provide instant feedback.

## Features
- RFID-based student identification
- Automatic attendance marking
- ESP32 microcontroller integration
- RC522 RFID reader
- 16x2 LCD status display
- Buzzer notification
- LED indication
- Future integration with a web-based dashboard
- Attendance record management

## Hardware Requirements
- ESP32 DevKit V1
- RC522 RFID Reader
- RFID Cards
- 16x2 LCD Display
- Active Buzzer
- LEDs
- Breadboard
- Jumper Wires

## Software Requirements
- Arduino IDE
- ESP32 Board Package
- MFRC522 Library
- LiquidCrystal Library

## Working Principle
1. The student scans their RFID card.
2. The RC522 reader reads the card UID.
3. ESP32 processes the scanned UID.
4. The system identifies the student.
5. The LCD displays the student's name and attendance status.
6. The buzzer and LED provide confirmation.

## Project Structure
```text
AttendX/
├── README.md
├── LICENSE
├── .gitignore
├── hardware/
│   ├── circuit-diagram/
│   └── components-list/
├── firmware/
│   └── AttendX.ino
├── software/
│   ├── frontend/
│   └── backend/
└── documentation/
    ├── project-abstract.pdf
    └── project-images/
```

## Future Enhancements
- Web-based admin dashboard
- Firebase database integration
- Real-time attendance monitoring
- Student attendance history
- Admin attendance management
- OD and attendance correction management

## Project Status
Hardware development and firmware implementation.

## Developer
**Prajin**  
ECE Student | KPIET College

GitHub: [@prajinvadivel](https://github.com/prajinvadivel)

---

⭐ If you find this project interesting, consider giving this repository a star!
