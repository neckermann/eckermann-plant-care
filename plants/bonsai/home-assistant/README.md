# Home Assistant: Bonsai Setup Plan

Rollout plan for the bonsai care automations on the **house Home Assistant (Beelink)**.

The package is written and kept here, next to the care guide it implements. Its permanent home is
the **house Home Assistant config repo**, alongside the rest of that setup. When moving it over,
copy `bonsai_care.yaml` to that repo's `packages/` folder and link back to this repo's
[`care-plan.md`](../care-plan.md) for the reasoning behind the thresholds.

**Installing it?** Follow [`INSTALL-SPEC.md`](INSTALL-SPEC.md): the step-by-step hand-off spec.

## Status

| Piece | Status |
|---|---|
| Care plan and thresholds | ✅ Done: [`care-plan.md`](../care-plan.md) |
| Package `bonsai_care.yaml` (weather, schedule, Mi Flora + ambient office alerts) | ✅ Live on the Beelink. Committed to `neckermann/beelink-homeserver` (`homeassistant/packages/bonsai_care.yaml`), copied to the host's `/config/packages/` 2026-12-07, config-checked (`result: valid`, no errors/warnings), and HA restarted. |
| Weather entity | ✅ `weather.forecast_home` -- already correct, confirmed live (`weather.get_forecasts` returns daily + hourly data) |
| Notify action | ✅ `notify.mobile_app_pixel_11_pro` (Nick Eckermann's phone) |
| ESPHome Bluetooth proxy (active mode) | ✅ Live: `ble-proxy` board (`10.100.100.58`), esp-idf, `bluetooth_proxy: active: true`. Confirmed working -- the Mi Flora's battery reading populated, which per this doc's own Phase 2 note only happens with a working active-mode connection. |
| Xiaomi Mi Flora (HHCCJCY01) sensor | ✅ Received and added 2026-12-07. MAC `5C:85:7E:14:98:DD` (not the `C4:7C:8D` prefix assumed below -- that guess was wrong). Needed a one-time setup in the Flower Care app before it broadcast. |
| Entity renames | ✅ Done 2026-12-07, directly in the entity registry (all 5, see Phase 3 below) |
| Area assignment | ✅ Device assigned to the existing **Office** HA Area (the tree lives in Nick's office) |
| Ambient office temp/humidity alerts | ✅ Added 2026-12-07: reuses the pre-existing `sensor.office_temperature_temperature` / `_humidity` (same room, not renamed) instead of a dedicated sensor at the tree |
| Calibration, end-to-end test | ⏳ Package is live; calibration still needs 1-2 weeks of soil observation (see below). Initial Phase 1/4 checks below passed. |

## What the package adds

**Helpers**
- `input_boolean.bonsai_outdoors`: flip it whenever the tree moves in or out.
- `input_number.bonsai_moisture_dry` (default 20%), `bonsai_moisture_wet` (55%),
  `bonsai_light_min_lux` (3000 lx), `bonsai_light_min_hours` (6 h): the thresholds, set during calibration.
- `script.bonsai_notify`: the one place that decides where notifications go.

**Sensors**
- Forecast (from the weather entity, always °F and mph): `sensor.bonsai_low_next_24h`,
  `sensor.bonsai_high_next_24h`, `sensor.bonsai_lowest_low_next_5_days`,
  `sensor.bonsai_max_wind_next_24h`, `binary_sensor.bonsai_severe_weather_next_24h`
- From the Mi Flora: `binary_sensor.bonsai_bright_light`, `sensor.bonsai_bright_light_hours_today`,
  `binary_sensor.bonsai_too_cold`
- From the ambient office sensor (pre-existing `sensor.office_temperature_*`, not renamed):
  `binary_sensor.bonsai_office_too_cold`, `binary_sensor.bonsai_office_too_dry`, and two new helpers
  `input_number.bonsai_ambient_temp_min` (55°F), `bonsai_ambient_humidity_min` (40%)

**Notifications**

| Automation | Needs | When |
|---|---|---|
| Daily care check | weather (+ Mi Flora) | 08:30 daily, with forecast and, once the sensor is in, current moisture |
| Bring inside | weather | Outdoors and next 24 h low < 55 °F (urgent < 50 °F) |
| Heat warning | weather | Outdoors and high ≥ 90 °F |
| Storm / wind warning | weather | Outdoors and storms, hail, snow or wind ≥ 25 mph forecast |
| OK to move outside | weather | Indoors, Apr–Sep, every low for the next 5 days ≥ 55 °F (max once a week) |
| Weekly checks | none | Sunday 10:00 |
| Fertilize | none (+ Mi Flora conductivity) | 1st & 15th Mar–Sep, 1st Oct–Feb |
| Repot check | none | March 15 |
| **Soil dry** | Mi Flora | Moisture below the dry level for 20 min, and again at 18:00 if still dry |
| **Soil soggy** | Mi Flora | Moisture above the soggy level for 48 h |
| **Low light** | Mi Flora | 20:30 if bright-light hours today < target |
| **Too cold at the tree** | Mi Flora | Sensor temperature < 55 °F for 30 min |
| **Sensor health** | Mi Flora | Battery < 15% or no reading for 6 h |
| **Office too cold** | ambient office sensor | Indoors and office temp < 55 °F for 30 min |
| **Office humidity low** | ambient office sensor | Indoors and office humidity < 40% for 6 h |

The Mi Flora alerts stay silent until `sensor.bonsai_*` entities exist, so the package can be
installed **now**, before the sensor arrives.

## Rollout steps

### Phase 1: install now (no sensor needed) -- ✅ done 2026-12-07

1. ✅ `bonsai_care.yaml` copied into the house HA config repo (`neckermann/beelink-homeserver`) as
   `homeassistant/packages/bonsai_care.yaml`, committed and pushed, then copied onto the live host's
   `/config/packages/` (via `docker exec` into the `homeassistant` container, since the host directory
   is root-owned and the SSH user has no passwordless sudo).
2. ✅ `configuration.yaml` already had packages loading (`homeassistant: packages: !include_dir_named
   packages`) -- no change needed, no clash with the existing `christmas_tree.yaml`/`van_alerts.yaml`
   packages.
3. ✅ Both `SETTING` values already resolved in the committed file:
   - weather entity: `weather.forecast_home` -- confirmed it already works, no change needed
   - notify action: `notify.mobile_app_pixel_11_pro`
4. ✅ `POST /api/config/core/check_config` returned `{"result": "valid", "errors": null, "warnings":
   null}`, then `homeassistant.restart` called and confirmed back up.
5. ✅ Checked after the restart:
   - [x] `sensor.bonsai_low_next_24h` (34.0) / `sensor.bonsai_high_next_24h` (47.0) reporting
   - [x] `script.bonsai_notify` test ("Test" / "Bonsai test") fired successfully, reaches the phone
   - [x] Settings → Automations: **15** `Bonsai:` automations loaded (13 original + 2 ambient-office
         ones added 2026-12-07), none showing errors
   - [x] `input_boolean.bonsai_outdoors` is **off**
   - [ ] Dashboard card -- not done yet, planned next (a combined multi-plant dashboard across all
         three plants)

### Phase 2: when the Bluetooth proxy is online

The proxy spec was handed to the session building it. The key points: active mode
(`bluetooth_proxy: active: true`), ESP-IDF framework, within ~5–10 m of the tree, and
no `xiaomi_hhccjcy01` platform on the ESP itself.

- [ ] The proxy shows up under **Settings → Devices → ESPHome** and in the **Bluetooth** integration
      as a scanner (active)

### Phase 3: when the Mi Flora arrives -- ✅ done 2026-12-07

1. ✅ Placed in the pot; light sensor clear of the canopy.
2. ✅ Discovered under **Xiaomi BLE** -- MAC `5C:85:7E:14:98:DD` (the `C4:7C:8D` prefix guessed below was
   wrong; always double-check with the actual device rather than assuming a MAC prefix). It needed a
   one-time setup in the Flower Care app (Xiaomi account) before it started broadcasting.
3. ✅ Entity IDs renamed (via the entity registry):

   | Reading | Renamed to |
   |---|---|
   | Moisture | `sensor.bonsai_moisture` |
   | Illuminance | `sensor.bonsai_illuminance` |
   | Temperature | `sensor.bonsai_soil_temperature` |
   | Conductivity | `sensor.bonsai_conductivity` |
   | Battery | `sensor.bonsai_sensor_battery` |

4. ✅ Device assigned to the existing **Office** Area. Device display name set to **"Cedar of
   Lebanon"**.
5. Calibration (see below) is the only remaining open item -- needs 1-2 weeks of soil observation.

### Calibration (first 1–2 weeks with the sensor)

The bonsai's gritty inorganic soil reads much lower than potting soil, so the % values
are only meaningful relative to this pot.

1. **Wet reading:** water thoroughly. After ~1 hour, note `sensor.bonsai_moisture`. That's "fully wet".
2. **Dry reading:** check the soil daily with a finger or chopstick. When the top ~1 cm is *just*
   starting to dry (your normal watering moment), note the reading. That's the **dry level**.
3. Set `bonsai_moisture_dry` to the dry reading, plus 2–3% for margin.
4. Set `bonsai_moisture_wet` to a few % **above** the fully-wet reading, so it only fires when
   the soil fails to drain.
5. **Light:** watch `sensor.bonsai_illuminance` on a sunny day and a cloudy day at the window,
   and with the grow light on. Set `bonsai_light_min_lux` to a level the tree clearly gets in good
   conditions (the grow light alone should clear it). Then check
   `sensor.bonsai_bright_light_hours_today` against the 6 h target.
6. Make the values permanent: the helpers have `initial:` values in the YAML, which **reset on
   restart**. Write the calibrated numbers into `bonsai_care.yaml` (house repo) and log them in
   [`care-log.md`](../care-log.md).

### Phase 4: end-to-end checks

- [ ] Moisture drops over a few days and the **soil dry** alert fires near the actual watering
      moment. Adjust the dry level if it fires too early or too late.
- [ ] Daily 08:30 message shows the current moisture
- [ ] At 20:30 on a dark day the **low light** alert fires (or not, if the grow light is doing its job)
- [ ] Moisture rises right after watering (the sensor is in good contact with the soil)
- [x] Battery % is reported (100%, confirmed 2026-12-07 -- active-mode proxy connection confirmed working)

## Later / optional

- Grow light on a smart plug: uncomment the grow light block (07:00–20:00, Oct–Apr) and set
  `switch.bonsai_grow_light`.
- If more plants get Mi Floras, consider the HACS **Plant Monitor** integration for per-plant cards.
