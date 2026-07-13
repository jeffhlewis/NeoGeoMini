# es-theme-ngmini

A **Batocera EmulationStation** theme for the **Neo Geo MVS Mini** arcade cabinet.

Dark arcade-marquee aesthetic: SNK red + marquee gold on near-black, with a scanline
texture and a `NEO·GEO MINI` wordmark. It renders on any Batocera system list — the
system carousel is text-based by default, so no per-system art is required to get
started.

![theme](assets/art/wordmark.svg)

## Features

- **System view** — horizontal carousel with the `NEO·GEO MINI` wordmark, per-system
  name, and a manufacturer/year subtitle.
- **Gamelist views** — `basic` (full-width list), `detailed` and `video` (list +
  boxart/marquee/preview video + metadata block with star ratings).
- **Menu styling** — themed ES settings menus.
- **3 built-in colorsets** — *Neo Red* (default), *Gold Marquee*, *Mono Arcade* —
  switchable in-app with no restart.
- **Vector art** — backgrounds, selector bar and rating stars are SVG, so they stay
  crisp at any resolution (1080p, 720p, handheld).

## Install

**On a running Batocera device:**

```sh
# themes live in /userdata/themes on Batocera
git clone https://github.com/jeffhlewis/NeoGeoMini.git /tmp/ngmini
cp -r /tmp/ngmini/es-theme-ngmini /userdata/themes/es-theme-ngmini
```

Then in EmulationStation: **Main Menu → User Interface Settings → Theme Set →
`es-theme-ngmini`**. Pick a colorset under **Theme Configuration**.

> Only the `es-theme-ngmini/` folder is the theme — copy that directory (the one
> containing `theme.xml`) into `/userdata/themes/`.

## Structure

```
es-theme-ngmini/
├── theme.xml              # root: defaults, colorset subset, view includes
├── _inc/
│   ├── colors-neored.xml  # colorset variables (default)
│   ├── colors-gold.xml    # colorset variables
│   ├── colors-mono.xml    # colorset variables
│   ├── system.xml         # system carousel view
│   ├── gamelist.xml       # basic / detailed / video views
│   └── menu.xml           # ES menu styling
└── assets/
    ├── art/               # backgrounds, selector, stars, wordmark (SVG)
    ├── logos/             # optional per-system logos (see logos/README.md)
    └── fonts/             # optional custom font (see fonts/README.md)
```

## Customize

- **Colors** — edit the `<variables>` in `_inc/colors-*.xml`. Every element reads
  `${colorAccent}`, `${colorAccent2}`, `${colorText}`, etc., so one edit re-skins the
  whole theme.
- **Carousel style** — change `<type>horizontal</type>` in `_inc/system.xml` to
  `horizontal_wheel` for an arcade "spinner" feel (`logoRotation` applies to wheel
  types).
- **Per-system logos** — see `assets/logos/README.md`.
- **Custom font** — see `assets/fonts/README.md`.

## Development notes

- Targets `formatVersion` 7 (current Batocera / v29+).
- Coordinates are normalized (0–1) and designed around 16:9; they scale to other
  aspect ratios.
- Tips while iterating: launch ES windowed to surface XML errors, and press **F5**
  in a view to hot-reload after editing a file.

## Credits

Theme by Jeffrey Lewis for the NeoGeoMini project. Structure follows the
[batocera-emulationstation](https://github.com/batocera-linux/batocera-emulationstation)
theme system (`THEMES.md`).
