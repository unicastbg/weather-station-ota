# Weather Station quick guide

For firmware 1.0.4. For assembly and pin connections, see the [printable wiring guide](weather-station-quick-start.pdf).

## What’s on the screen

Tap a bottom tab or swipe left or right to move between dashboards. On **Clock**, tap anywhere to reveal the tabs, then tap a tab to switch. The gear at the top opens **Settings**.

| Dashboard | What it shows |
| --- | --- |
| **Room** | Live indoor readings from the connected sensors. A BME280 gives temperature, humidity and pressure. A BMP280 gives temperature and pressure. With an SGP40, Room also shows the VOC index. |
| **Trends** | Tap a metric to see the last hour or 24 hours of temperature, humidity or pressure, depending on your sensor. History builds up as readings arrive and starts over after a restart. |
| **Forecast** | The next hourly prediction and following hours for your chosen location. The forecast needs internet access and may show cached data while offline. |
| **Clock** | The current time and any date or sensor items you’ve enabled. Use **Dashboards → Clock layout editor** on the web page to show, move, resize or recolor items. With an SGP40, you can add the VOC index with automatic status colors. |

The optional **SGP40** reports a relative VOC index. Green **1–150** means typical, amber **151–399** means elevated, and red **400–500** means very high. Around **100** is the recent baseline. These ranges describe changes in VOC levels and do not establish health limits. A dash or **Learning / unavailable** means there is no valid reading yet. An optional **VEML7700** shows ambient light in lux in web readings and on **Settings 2/2**.

## Get to the web page

| Situation | What to do |
| --- | --- |
| **Connected to your router** | Join the same local network on your phone or computer and open the station’s local IP address. You can see it beside **Settings → Wi-Fi setup** when connected. |
| **First setup or changing networks** | On the station, open **Settings 1/2 → Wi-Fi setup**. Join the hotspot using the name and password shown on the screen, then go to [192.168.4.1](http://192.168.4.1/). Under **Wi-Fi and location**, select your 2.4 GHz network, enter its password and choose a forecast location. Select **Save and connect**. |
| **Router is unavailable outside night mode** | The station retries the saved network and can open its setup hotspot automatically while trying to reconnect. It can run the hotspot and connect to your router at the same time. The hotspot closes about two minutes after the router connection is established, while the router connection stays up. |
| **Wi-Fi is off for the night** | Open **Settings 1/2 → Wi-Fi setup** on the touchscreen. This opens the hotspot and gives you a 15-minute Wi-Fi window. If the station reconnects to the router, the hotspot can close after about two minutes. You can continue using the station’s router address until the wake window ends. If night mode is still active, both Wi-Fi connections then turn off. |

## Where to change settings

The web page also shows live readings, graphs and the forecast. Use its settings sections for the following controls.

| Section | What you can change or check |
| --- | --- |
| **Dashboards** | Pick the startup dashboard and which dashboards rotate. Set the time per dashboard from 10 seconds to 5 minutes. Open the Clock layout editor here. |
| **Night mode** | Set local start and end times for turning off Wi-Fi. Optionally switch to Clock, pause rotation and sample the temperature, humidity or pressure sensor less often. The clock keeps time after it has synced, and Wi-Fi returns at the scheduled end. The display backlight stays on. |
| **Time and time zone** | Set your standard UTC offset and daylight saving rule. Use the default time servers or enter a custom NTP server. These settings also determine when night mode starts and ends. |
| **Sensor** | Set the daytime interval for room temperature, humidity and pressure from 1 second to 1 hour. The touchscreen’s **Sensor interval** changes the same setting. Forecast refreshes follow a separate schedule. |
| **Firmware** | Check for an update, read the highlights and install it while connected to a network with internet access. The same controls are on **Settings 2/2 → Firmware update**. Keep USB power connected during installation. |
| **Backup and restore** | Export or restore your station settings and touch calibration. Wi-Fi names and passwords are excluded. |
| **Device resources** | Check used and available memory and storage. You can also open this from **Settings 2/2**. |

To redo touchscreen calibration, use **Settings 1/2 → Touch calibration** on the station.
