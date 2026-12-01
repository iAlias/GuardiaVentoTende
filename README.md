# Guardia Vento Tende

**Retract the awning before the wind tears it off.**

[![Platform](https://img.shields.io/badge/platform-Home%20Assistant-41bdf5)](https://www.home-assistant.io/)
[![Home Assistant Marketplace](https://img.shields.io/badge/Marketplace-custom%20repository-41BDF5)](https://www.home-assistant.io/)
[![Version](https://img.shields.io/badge/version-1.1.3-blue)](custom_components/guardia_vento_tende/manifest.json)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[![Buy me a coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇮🇹 [Leggi in italiano](README.it.md)

An awning left open in a strong gust is the most expensive thing the wind can
break on a terrace: the arm bends, the fabric tears, and the repair costs
more than the entire home-automation setup around it. This Home Assistant
integration watches the wind at your coordinates and raises an alert before
it happens, so an automation can retract the awning on its own.

No API key, no account, no sensor to buy: the data comes from
[Open-Meteo](https://open-meteo.com), which is free and requires no
registration.

---

## Contents

- [What it installs](#what-it-installs)
- [Installation](#installation)
- [Configuration](#configuration)
- [Retracting the awning automatically](#retracting-the-awning-automatically)
- [Things to know before trusting it](#things-to-know-before-trusting-it)
- [License](#license)

---

## What it installs

| Entity | Type | What it shows |
|---|---|---|
| **Wind speed** | `sensor` | average wind speed at 10 m, in km/h |
| **Wind gusts** | `sensor` | current maximum gust, in km/h |
| **Awning wind alert** | `binary_sensor` (`safety`) | `on` when it's time to retract the awning |

The alert sensor carries everything needed for a sensible notification as
attributes: `wind_speed_kmh`, `wind_gusts_kmh`, `threshold_kmh`,
`last_update`, and the hysteresis counters.

### The alert doesn't flicker

The problem with any threshold on wind speed is that the wind crosses it
constantly: one gust above the limit turns the alert on, the next one below
turns it off, and the awning starts going up and down by itself. Here the
alert only turns on after **N consecutive readings** above the threshold, and
only turns off after **N consecutive readings** below it (two and two, by
default). These are the `cycles_above_to_trigger` and `cycles_below_to_clear`
parameters.

---

## Installation

### From the Home Assistant Marketplace (recommended)

1. Open **Settings → Marketplace**.
2. Select **Add from link** in the upper-right corner.
3. Paste `https://github.com/iAlias/GuardiaVentoTende` and select **Add** (type **Integration**, if asked).
4. Open **Guardia Vento Tende**, select **Install** and restart if asked.
5. **Settings → Devices & services → Add integration → Guardia Vento Tende**

On Home Assistant 2026.10 or older, use HACS instead: **Custom repositories**, category **Integration**.

### Manual

Copy the `custom_components/guardia_vento_tende` folder into your
`config/custom_components/`, restart, and add the integration from the UI.

---

## Configuration

Everything is done through the UI, both on first setup and afterwards
(**Configure** on the integration's card).

| Option | Default | What it does |
|---|---|---|
| `threshold_kmh` | `35` | The wind threshold above which the alert triggers |
| `scan_interval` | `300` | How often to check the wind, in seconds |
| `use_home_coordinates` | on | Use the home location configured in Home Assistant |
| `latitude` / `longitude` | — | Manual coordinates, if you don't want your home's |
| `cycles_above_to_trigger` | `2` | Consecutive readings above the threshold before raising the alert |
| `cycles_below_to_clear` | `2` | Consecutive readings below the threshold before clearing it |

**What threshold should I use?** Awning manufacturers usually rate a wind
resistance class between 20 and 40 km/h, depending on the awning's wind
class: look it up (it's often in the manual or on the arm's label) and stay a
few km/h below it. If you can't find it, 35 km/h is a reasonably cautious
default; go down to 25 km/h if the awning is large or exposed.

### Service

`guardia_vento_tende.aggiorna_dati` forces an immediate reading, without
waiting for the next scheduled poll.

---

## Retracting the awning automatically

The repository ships a ready-made **blueprint** that notifies you and closes
the awning when the alert fires.

1. Copy `blueprints/automation/guardia_vento_tende/guardia_vento.yaml` into
   `config/blueprints/automation/`, or import it from the UI
2. **Settings → Automations → Create automation → From blueprint → Guardia Vento**
3. Pick the alert sensor, the awning `cover` entity to retract, and the notification text

If you'd rather write it by hand:

```yaml
automation:
  - alias: "Retract the awning on wind"
    trigger:
      - platform: state
        entity_id: binary_sensor.allerta_vento_tende
        to: "on"
    action:
      - service: cover.close_cover
        target:
          entity_id: cover.tenda_terrazzo
      - service: notify.mobile_app_telefono
        data:
          title: "Wind alert"
          message: >-
            Wind at {{ state_attr('binary_sensor.allerta_vento_tende', 'wind_speed_kmh') }} km/h
            (gusts {{ state_attr('binary_sensor.allerta_vento_tende', 'wind_gusts_kmh') }}).
            Awning retracted.
```

---

## Things to know before trusting it

- **This is not an anemometer.** The data is a forecast modeled for your
  area, not a measurement on your own terrace: it can be significantly wrong
  in mountainous terrain, between buildings, or near the sea. If the awning
  is large or expensive, a wired wind sensor remains the real protection;
  this integration is the second layer — the one that costs nothing.
- **The alert watches average wind, not gusts.** The gust value is still
  available as an attribute, so if you want to be more cautious you can
  write an automation that also triggers on `wind_gusts_kmh`.
- **It needs network access.** If Home Assistant can't reach the internet,
  the value stays at the last reading — keep that in mind if you build
  automations that open the awning, not just ones that close it.

---

## License

[MIT](LICENSE). Weather data from [Open-Meteo](https://open-meteo.com), licensed under CC BY 4.0.
