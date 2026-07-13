# Fonts

The theme currently uses EmulationStation's built-in font so it renders out of the
box with no binary assets.

To give it a proper arcade feel, drop a `.ttf` here (a bold/condensed or pixel font
works well for the Neo Geo MVS look) and wire it up:

1. Copy your font, e.g. `assets/fonts/marquee.ttf`.
2. In `_inc/colors-*.xml` (or the root `theme.xml` `<variables>`), add:
   ```xml
   <fontMain>./assets/fonts/marquee.ttf</fontMain>
   ```
3. Add `<fontPath>${fontMain}</fontPath>` to the text/textlist/helpsystem elements
   in `_inc/system.xml` and `_inc/gamelist.xml`.

Use an SIL Open Font License (OFL) or otherwise redistributable font so the theme
can be shared. Good candidates: *Oswald*, *Teko*, *Chakra Petch*, or a pixel font
like *Press Start 2P*.
