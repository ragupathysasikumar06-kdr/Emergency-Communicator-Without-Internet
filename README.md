# Emergency Communicator Without Internet

## Project Overview

An ESP32-based emergency communication system designed to enable offline SOS communication using LoRa wireless technology. The system integrates GPS location tracking and an OLED display to support communication in areas without internet or cellular connectivity.

## Problem Statement

During natural disasters, trekking and rescue operations, internet and mobile networks may become unavailable. This project explores an alternative communication method using long-range radio technology.

## Objectives

- Enable emergency communication without internet.
- Transmit SOS messages using LoRa.
- Obtain GPS location coordinates.
- Display emergency alerts on an OLED screen.
- Develop a low-cost emergency communication prototype.

## Hardware Components

| Component | Specification |
|---|---|
| Microcontroller | ESP32 DevKit V1 |
| LoRa Module | SX1278 RA-02 |
| GPS Module | NEO-6M |
| Display | 0.96-inch OLED I2C |
| Input | SOS Push Button |

## Software and Technologies

- Arduino IDE
- Zen Circuit Lab
- Embedded C/C++
- LoRa Communication
- UART Communication
- SPI Protocol
- I2C Protocol
- NMEA GPS Data Parsing

## Working Principle

1. The user presses the SOS button.
2. The ESP32 obtains location information from the GPS module.
3. The emergency message and coordinates are transmitted through LoRa.
4. The receiving node processes the emergency message.
5. The OLED displays the received alert.

## Prototype Validation

- ESP32 program execution tested.
- OLED display tested.
- SOS alert reception tested.
- GPS NMEA data reception tested.
- GPS coordinate extraction verified.

Full end-to-end field testing and communication range validation are not yet documented.

## Applications

- Disaster management
- Search and rescue operations
- Remote area communication
- Trekking and mountain safety
- Emergency response systems

## Future Enhancements

- LoRa mesh networking
- Battery optimization
- Multiple emergency nodes
- Message encryption
- Portable wearable integration

## Developer

**Ragupathy S**

B.E. Electronics and Communication Engineering

Dhanalakshmi Srinivasan Engineering College

**Domain:** Embedded Systems and Wireless Communication
