# Spec: install the bonsai care package on the house Home Assistant (Beelink)

Hand-off spec for whoever (person or Claude session) installs this package on the house
Home Assistant. Read [`README.md`](README.md) in this folder first: it has the full
rollout plan and the calibration steps.

## Context

- The tree is a Fukien tea bonsai, kept indoors for winter. The care reasoning and thresholds are in
  [`../care-plan.md`](../care-plan.md).
- The package is [`bonsai_care.yaml`](bonsai_care.yaml). Its permanent home is the **house Home
  Assistant config repo**, next to the rest of that setup. This repo (`neckermann/bonsai-care`) stays
  the source of the care plan.
- A **Xiaomi Mi Flora** (HHCCJCY01) plant sensor has been ordered. It reports through the house's
  **ESPHome Bluetooth proxy** (shared with another project; must be in active mode, see below).
- The package works **before** the sensor arrives: its sensor-based alerts stay silent until the Mi
  Flora's readings exist.

## Phase 1: install now

1. Copy `home-assistant/bonsai_care.yaml` into the house HA config repo as
   **`packages/bonsai_care.yaml`**. Add a comment at the top linking back to
   `neckermann/bonsai-care` as the source.
2. Make sure `configuration.yaml` loads packages:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   If packages are already loaded some other way, follow that convention instead.
3. Set the two values marked `SETTING` in the file:
   - **Weather entity:** replace every `weather.forecast_home` (4 places) with the Beelink's actual
     weather entity. It needs to support `weather.get_forecasts`, with daily forecasts required and
     hourly preferred.
   - **Notify action** in `script.bonsai_notify`: replace `notify.notify` with the owner's phone,
     e.g. `notify.mobile_app_<phone>`.
4. **Check for clashes** with existing config: no other `bonsai_*` entities or automations, and no
   existing top-level `sensor:`, `template:` or `input_number:` conflicts. Inside a package, those
   keys merge with the main config.
5. Run **Developer tools → YAML → Check configuration**, then restart. Fix any errors without changing
   the thresholds or alert logic. If something has to change, note what and why.
6. Verify:
   - [ ] `sensor.bonsai_low_next_24h`, `sensor.bonsai_high_next_24h`,
         `sensor.bonsai_lowest_low_next_5_days` and `sensor.bonsai_max_wind_next_24h` show numbers
         within 30 minutes
   - [ ] Running `script.bonsai_notify` (title "Test", message "Bonsai test") reaches the phone
   - [ ] 13 automations named `Bonsai: …` are loaded with no errors
   - [ ] `input_boolean.bonsai_outdoors` is **off**
7. Commit to the house repo.

## Phase 2: Bluetooth proxy

The proxy is being built for another project and shared with the bonsai sensor. It needs:

```yaml
esp32:
  framework:
    type: esp-idf          # recommended for Bluetooth proxies

esp32_ble_tracker:
  scan_parameters:
    active: true

bluetooth_proxy:
  active: true             # required: the battery reading needs a connection
```

- Chip: an original ESP32, ESP32-C3 or ESP32-S3 (*not* the S2, which has no Bluetooth).
  Keep at least 2 connection slots (default 3).
- Do **not** add ESPHome's `xiaomi_hhccjcy01` sensor platform. Home Assistant's Xiaomi BLE
  integration decodes the sensor, and doing both duplicates the readings.
- Within ~5–10 m of the tree (indoors, on a table near the front door).
- [ ] The proxy appears in the **Bluetooth** integration as an **active** scanner.

## Phase 3: when the Mi Flora arrives (needs a person to place the sensor)

1. Place it in a back corner of the pot, angled, with the light sensor clear of the canopy. Add it
   through the **Xiaomi BLE** integration; its MAC address usually starts with `C4:7C:8D`. If it isn't
   found within ~30 min, check the proxy logs for that MAC. Some newer units need a one-time setup
   in the Flower Care app before they broadcast.
2. **Rename its entity IDs** exactly as follows, so the package needs no edits:

   | Reading | Entity ID |
   |---|---|
   | Moisture | `sensor.bonsai_moisture` |
   | Illuminance | `sensor.bonsai_illuminance` |
   | Temperature | `sensor.bonsai_soil_temperature` |
   | Conductivity | `sensor.bonsai_conductivity` |
   | Battery | `sensor.bonsai_sensor_battery` |

3. Check that `binary_sensor.bonsai_bright_light`, `sensor.bonsai_bright_light_hours_today` and
   `binary_sensor.bonsai_too_cold` now have values, and that the 08:30 daily message includes
   moisture.
4. **Calibration** takes 1–2 weeks and needs a person to judge the soil, so follow the "Calibration"
   section of [`README.md`](README.md). Then write the final values into the `initial:` lines of the
   `input_number` helpers in `packages/bonsai_care.yaml`. **They reset to those `initial:` values on
   every restart**, so the YAML is the only lasting place for them. Commit.

## Report back (record in this repo)

Record these in [`README.md`](README.md) (Status table) and [`../care-log.md`](../care-log.md):

- The house HA config repo name, and the path the package went to
- The weather entity and notify action used
- The results of the Phase 1 checks, and any changes made to the package (with the reason)
- After Phase 3: the Mi Flora's MAC address, confirmation of the five renamed entities, and the
  calibrated dry level, soggy level, bright-light level and hours
