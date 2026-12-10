# OpenDCM

An open-source iPhone and iPad app for Thermia iTec heat pumps, built with SwiftUI. It shows live data from your own Home Assistant (a flow diagram, history charts and the pump's menus) and can change a few settings through the gateway's write function, behind Face ID.

OpenDCM is **not affiliated with, endorsed by or connected to Thermia**. It does not use Thermia's name, graphics or cloud service.

> **Work in progress.** The app runs daily on my own iPhone and iPad against a Thermia iTec XT10. The source code will be published here once it is cleaned up for other installations.

## What it looks like

The overview on iPad in landscape: alarm status, the display, the live flow diagram, degree minutes, diagnosis and today's electricity split.

<img src="docs/screenshots/ipad-landscape.jpg" width="760">

| Portrait | Key values and energy |
|---|---|
| <img src="docs/screenshots/ipad-portrait.jpg" width="370"> | <img src="docs/screenshots/ipad-key-values.jpg" width="370"> |

### Pulse and Orbit

Two more live views next to the flow diagram, switched with **Flow | Pulse | Orbit** above it. Pulse is described here; Orbit is a calmer card with the operating mode, a compressor orbit that spins with Hz, indoor, outdoor and hot-water values, and the pump candidates.

Pulse Pulse is an animated control-room view: mode badge, fan speed from the outdoor unit's rpm, compressor rings that spin with Hz, the two circulation pumps (candidates, 07D0 words 16/17), the tank filled to the display's charge level, auxiliary heat steps, power and today's energy. During defrost the outdoor unit frosts over and the flow towards it reverses. A long press forces a mode, to see every animation without the pump running.

<img src="docs/screenshots/pulse.gif" width="380">

*Recorded on iPhone: live heating, then idle, hot water, TOP-UP and defrost forced with the long-press test mode.*

| iPhone | iPad |
|---|---|
| <img src="docs/screenshots/pulse-iphone.jpg" width="300"> | <img src="docs/screenshots/ipad-pulse.jpg" width="460"> |

All three views also show when hot water is blocked.

#### Circulation pumps

The two circulation pumps (07D0 words 16/17, still candidates) are shown the same way in every view: **0 %** reads "står still" (stopped), **1–10 %** reads "lägsta varv" (lowest speed) and the impeller stays still, and above 10 % the speed is shown in percent and the impeller spins.

<img src="docs/screenshots/pulse-pumps.gif" width="600">

*The three pump states in the Pulse view.*

### Home Assistant cards in the app

The view **HA-kort** shows the same JavaScript cards as the Home Assistant dashboard (Flow, Orbit and Pulse) inside the app, so a card updated in Home Assistant can be copied into the app as it is. The cards are bundled in the app and fed with the app's own live values in the same form as Home Assistant's `hass.states`. Only the selected card is on the page, and it is removed when the view is hidden, so nothing animates in the background. The cards only display values; they write nothing.

### Changing settings

Writing goes through the gateway's write function. Each change needs a Face ID unlock, and the gateway locks again as soon as the pump has confirmed the new value, or after 5 minutes without a change.

<img src="docs/screenshots/change-settings.jpg" width="760">

| Heating | Hot water and TOP-UP |
|---|---|
| <img src="docs/screenshots/write-heating.jpg" width="300"> | <img src="docs/screenshots/write-hot-water.jpg" width="440"> |

### Charts and menus

The radiator circuit is shown on its own. While hot water is charging (red band) or the pump defrosts (blue band), the sensors do not measure the radiators, so those minutes are left out of the radiator curves.

<img src="docs/screenshots/element-chart.jpg" width="760">

| Heating curve | Degree minutes | Menus |
|---|---|---|
| <img src="docs/screenshots/heating-curve.jpg" width="250"> | <img src="docs/screenshots/degree-minutes.jpg" width="250"> | <img src="docs/screenshots/menus-information.jpg" width="250"> |

| Outdoor unit today | Home screen widget |
|---|---|
| <img src="docs/screenshots/ipad-outdoor-unit.jpg" width="370"> | <img src="docs/screenshots/widget.jpg" width="380"> |

During a defrost, with today's electricity split into heating, hot water, defrost and standby:

<img src="docs/screenshots/ipad-defrost-energy.jpg" width="760">

The app is in Swedish for now. English is on the roadmap.

## Working today

- **Live display**: a dot-matrix status panel with clock, outdoor and room temperature and the pump's status symbols (compressor, heating, hot water, defrost, fan, tank level), in three styles: OpenDCM's own graphite and green, a classic blue and a retro amber LCD. While hot water is produced the tank fills from the bottom up.
- **Pulse and Orbit**: two animated live views (see above), as alternatives to the flow diagram. Same mode logic as the rest of the app, compressor frequency first. Circulation pumps shown as stopped, lowest speed or percent.
- **Home Assistant cards**: the dashboard's own Flow, Orbit and Pulse cards, shown inside the app (see above).
- **Thermia AI PRO**: the red brain icon at the top opens the [Thermia AI PRO](https://github.com/Korsberg/Thermia-AI-PRO) Home Assistant app (analysis, curve advice and learning) inside OpenDCM, through Home Assistant's ingress with the same token.
- **Live flow diagram**: animated outdoor unit, compressor, heating circuit and hot-water tank, with flow direction reversed during defrost. The radiator circuit's own supply and return are kept apart from hot-water charging: while the pump charges hot water or rests, the house shows "paused" or "idle" instead of hot-water temperatures.
- **Heating curve analysis**: the pump's actual supply setpoint per outdoor degree, plus room versus outdoor temperature, to tell whether the curve slope or a parallel offset needs adjusting.
- **Degree minutes**: history with start, stop and auxiliary heat limits, compressor runs and defrosts.
- **Diagnosis**: rule-of-thumb checks of supply versus target, ΔT, discharge pipe and room temperature.
- **Daily statistics**: compressor starts per day for two weeks, and energy per day against outdoor temperature for a month.
- **Hot water today**: number of charges, minutes, and when the last one ran.
- **Change settings**: room setpoint, heating curve and its corrections, min/max supply, heat stop, setback, hot-water mode, hot water on/off, TOP-UP and the pump's calendar (two slots with start and stop, in a compact layout). Face ID unlock, one change per unlock, confirmed by the pump, with a change log.
- **Menus**: Information and Service, mirroring the pump's own menu structure and the matching Home Assistant dashboard, including nested submenus (for example Installation → System, Sensor calibration and Version), and an extra menu for the room sensor unit (0x0A) with six sensors. Read-only, with info buttons for settings such as the room factor.
- **Alarms**: active alarm with its text, alarm history, and a separate state when the gateway cannot read the alarms.
- **Outdoor unit**: running status from the unit's own run signal, plus starts and run time today.
- **Where the electricity goes**: the heat pump's electricity split into heating, hot water, defrost and standby, for today, this month or this year, drawn as a flow (Sankey) diagram.
- **iPad layout**: two columns in landscape, stacked in portrait, larger charts.
- **Widget**: home screen and lock screen widget with operating mode and key values.

## How it works

```
Thermia iTec
   |  RS485
ESP32 (ESPHome)
   |  API
Home Assistant
   |  REST / WebSocket
OpenDCM
```

The app never talks to the pump directly. It reads entities from Home Assistant, and a change is a Home Assistant service call that the gateway carries out and confirms against the pump. The firmware that exposes the pump data is a separate project: [thermia-itec-dcm-esphome](https://github.com/Korsberg/thermia-itec-dcm-esphome).

## Status

Early development. Reading is complete; writing covers the settings above. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Requirements

- Home Assistant with the Thermia iTec entities (see [docs/HOME_ASSISTANT.md](docs/HOME_ASSISTANT.md))
- A Mac with a recent Xcode (once the source is published)
- An Apple ID (a free account works, but needs re-signing every 7 days)

## Source code

Coming soon. The app works today, but the code still contains settings for my own installation. Before it is published here, personal defaults will be removed and the entity prefix will become a setting, so it can be built for any Thermia iTec with the [DCM gateway](https://github.com/Korsberg/thermia-itec-dcm-esphome). See the [roadmap](docs/ROADMAP.md).

When published, building will take a Mac with Xcode and your own Apple ID. Address and token are entered in the app's settings and stored in the device keychain.

## Privacy

Everything stays between your phone and your Home Assistant. No analytics, no third-party servers.

## License

MIT, see [LICENSE](LICENSE).
