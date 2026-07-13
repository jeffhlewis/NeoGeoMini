# System logos

By default the system carousel is **text-based**: each system shows its full name,
so the theme works for every system with zero extra art.

To use real logo art, add files here named by the system's **theme key**
(`${system.theme}`), then uncomment the `<image name="logo">` block in
`_inc/system.xml`.

Examples of theme keys relevant to a Neo Geo / arcade cabinet:

| File to add        | System                         |
|--------------------|--------------------------------|
| `neogeo.svg`       | Neo Geo AES / MVS              |
| `neogeocd.svg`     | Neo Geo CD                     |
| `fbneo.svg`        | FinalBurn Neo (arcade)         |
| `mame.svg`         | MAME (arcade)                  |
| `arcade.svg`       | Arcade (collection)            |
| `snk.svg`          | SNK grouping                   |

SVG is preferred (scales cleanly on the marquee). PNG works too. `default.svg` is the
fallback shown for any system without its own file when the logo block is enabled.
