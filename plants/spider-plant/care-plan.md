# Care Guide: Spider Plant (*Chlorophytum comosum*)

Everything needed to keep this plant healthy, in one place. Spider plants are one of the most
forgiving, low-maintenance houseplants -- unlike the pitcher plant, there's very little to get
wrong here. Received 2026-12-07 as a small pup/offshoot, variegated, planted in a **self-watering
pot** (built-in water reservoir, visible fill window at the base).

The thresholds here are the same ones the Home Assistant automations in
[`home-assistant/`](home-assistant/) watch.

**Contents:** [At a glance](#at-a-glance) · [Light](#light) · [Water](#water) ·
[Self-watering pot note](#self-watering-pot-note) · [Soil & feeding](#soil--feeding) ·
[Pests & problems](#pests--problems) · [Open questions](#open-questions) ·
[Home Assistant](#home-assistant-automations)

## At a glance

| | |
|---|---|
| Light | Medium to bright **indirect** light. Tolerates low light (gets leggy/floppy over time) but avoid harsh direct sun, which can scorch the variegated leaves. |
| Water | Moderate -- water when the top inch of soil is dry. Fairly drought-tolerant; overwatering (root rot) is more of a risk than underwatering. |
| Water quality | Sensitive to **fluoride and chlorine** in tap water -- the #1 cause of brown leaf tips on this species. Use filtered, distilled, or rain water if tips start browning, or let tap water sit out 24h uncovered first. |
| Soil | Any standard well-draining potting mix |
| Feed | Light feeding during growing season is fine (unlike the pitcher plant) -- not required for a plant this easygoing |
| Self-watering pot | Already in one -- changes the normal watering rhythm, see [below](#self-watering-pot-note) |
| Pet safety | Non-toxic to cats and dogs |
| Biggest risks | Overwatering/soggy soil from the reservoir, fluoride/chlorine buildup causing brown tips, harsh direct sun |

## Light

Medium to bright indirect light is ideal. It tolerates lower light levels without dying, but growth
gets leggy and sparse over time in a dim spot. Keep it out of harsh direct sun (an unshaded south/
west window in summer) -- the variegated stripe on the leaves can scorch/bleach in strong direct
light.

## Water

Water when the top inch (~2.5cm) of soil has dried out -- don't keep it constantly wet. This plant
is fairly drought-tolerant (it stores some water in its tuberous roots), so missing a watering is
far less risky than consistently overwatering, which leads to root rot. Reduce watering frequency
in winter.

**Water quality matters more than usual for this species.** Spider plants are notably sensitive to
fluoride and chlorine, which cause the classic reddish-brown leaf-tip browning as those compounds
build up in the soil over time. If brown tips appear, switch to filtered, distilled, or rainwater,
or let tap water sit out uncovered for 24 hours first to let chlorine dissipate (this doesn't remove
fluoride, which is the more common culprit for this plant).

## Self-watering pot note

This plant is already potted in a **self-watering container** with a bottom reservoir, which changes
its normal watering rhythm compared to a regular pot:

- Soil moisture will likely read **higher and more stable** day-to-day than a typical "water when
  the top inch is dry" cycle would suggest, since the wicking action keeps the root zone moister
  continuously.
- **Don't assume the standard dry-soil alert threshold applies as-is** -- a self-watering pot's
  normal/healthy moisture baseline is higher than a hand-watered pot's, so the Mi Flora's dry-alert
  level should be calibrated against this specific pot's actual readings (see
  [Calibrate Mi Flora thresholds](#home-assistant-automations)), not assumed from generic spider
  plant advice.
- The bigger risk in a self-watering pot is the reservoir being kept topped up when the plant
  doesn't need it, leading to chronically soggy soil and root rot -- let the reservoir run dry
  between refills rather than topping it off on a fixed schedule.

## Soil & feeding

Any standard well-draining potting mix works. Unlike the carnivorous pitcher plant, light feeding
with a balanced houseplant fertilizer during the growing season (spring/summer) is fine and not
harmful -- but this plant does perfectly well with little to no feeding, so it's a low priority.

## Pests & problems

| Symptom | Likely cause | What to do |
|---|---|---|
| Reddish-brown leaf tips | Fluoride/chlorine buildup from tap water (most common cause) | Switch to filtered/distilled/rain water; trim brown tips for appearance only |
| Grayish-brown leaf tips | Boron buildup (less common) | Same water-quality fix as above |
| Leggy, sparse growth | Not enough light | Move to a brighter spot with indirect light |
| Pale, scorched, or bleached variegation | Too much direct sun | Move out of direct light |
| Mushy/black roots or base, yellowing leaves | Overwatering / soggy soil (watch for this in the self-watering pot especially) | Let it dry out more between waterings; check the reservoir isn't being kept constantly full |
| Sticky residue, webbing, small insects | Aphids or spider mites (ironic given the name, but it happens) | Rinse leaves, use insecticidal soap if it persists |

## Open questions

- **Reservoir-adjusted moisture threshold unconfirmed.** The self-watering pot likely needs a higher
  "dry" alert level than a typical spider plant in a regular pot -- needs 1-2 weeks of real readings
  to calibrate properly (see [Calibrate Mi Flora thresholds](#home-assistant-automations)).

## Home Assistant automations

The package in [`home-assistant/spider_plant_care.yaml`](home-assistant/spider_plant_care.yaml)
sends these notifications once a notify target is set (see that file's `SETTING` comment -- Zander's
phone notify action hasn't been provided yet, same gap as the pitcher plant).

| Automation | When |
|---|---|
| Soil too dry | Moisture below the calibrated dry level -- deliberately uncalibrated for now given the self-watering pot (see [above](#self-watering-pot-note)) |
| **Watering trend (persistent)** | Dry on 3+ consecutive daily checks in a row -- checks the reservoir itself, not just the soil |
| Leaf-tip risk (water quality) | Placeholder note only -- the Mi Flora doesn't measure fluoride/chlorine directly; this is a care-plan reminder, not an automation |
| Low light today | Fewer than the target hours of adequate light today |
| **Light trend (persistent)** | Light fell short of target on 3+ consecutive daily checks in a row |
| Sensor health | Battery low or no reading for 6 h |

This is the lowest-maintenance of the three plants in this repo -- the HA package exists mainly for
sensor-health monitoring and a dry-soil backstop, not because this plant needs close watching.

Sources used for care facts: [Epic Gardening — brown tips](https://www.epicgardening.com/?p=22708),
[HGTV — spider plant indoor care](https://hgtv.com/outdoors/flowers-and-plants/houseplants/2019/spider-plant-indoor-care),
[Clemson HGIC — spider plant factsheet](https://hgic.clemson.edu/factsheet/spider-plant/).
