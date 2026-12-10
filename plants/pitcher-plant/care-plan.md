# Care Guide: Pitcher Plant (*Sarracenia* hybrid/cultivar)

Everything needed to keep this plant healthy, in one place. This is a North American pitcher plant,
genus *Sarracenia* -- a **carnivorous bog plant**: the care rules are inverted from a normal
houseplant on several key points (see [At a glance](#at-a-glance)). Received 2026-12-07; exact
cultivar unconfirmed from a photo alone (squat, heavily mottled pitchers with wide hoods -- likely a
hybrid, not a pure species).

The thresholds here are the same ones the Home Assistant automations in
[`home-assistant/`](home-assistant/) watch.

**Contents:** [At a glance](#at-a-glance) · [Light](#light) · [Water](#water--water-quality) ·
[Soil & feeding](#soil--feeding) · [Dormancy](#dormancy) · [Pests & problems](#pests--problems) ·
[Open questions](#open-questions) · [Home Assistant](#home-assistant-automations)

## At a glance

| | |
|---|---|
| Light | As much direct/bright light as possible: 12-14 hrs/day, sunniest window or a grow light 6-12" away |
| Water | **Never let it dry out.** Keep soil constantly wet/boggy via a tray with 1-2" standing water (growing season). Soggy is normal here, not a problem, unlike most houseplants. |
| Water quality | **Distilled, rain, or RO water only.** Tap and softened water's minerals/salts build up in the soil over years and kill it. |
| Soil | Carnivorous-plant mix (peat + perlite/sand), never potting soil |
| Feed | **Never fertilize.** It eats insects. Traditional fertilizer can kill it. |
| Conductivity | Low is normal/good here -- **rising** conductivity is the warning sign (mineral buildup from water quality), the opposite of the bonsai's "low = hungry" reading |
| Dormancy | Most *Sarracenia* need ~3-5 months winter dormancy (cooler, less light). Whether this one will go through a dormancy cycle or stay indoors year-round is an **open question** -- see [Open questions](#open-questions) |
| Biggest risks | Drying out, mineral buildup from the wrong water, low light, fertilizing it (don't) |

## Light

Pitcher plants are sun-hungry. Indoors they need either an all-day sun windowsill or a grow light
positioned 6-12" from the plant, on for 10-14 hours/day. Too little light shows up as pitchers that
stay small, thin, or green instead of developing their normal color and size.

## Water & water quality

- **Tray method:** stand the pot in a deep saucer or tray kept filled with 1-2" of water during the
  growing season. Top it up rather than letting it run dry.
- **Never let the soil dry out.** Unlike the bonsai, there's no "just starting to dry" moment to wait
  for -- consistently wet/boggy soil is correct, and dryness stresses the plant quickly.
- **Water quality is the single biggest long-term risk.** Use distilled water, collected rainwater, or
  RO (reverse osmosis) water only. Tap water (even "soft" tap water) carries dissolved minerals and
  salts that don't wash out of a tray-watered pot -- they accumulate in the soil over months and
  eventually kill the plant. This is why the Mi Flora's **conductivity** reading is watched here: a
  slow upward drift over weeks/months points at mineral buildup from water quality, not a feeding
  need (there is no feeding need -- see [Soil & feeding](#soil--feeding)).
- Avoid watering directly into the pitchers themselves.

## Soil & feeding

- **Soil:** a soil-free carnivorous-plant mix (e.g. sphagnum peat moss + perlite and/or sand).
  Ordinary potting soil holds too many nutrients/minerals and will harm the plant.
- **Never fertilize.** Sarracenia get nutrients from digesting insects in their pitchers, not from
  soil feeding. Traditional liquid/granular fertilizer -- even "half strength" the way the bonsai is
  fed -- can damage or kill it. If grown indoors with few insects available, it can simply go without
  rather than being fed.

## Dormancy

Most *Sarracenia* are not true year-round tropicals -- they typically need roughly 3-5 months of
winter dormancy as part of their natural cycle: cooler temperatures (roughly 40-50°F / 4-10°C),
reduced light/daylength, and reduced (but not stopped) watering, keeping the soil damp rather than
saturated during that period.

## Pests & problems

| Symptom | Likely cause | What to do |
|---|---|---|
| Pitchers staying small, thin, pale green | Not enough light | Brighter spot and/or grow light, 10-14 hrs/day |
| Soil dried out, pitchers collapsing/browning | Underwatering | Refill the tray immediately; don't let this recur |
| Slow decline over months despite correct watering | Mineral buildup from tap/softened water | Check conductivity trend; flush soil with distilled water, switch to distilled/rain/RO going forward |
| Mold or rot inside pitchers | Water sitting in a pitcher gone stagnant, or overly humid stagnant air | Trim the affected pitcher; improve airflow |
| Sticky residue, small insects on new growth | Aphids (less common than on typical houseplants, but possible) | Rinse off or use insecticidal soap -- avoid anything that could run into the tray water |

## Open questions

- **Dormancy plan unconfirmed.** Whether this plant will go through a true winter dormancy (cooler
  spot, less light, reduced watering) or be kept indoors year-round at steady conditions isn't
  established yet -- flag and decide this before the plant's first winter, since skipping dormancy
  indefinitely can weaken *Sarracenia* over time. Record the decision in `care-log.md` once made.
- **Exact cultivar unconfirmed** -- described here only as "Sarracenia hybrid/cultivar" from a photo.
  A more specific ID (if wanted) would help pin down variety-specific light/dormancy preferences.

## Home Assistant automations

The package in [`home-assistant/pitcher_plant_care.yaml`](home-assistant/pitcher_plant_care.yaml)
sends these notifications once a notify target is set (see that file's `SETTING` comment -- Zander's
phone notify action hasn't been provided yet).

| Automation | When |
|---|---|
| Soil too dry | Moisture below the calibrated dry level (set aggressively high vs. the bonsai -- this plant should almost never read "dry") |
| **Watering trend (persistent)** | Dry on 3+ consecutive daily checks in a row -- a stronger-worded alert for a pattern, not just one dry day |
| Conductivity rising | Conductivity above the calibrated mineral-buildup level (opposite logic from the bonsai's "under X means hungry") |
| Low light today | Fewer than the target hours of bright light today |
| **Light trend (persistent)** | Light fell short of target on 3+ consecutive daily checks in a row |
| Sensor health | Battery low or no reading for 6 h |

Unlike the bonsai package, there is **no "soil soggy" alert** -- constantly wet/boggy soil is correct
for this plant, not a problem.
