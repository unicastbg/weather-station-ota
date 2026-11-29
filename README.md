# ESP8266 touchscreen weather station

A desktop weather station with indoor temperature, humidity and pressure, trends, an hourly forecast, and a full-screen clock. Use the touchscreen to switch dashboards and the local web interface to configure the station.

[Read the quick user guide](docs/user-guide.md) for dashboards, Wi-Fi, night mode and everyday settings.

## Parts

- LoLin NodeMCU V3 (ESP8266, 4 MB flash, CH340 USB serial).
- TJCTM24028-SPI 2.8-inch, 240 × 320 ILI9341 SPI TFT **with resistive touch**. Look for the separate `T_*` pins when ordering.
- BME280 I²C breakout. The reference sensor uses address `0x76`. A BMP280 measures temperature and pressure only.
- Female-to-female Dupont jumper wires and a micro-USB data cable.

## Wiring

Unplug USB before wiring. `3V` is 3.3 V and `G` is ground. Use the pin labels printed on the NodeMCU.

| Module | Module pin | NodeMCU |
| --- | --- | --- |
| BME280 | VIN, GND | 3V, G respectively |
| BME280 | SCL | D1 / GPIO5 |
| BME280 | SDA | D2 / GPIO4 |
| TFT | VCC, LED | 3V |
| TFT | GND, CS | G |
| TFT | RESET | RST |
| TFT | D/C | D3 / GPIO0 |
| TFT | SDI / MOSI | D7 / GPIO13 |
| TFT | SCK | D5 / GPIO14 |
| TFT | SDO / MISO | Leave disconnected |
| Touch | T_CLK | D8 / GPIO15 |
| Touch | T_DIN | D4 / GPIO2 |
| Touch | T_DO | D6 / GPIO12 |
| Touch | T_CS | D0 / GPIO16 |
| Touch | T_IRQ | Leave disconnected |

Touch has its own software SPI connections. Leave the SD-card pins disconnected. With TFT CS grounded, the display is always selected and the SD slot cannot share its SPI bus as wired here.

## First boot

1. Download `weather-18.bin` from [Firmware 1.0.4](weather-18.bin). Connect the NodeMCU using USB and flash at address `0x0`, replacing `COMx` with your serial port. [Espressif esptool instructions](https://docs.espressif.com/projects/esptool/en/latest/esp8266/esptool/basic-commands.html#write-binary-data-to-flash-write-flash)

   ```sh
   esptool --chip esp8266 --port COMx write-flash 0x0 weather-18.bin
   ```

2. Restart and follow the four touchscreen calibration targets. Press and hold each target, then lift your finger.
3. On the touchscreen, open **Settings → Wi-Fi setup** to see the station's network name and password. Join that network and open [the setup page](http://192.168.4.1/) to select your 2.4 GHz home Wi-Fi and forecast location.
4. Once connected, use the home IP shown on the Wi-Fi setup panel or in the serial log at 115200 baud. The web interface lets you configure the startup dashboard, carousel, time zone and night schedule.

Check for firmware updates in the web settings. When the station finds a verified update, Settings 2/2 > Firmware update opens the release highlights and touchscreen installer.

## Touchscreen previews

These captures come from the firmware's desktop simulator and use sample readings.

| Room | Trends |
| --- | --- |
| ![Room dashboard](docs/touchscreen-room.png) | ![Trends dashboard](docs/touchscreen-trends.png) |

| Forecast | Clock |
| --- | --- |
| ![Forecast dashboard](docs/touchscreen-forecast.png) | ![Clock dashboard](docs/touchscreen-clock.png) |

## Optional sensors (firmware 1.0.2)

The firmware detects BME280 or BMP280 at startup and hides measurements the sensor cannot provide. A BMP280 has temperature and pressure only. Clock selections are preserved so they can be used again when supported hardware is attached.

Optional SGP40 (0x59) and VEML7700 (0x10) breakouts share the existing 3.3 V I2C bus on D1/SCL and D2/SDA. When detected, VOC index and ambient lux appear in the web dashboard and on Settings 2/2. Use suitable distribution leads or a breadboard.

SGP40 uses a 1 Hz VOC algorithm. A missed interval of two seconds or more restarts learning, including pauses caused by network requests. A BME280 supplies temperature/humidity compensation. Without both measurements the sensor uses 25 C and 50% RH defaults. VEML7700 reports lux; automatic backlight control needs additional hardware.

SGP40 readings have been tested on the reference station. VEML7700 support still needs a hardware test.

[Download the printable wiring and quick-start guide](docs/weather-station-quick-start.pdf).
## Firmware 1.0.3

- VOC index on Room, including a full-width card when SGP40 is the only sensor.
- Optional VOC item in the Clock layout: position, size, automatic status colors or a fixed color. Existing layouts and backups remain compatible.
- Web VOC range guide: green 1-150 (Typical), amber 151-399 (Elevated), red 400-500 (Very high). Learning/unavailable is gray. This relative index is not a health or danger threshold; 100 is the recent baseline.

SGP40 operation has been tested on the reference station. VEML7700 support remains physically untested.

## Firmware 1.0.4

Custom Clock layout colors now take priority in Clock-only night mode. Items using the default palette still turn amber, and automatic VOC status colors continue to follow the VOC index.
