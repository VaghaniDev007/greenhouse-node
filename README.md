# Greenhouse Sensor + Fan Node (Rev A)

A Wi-Fi board that measures temperature and humidity and switches a small 5 V fan.

> **Status:** ERC and DRC reports are clean. The board has **not** been built or tested. Firmware is not included.

![Top view](images/Sensor-board-top.png)
![Bottom view](images/Sensor-board-bottom.png)

## Features
- ESP32-C3-MINI-1 module (Wi-Fi)
- SHT40 temperature and humidity sensor on a slotted tab (I2C address 0x44)
- USB-C for 5 V power and programming
- 5 V fan output on screw terminals, 100 mA maximum
- Reset and boot buttons, status LED
- 2 layers, 60 x 40 mm, four M3 mounting holes

## Pin map
| Function | GPIO |
|---|---|
| I2C SDA | 4 |
| I2C SCL | 5 |
| Status LED | 6 |
| Fan control | 7 |
| USB D- / D+ | 18 / 19 |

## Folders
- `hardware/`: KiCad 10 project files
- `gerbers/`: manufacturing files
- `docs/`: schematic PDF, ERC and DRC reports
- `images/`: board renders
