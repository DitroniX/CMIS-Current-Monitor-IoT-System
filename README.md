# CMIS (Current Monitor IoT System) SDK

<!-- ditronix-project-overview -->
CMIS is a retained ESP32 evaluation project for multi-channel current and voltage monitoring.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/cmis/) · [Code docs](https://docs.ditronix.net/code/CMIS-Current-Monitor-IoT-System/) · [GitHub Wiki](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/wiki/Updates) · [Discussions](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Status | Evaluation board; no longer supported. |
| Controller | ESP32-WROOM. |
| Current sensing | Four isolated bidirectional AC/DC current sensors. |
| Interfaces | SPI, I²C and OLED display connections. |
| Development | Bring-up examples and board configuration notes. |
<!-- /ditronix-project-at-a-glance -->

CMIS features include ESP32 MODBUS EEPROM CT Clamp Multi-Current Voltage



UPDATE: 20th April 2026.  This evaluation board is no longer supported.

![Display-Type-B](https://ditronix.net/wp-content/uploads/2022/09/CMIS-1-2209-102-PCB-Populated-No-PTH-scaled.jpg?raw=true)

Specification overview:

- Espressif ESP32 WROOM
	2.4GHz Wi-Fi and Bluetooth LE MCU module, with dual core CPU
- AT24C64 EEPROM
	For storing parameters, calibration data etc.
- 4 x Isolated Bi-directional Current Sensors AC/DC Maximum ±100A
	ACS758 100A (ACS758LCB-100B-PFF-T), Hall Effect based, Linear Current Sensor
	Large Quality Terminal Blocks suitable for 20 AWG up to 6 AWG, 10mm², Rated 52A 300V
- ADC 12-bit Resolution
	Using ESP32 Internal ADCs
- CT Clamp Input
	With or without Burden Resistor
	Suitable for popular SCT013 YHDC
- On-board Temperature Sensor
	NTC (range -40ºC to +125ºC)
- USB UART
	Micro USB.   Uses the popular CH340 for ease of developing code, flashing and debugging
- OLED Display Connections
	I2C
- DC Power LED (red)
- RGB LED (firmware controlled)
- SPI and I2C Connections
- DAC Output
	with LP/HP filter options (unpopulated R/C)
- On board 3V3 and 5V LDO Voltage Regulators
	PCB 7-15V DC Input
- D1 Mini, Software Compatible
	No drivers normally needed
- PCB Size 100mm x 95mm

Remember!
- Our SDKs are WeMos D1 Mini flashing compatible
- Set the BOARD to ESP32 DEV Module (or similar).
- You can also set the BAUD rate to 921600 to speed up flashing.
- The SDK does NOT need external power to flash.  It will take Power from the USB 5V.
*You may though need to provide external DC for power up all the SDK functions.*

The purpose of our test code is to cycle through the various main functions of the board as part of bring up testing.

All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed.  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.


## Purchase

Check the DitroniX website for CMIS boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/CMIS-Current-Monitor-IoT-System/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── CMIS_1_Test_Code_I2C_Scanner_EEPROM/
├── CMIS-1_Test_Code_Calibrate_Current_Sensor/
├── CMIS-1_Test_Code_Calibrate_Current_Sensor_Averaging/
├── CMIS-1_Test_Code_CT_Clamp/
├── CMIS-1_Test_Code_CT_Clamp_and_OLED_Display/
├── CMIS-1_Test_Code_NTC_Temperature/
├── CMIS-1_Test_Code_OLED/
├── CMIS-1_Test_Code_RGB_LED/
├── CMIS-1_Test_Code_Wifi/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
