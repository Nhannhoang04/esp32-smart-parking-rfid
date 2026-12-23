# ESP32 Smart Parking RFID

## Four-slot automated parking prototype

[![Platform](https://img.shields.io/badge/platform-ESP32--C3-2ea44f)](https://www.espressif.com/en/products/socs/esp32-c3)
[![Language](https://img.shields.io/badge/language-C%2FC%2B%2B-00599C)](https://isocpp.org/)
[![RFID](https://img.shields.io/badge/input-MFRC522%20RFID-12627A)](https://github.com/miguelbalboa/rfid)
[![Status](https://img.shields.io/badge/status-academic%20prototype-orange)](#limitations)

This two-person academic project is an ESP32-C3 parking prototype that combines RFID access control, infrared vehicle detection, servo barriers and a local I2C LCD interface. The firmware demonstrates how a microcontroller coordinates several peripherals through a simple state-based control flow.

## Demo flow

~~~text
RFID card presented -> Validate card -> Check capacity
        |                   |                 |
    Invalid card        Full parking      Available slot
   keep gate closed    show status       open barrier
                                             |
                                      detect vehicle
                                             |
                                       close barrier
~~~

## Features

- Four parking slots
- MFRC522 RFID card verification over SPI
- Entry and exit vehicle detection with infrared sensors
- Two SG90 servo barriers controlled by PWM
- 16x2 I2C LCD status and fee display
- Capacity handling for full and available parking states
- Invalid-card handling and gate sequencing
- Boot recovery logic for a more stable prototype demo

## Hardware

| Component | Role | Interface |
| --- | --- | --- |
| ESP32-C3-MINI-1 DevKit | Main controller | GPIO, SPI, I2C, PWM |
| MFRC522 | RFID card reader | SPI |
| IR sensors | Vehicle detection | Digital GPIO |
| 16x2 LCD module | Local status display | I2C |
| 2 x SG90 servo | Entry and exit barriers | PWM |

## Firmware responsibilities

1. Initialize the controller, peripherals and display.
2. Read and validate an RFID card.
3. Check whether a parking slot is available.
4. Open and close the appropriate barrier.
5. Detect vehicle movement with the IR sensors.
6. Track guest parking duration and calculate the displayed fee.
7. Recover to a usable idle state after a reset or invalid operation.

## Repository layout

Use this layout if the repository currently contains only the initial README

~~~text
esp32-smart-parking-rfid/
├── src/
│   └── smart_parking_rfid.ino
├── docs/
│   ├── wiring-diagram.png
│   └── state-machine.md
├── media/
│   ├── prototype.jpg
│   └── demo.gif
├── README.md
└── LICENSE
~~~

Rename the source file and folders to match the actual repository before committing. Do not keep files in this example layout if they do not exist.

## Getting started

1. Install Arduino IDE or PlatformIO.
2. Add the ESP32 board package and select the ESP32-C3 target.
3. Install the RFID, LCD and servo libraries used by the source code.
4. Wire the peripherals according to the project diagram and confirm the pin definitions.
5. Upload the firmware.
6. Open the serial monitor and test invalid cards, valid cards, a full parking state and vehicle detection.

## Validation checklist

- [ ] A valid RFID card opens the correct barrier.
- [ ] An invalid card leaves the barrier closed.
- [ ] The full-capacity state prevents entry.
- [ ] The IR sensors detect entry and exit consistently.
- [ ] The LCD shows the correct parking status.
- [ ] Both servos return to a safe closed position after reset.
- [ ] The fee calculation matches the intended project rule.

## Limitations

This is an academic prototype. It does not include production access-control security, anti-passback enforcement, a database, remote monitoring, payment integration or a weatherproof mechanical installation. RFID credentials are suitable for a classroom prototype and should not be treated as secure production credentials without additional authentication and key management.

## Team and contribution

Hoang Nguyen Trong Nhan and teammate, Electronics & Telecommunications Engineering, University of Technology and Education - The University of Da Nang.

Both team members shared the hardware integration and firmware development work.

## License

Add a license before distributing the code publicly. Choose a license that matches the team's ownership and university requirements.
