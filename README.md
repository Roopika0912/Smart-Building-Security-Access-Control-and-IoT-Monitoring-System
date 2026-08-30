# Smart Building Security, Access Control and IoT Monitoring System

## Project Overview

The **Smart Building Security, Access Control and IoT Monitoring System** is an embedded security project developed using the **LPC2129 ARM7 microcontroller**.

The system integrates RFID, keypad, PIR, RTC, EEPROM, LCD, and UART to provide secure authentication, motion detection, event logging, and system monitoring.

## Components Used

* LPC2129 ARM7 Microcontroller
* RFID Reader
* 4×4 Matrix Keypad
* PIR Motion Sensor
* DS1307 RTC
* I2C EEPROM (AT24C08)
* 16×2 LCD
* UART

## Software Used

* Embedded C
* Keil µVision
* Flash Magic

## Features

* RFID-based user authentication
* Keypad password authentication
* PIR-based motion detection
* RTC-based date and time management
* EEPROM data and security-event storage
* LCD status and message display
* UART serial monitoring
* Modular Embedded C drivers

## Build and Run

1. Open the project in **Keil µVision**.
2. Select the **LPC2129** device.
3. Add all required `.c` files.
4. Add `header.h`.
5. Build the project.
6. Program the LPC2129 using **Flash Magic**.
7. Connect the UART serial terminal.
8. Test the RFID, keypad, PIR, RTC, and EEPROM functions.

## Team Members

* **V25BE8K9** — Kamanuru Hanumanth Reddy
* **V25BE8K10** — Kurakula Roopika
* **V25BE8G2** — Gaddiala Sravankumar
