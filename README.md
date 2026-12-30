# Catit PIXI Smart Fountain - ESPHome Local Integration

Replace the Tuya cloud firmware on the **Catit PIXI Smart Fountain (Model #43751)** with [ESPHome](https://esphome.io/) for fully local control in Home Assistant, with modular onboard automations you can enable or disable à la carte.

> [!IMPORTANT]
> The fountain uses a Tuya CBU module (Beken BK7231N). Flash it with [LibreTiny](https://docs.libretiny.eu/) tools (`ltchiptool`), not standard ESP8266/ESP32 flashers, and power the board from its native power supply rather than the 3.3V pin of your USB-to-TTL adapter.

---

## Architecture & Modular Packages

Hardware definitions and onboard automation rules are separated into composable [ESPHome packages](https://esphome.io/components/packages/). You include the core packages and pick only the onboard features you want — delegating the rest to Home Assistant if you prefer.

```text
packages/
├── core/
│   ├── hardware.yaml          # Required: BK72xx CBU board, GPIOs (P7/P8/P9/P15/P17), SNTP
│   └── base.yaml              # Recommended: Wi-Fi + fallback AP, encrypted API (reboot_timeout: 0s), OTA
└── features/                  # Optional onboard automations (pick any combination)
    ├── pump_modes.yaml        # Off / Continuous / Intermittent cycle + remaining-time sensor
    ├── uv_cycle.yaml          # Auto 1h ON / 7h OFF + Manual 1h safety cutoff + remaining-time sensor
    ├── filter_tracker.yaml    # 30-day SNTP midnight counter + BK72xx OTA sanity check + short-press reset
    ├── dry_run_safety.yaml    # Autonomous UV-C shutoff on low water (keeps P9 powered for P15 feedback)
    ├── button_reboot.yaml     # Hardware reboot on 5s long press of the rear button
    └── status_led.yaml        # Turns on the internal status LED when water level is low
```

### Quick Start (Remote GitHub Packages)

Drop this configuration into your ESPHome dashboard without cloning the repository (see [examples/remote_github_packages.yaml](examples/remote_github_packages.yaml)). Comment out any feature file you want to handle in Home Assistant instead.

```yaml
substitutions:
  device_name: fontaine-chat
  friendly_name: "Fontaine Chat"
  timezone: "Europe/Paris"
  filter_days: "30"

esphome:
  name: ${device_name}
  friendly_name: ${friendly_name}

packages:
  catit_pixi:
    url: https://github.com/CaporalDead/esphome-catit-pixi-smart-fountain
    ref: main # Pin a release tag (e.g. v2.0.0) in production
    refresh: 1d
    files:
      - packages/core/hardware.yaml
      - packages/core/base.yaml
      - packages/features/pump_modes.yaml
      - packages/features/uv_cycle.yaml
      - packages/features/filter_tracker.yaml
      - packages/features/dry_run_safety.yaml
      - packages/features/button_reboot.yaml
      - packages/features/status_led.yaml
```

### Local Usage & Examples

1. Copy [secrets.yaml.example](secrets.yaml.example) to `secrets.yaml` (ignored by git) and fill in your Wi-Fi credentials, fallback AP password, OTA password, and a 32-byte base64 API encryption key (`openssl rand -base64 32`).
2. Use [catit_pixi_water_fountain.yaml](catit_pixi_water_fountain.yaml) for the full autonomous setup, or [examples/minimal_ha_controlled.yaml](examples/minimal_ha_controlled.yaml) if you only want hardware entities plus onboard dry-run safety.

### Available Substitutions

| Substitution | Default | Package | Description |
| --- | --- | --- | --- |
| `device_name` | `fontaine-chat` | `base.yaml` | ESPHome node name and fallback AP prefix |
| `timezone` | `Europe/Paris` | `hardware.yaml` | IANA timezone for SNTP midnight filter decrement |
| `filter_days` | `30` | `filter_tracker.yaml` | Filter lifespan in days |
| `pump_on_time` / `pump_on_seconds` | `5min` / `300` | `pump_modes.yaml` | Intermittent pump active duration |
| `pump_off_time` / `pump_off_seconds` | `15min` / `900` | `pump_modes.yaml` | Intermittent pump rest duration |
| `uv_on_time` / `uv_on_seconds` | `1h` / `3600` | `uv_cycle.yaml` | UV-C active duration (auto & manual safety limit) |
| `uv_off_time` / `uv_off_seconds` | `7h` / `25200` | `uv_cycle.yaml` | UV-C rest duration in automatic mode |

---

## Flashing & UART Connections

Recommended tools and documentation:
- [LibreTiny Flashing Guide](https://docs.libretiny.eu/docs/flashing/tools/)
- [ltchiptool](https://github.com/libretiny-eu/ltchiptool)
- [ESPHome BK72xx Component](https://esphome.io/components/bk72xx.html)

**Wiring rules:**
- Do not power the module from the 3.3V pin of your UART adapter. Use the fountain's native power supply and share a common `GND`.
- Do not use the left-side test pads; they are unreliable for flashing.
- Use the through-holes on the right side of the CBU module (temporarily soldering Dupont header pins is strongly recommended).

**Flashing sequence:**
1. Connect `RX1` → `TX`, `TX1` → `RX`, and `GND` → `GND` between the CBU module and your USB-to-TTL adapter. Leave `3.3V` disconnected.
2. Plug in the fountain's native power supply.
3. Start flashing in `ltchiptool`.
4. Momentarily short `CEN` (Chip Enable) to `GND` to reboot into Download Mode.

---

## Hardware Reverse-Engineering & Pinout

![Annotated Board](board.jpg)

![Wiring](wires.png)

| Component | Pin (GPIO) | Type | Description |
| --- | --- | --- | --- |
| Water Pump | `P9` | `switch` | Controls the 5V water pump power |
| UV-C Sterilizer | `P17` | `switch` | Controls the UV-C clarifier lamp (`ALWAYS_OFF` on boot) |
| Water Level Sensor | `P15` | `binary_sensor` | Pump internal feedback line (`INPUT_PULLUP`, inverted, `3s` debounce) |
| Physical Button | `P8` | `binary_sensor` | Rear button (`9a`): short press resets filter, 5s press reboots |
| Status LED | `P7` | `switch` | Internal indicator LED (active low / inverted) |

```mermaid
graph TD
    subgraph "Catit PIXI Hardware"
        P8["Physical Button (P8)"] --> ESP["Tuya CBU / BK7231N"]
        P15["Water Level Sensor (P15)"] --> ESP
        ESP --> Pump["Water Pump (P9)"]
        ESP --> UV["UV-C Lamp (P17)"]
        ESP --> LED["Status LED (P7)"]
    end

    subgraph "Home Assistant (Local Native API)"
        ESP <-->|Encrypted Native API| HA["Home Assistant"]
    end
```

---

## Exposed Entities

| Entity | Type | Package | Description |
| --- | --- | --- | --- |
| Pompe Fontaine | `switch` | `hardware.yaml` | Direct control of the water pump |
| Interrupteur Lampe UV | `switch` | `hardware.yaml` | Direct control of the UV-C lamp |
| LED Statut | `switch` | `hardware.yaml` | Internal status LED |
| Capteur Niveau d'Eau | `binary_sensor` | `hardware.yaml` | Low-water problem alert (`3s` debounce) |
| Bouton Physique | `binary_sensor` | `hardware.yaml` | Rear physical button state |
| Statut Connexion Fontaine | `binary_sensor` | `hardware.yaml` | Online connectivity status |
| Redémarrer la fontaine | `button` | `hardware.yaml` | Software reboot trigger |
| Mode de la Pompe | `select` | `pump_modes.yaml` | `Arrêt`, `Continu`, or `Intermittent` (persisted) |
| Temps restant Pompe | `sensor` | `pump_modes.yaml` | Live countdown (s) for the intermittent cycle |
| Mode Lampe UV | `select` | `uv_cycle.yaml` | `Automatique` or `Manuel` (persisted) |
| Temps restant UV | `sensor` | `uv_cycle.yaml` | Live countdown (s) for the UV cycle |
| Jours avant changement de filtre | `number` | `filter_tracker.yaml` | Decrements daily at midnight via SNTP (persisted) |
| Réinitialiser le filtre | `button` | `filter_tracker.yaml` | Resets the filter counter to `filter_days` |

---

<details>
<summary><strong>Troubleshooting</strong></summary>

- **Filter counter shows an aberrant value after an OTA update:** On BK72xx (LibreTiny), flash preference layouts can shift across firmware updates. `filter_tracker.yaml` validates the restored value on boot (`priority: -100`), resets any `NaN` or out-of-range value back to `filter_days`, and forces a flash sync via `global_preferences->sync()`.
- **Fountain reboots when Home Assistant is offline:** `base.yaml` sets `api: reboot_timeout: 0s` so the fountain keeps running autonomously even if Home Assistant or your router is down.
- **False low-water alerts when the pump starts:** `capteur_eau` includes a `delayed_on: 3s` filter in `hardware.yaml`. Increase it if your unit still triggers briefly on startup.

</details>

---

## Contributing

Issues and pull requests are welcome. Every pull request is automatically validated against `esphome config` across the full configuration, the minimal configuration, and each feature package individually.
