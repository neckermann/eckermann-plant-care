# Care Log

Newest entries at the top.

| Date | Action | Notes |
|---|---|---|
| 2026-12-13 | Progress photo, one week in the office | Full setup in place: LEPOWER swing-arm lamp, dark plastic humidity tray with black pebbles, turntable, Mi Flora in the back right of the pot. Room 69 °F / 43% RH. **New growth:** fresh light-green shoots at the branch tips all over the canopy, so it is settling in well under the lamp. Older leaves still carry the mineral residue. A few dried leaves still sit on the soil (see open issue). Photo: `photos/2026-12-13-progress.jpg` (location data removed; a handwritten note in the corner is blurred). |
| 2026-12-10 | Age estimate re-checked | Close-ups don't change it: still ~5–10 years, most likely 6–8. Correction to the 2026-12-06 note: the bark isn't smooth. It's rough and knobby, with a healed chop swelling and several generations of clipped, knuckled branches. That fits the upper half of the range, but trunk thickness is still the main evidence, and 2–2.5 cm was estimated from photos. A ruler measurement about 1 cm above the soil would tighten it. |
| 2026-12-10 | Styling close-ups | Close-ups with the foliage lifted. Trunk is knobby and scarred with a strong S-curve at the base: good old-tree character, it just needs revealing. Basal shoot confirmed; small sprouts on the lower trunk; one low branch hangs from the outside of the first bend; many knuckles have 3+ shoots. Mineral residue still on most leaves. `styling-plan.md` updated; photos `photos/2026-12-10-*`. |
| 2026-12-10 | Styling plan written | Goal: look like a tree, not a bush. Plan: bare the lower third of the trunk, pick 3–5 main branches and build foliage pads with gaps, clear apex. No cutting until it has acclimated; first sessions March and April–May 2027. Details: `styling-plan.md`, annotated target `photos/2026-12-10-styling-target-annotated.jpg`. |
| 2026-12-08 | Grow light placed | Zigbee outlet + desk lamp set up over the tree, on 07:00-21:00. Photo: `photos/2026-12-07-grow-light-placement.jpg`. |
| 2026-12-07 | Named "Cedar of Lebanon"; live on the Beelink | Care package deployed and verified working, including notifications. Only calibration remains open. |
| 2026-12-07 | Mi Flora live in HA | Sensor added and renamed, assigned to the Office. All 5 readings reporting. |
| 2026-12-07 | Ordered sensor | Ordered a Xiaomi Mi Flora (moisture, light, temperature, fertilizer). It will report to the house Home Assistant through the shared ESPHome Bluetooth proxy. Rollout plan: `home-assistant/README.md`. |
| 2026-12-06 | Leaf check | Wipe test: white blotches came off clean. It's mineral/spray residue, not powdery mildew. |
| 2026-12-06 | Purchased tree | Identified as Fukien tea (*Carmona retusa*). Healthy, dense foliage; white flower buds present. Noticed white blotchy spots on many leaves (probably hard-water / mineral residue, to be confirmed). Dead leaves and debris on soil surface. Photos in `photos/2026-12-06-*`. Let it acclimate: no pruning or repotting for now. |
| 2026-12-06 | Age estimate | Trunk is roughly 2–2.5 cm thick at the base, with smooth, pale bark and the S-curve typical of commercially grown Fukien tea. Trees this size are usually 5–10 years from a cutting, most likely 6–8. Soil holds round slow-release fertilizer pellets and perlite, so it is already being fed; no extra feeding needed for now. Photo: `photos/2026-12-06-trunk-base-soil.jpg`. |

## Open issues

- [x] **White spots on leaves.** Resolved 2026-12-06: wipe test confirmed mineral/spray residue,
      not mildew. Wipe the worst leaves gently or rinse the foliage with lukewarm water. Mist only
      with distilled/rain water, or use a humidity tray instead.
- [ ] **Debris on soil.** Remove the dead leaves and bark bits from the surface to reduce fungus
      and pest hiding spots. Still a few dried leaves on the soil on 2026-12-13.
- [ ] **Possible insect on pot rim** (left side of trunk-base photo). Watch for fungus gnats
      (small black flies around damp soil); yellow sticky traps catch them, and letting the top
      layer dry slightly between waterings helps.
- [ ] **Shoot from trunk base.** A small leafy shoot grows from the base of the trunk. Confirmed in
      the 2026-12-10 close-ups. Decided 2026-12-10: remove it in styling session 1a (March 2027, see
      `styling-plan.md`). Leave it until then.
- [ ] **Choose the front.** Before any styling cuts, pick and mark the front, and take four-sides
      and top-down photos (close-ups done 2026-12-10) (`styling-plan.md`, Phase 0).
- [ ] **Mi Flora calibration.** Sensor is live and entities renamed (2026-12-07); still needs 1-2 weeks
      of soil observation to calibrate dry/wet levels (see `home-assistant/README.md` "Calibration").
- [ ] **Deploy package to the live host.** `bonsai_care.yaml` is committed to `beelink-homeserver` but
      not yet copied to the live host's `/config/packages/` or loaded -- needs host filesystem access
      and a restart, both pending the owner's go-ahead.
- [x] **Winter light.** Resolved 2026-12-08: grow lamp over the tree on a Zigbee outlet, 07:00–21:00.
      New shoots all over the canopy by 2026-12-13. Confirm the light level once Mi Flora calibration is done.
