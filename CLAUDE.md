# Eckermann Plant Care Repo

Care tracking for the family's plants. One subdirectory per plant under `plants/`, each self-contained:
its own care plan, dated care log, Home Assistant automation package, and photos. See the top-level
[`README.md`](README.md) for the current plant list.

## Layout (per plant, e.g. `plants/bonsai/` -- the first concrete example of this layout)

- `README.md`: plant profile (name, species, owner, location, sensor, status) and a summary of the care plan
- `care-plan.md`: **the care guide** -- the single source for care thresholds (light, water,
  temperature/humidity, feeding, seasonal schedule, pests, etc; adapt headings to what the plant
  actually needs)
- `care-log.md`: dated log (**newest entries at the top**) plus an "Open issues" checklist
- `home-assistant/<plant>_care.yaml`: Home Assistant package implementing the care-plan thresholds as
  sensors/automations against that plant's Mi Flora (or other) sensor entities
- `home-assistant/README.md` and `INSTALL-SPEC.md` (optional but recommended for a new plant's first
  rollout): rollout plan/status table, and a hand-off spec for installing the package on the house HA
- `photos/`: progress photos, named `YYYY-MM-DD-description.jpg`
- Directory slugs are species-based and stable (`plants/bonsai/`, `plants/pitcher-plant/`) even if the
  plant's given name changes -- don't rename the folder when renaming the plant.

## Conventions

- **Keep thresholds in sync:** if a number changes in a plant's `care-plan.md`, change it in that
  plant's `home-assistant/*.yaml` package too, and the reverse.
- Each `home-assistant/*.yaml` package must stay valid YAML. Sensor-based automations must stay silent
  while their sensor entities don't exist yet (so a package can be installed before the hardware
  arrives). Don't assume one plant's thresholds apply to another -- a carnivorous plant like the
  pitcher plant inverts several rules a typical houseplant follows (see `plants/pitcher-plant/care-plan.md`
  for a worked example: wet soil is correct there, not a problem; rising soil conductivity is the
  warning sign instead of low conductivity; never fertilize).
- Each plant's package gets its own `script.<plant>_notify` with an explicit notify action -- don't
  wire one plant's owner's phone into another plant's alerts. If the owner's notify target isn't known
  yet, leave a clear `SETTING`-style placeholder (e.g. `notify.persistent_notification`) rather than
  guessing or leaving it silently broken.
- Log notable care, observations and decisions in that plant's `care-log.md`. Tick off or add open
  issues there.
- Don't commit photos that show people.
- The house Home Assistant config repo (`neckermann/beelink-homeserver`) is where packages actually
  get deployed (`homeassistant/packages/<plant>_care.yaml`) and is the live source of truth once
  installed -- this repo stays the source of the care plan and the package's authored version.

## Public showcase site (`docs/`)

`docs/` is a plain, dependency-free HTML/CSS static site (no build step) served by GitHub Pages from
`main` at `/docs` (live at `https://neckermann.github.io/eckermann-plant-care/`). It's a **public,
read-only highlight reel** -- personality blurbs and a growth timeline per plant -- not the working
documentation. Keep it static-safe:

- **No live data.** No Home Assistant API calls, no sensor readings, nothing that needs secrets.
  Live stats belong in Home Assistant, not here.
- `docs/index.html`: card grid linking to each plant's page. `docs/plants/<name>.html`: one page per
  plant (personality blurb, a short care summary, a growth timeline). `docs/images/<slug>/`: copies
  of that plant's photos (GitHub Pages can't reference `plants/<slug>/photos/` directly across
  paths in a way that's simple to keep working, so photos are duplicated here -- keep both in sync
  when adding new ones).
- **The growth timeline is hand-maintained, not generated.** Each `docs/plants/<name>.html` has an
  HTML comment above its `<ol class="timeline">` explaining the pattern: copy the last `<li>`, add
  the new dated entry (and a `.photo-strip` of `<img>` tags if there are new photos), oldest-first.
  Do this **at the same time** as adding the corresponding entry to that plant's real
  `care-log.md` -- the two are meant to mirror each other, there's no automation syncing them.
- When a new plant is added to `plants/`, add a matching card to `docs/index.html` and a
  `docs/plants/<name>.html` page following the same structure as the existing ones.

## Current plants

- **Cedar of Lebanon** (`plants/bonsai/`): Fukien tea bonsai, owner Nick Eckermann, Office area.
- **The Great Leviathan** (`plants/pitcher-plant/`): *Sarracenia* hybrid/cultivar pitcher plant, owner
  Zander Eckermann, Dining Room area. Notify target still needed from Zander.
- **Jesse** (`plants/spider-plant/`): spider plant (*Chlorophytum comosum*), owner Zander Eckermann,
  Dining Room area, self-watering pot. Notify target still needed from Zander.

See each plant's own `README.md` / `care-log.md` for current status and open issues.
