The selector in the toolbar switches between three looks. The app remembers the choice (the browser
editor per browser), and it changes the canvas, the panels around it, and the SVG and PNG exports.

- **Light**: the diagram as it is drawn, on white.
- **Dark**: a dark navy background. Each light fill turns deep in its own color (a light blue switch
  becomes deep blue) with a bright border of the same color; lines and text turn light.
- **Neon**: near-black fills, fully saturated outlines and icons, cyan lines, and a soft glow on lines
  and outlines (on the canvas and in SVG; PNG has no glow).

A theme never changes the file: diagrams keep the colors they were drawn in, and a dark theme
translates them when drawing. Colors you picked yourself follow the same rule (they keep their hue),
cloud provider tiles keep their brand colors, and a diagram made in one theme looks right in the
others.

draw.io export and the clipboard copies keep the file's colors, since draw.io edits them (and has a
dark mode of its own).

In NetBox the editor follows NetBox's light/dark switch until you pick a theme in the editor.

From the command line, `--theme dark` or `--theme neon` exports SVG and PNG in that theme; see
[[Command line]].
