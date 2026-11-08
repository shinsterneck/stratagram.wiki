Deep zoom puts objects inside objects: the inside of a data center, a rack or a cloud, drawn in the
device itself.

Turn on **Zoom into** in the toolbar (Ctrl+I) and the view can zoom in without limit. Zoom into a
device until it fills the view and add things inside it as usual (double-click, quick add, + Text,
lines). They are made at that zoom level's scale, so they look normal now but are small inside the
device, which itself keeps its size.

Zoom back out and the diagram looks exactly as before, with the inner items fading out; zoom back
in and they reappear. Items one level in only show beyond 400% (the most you can zoom without deep
zoom), fully from 600%; without deep zoom they stay hidden. It works at any depth (each level is 8x
smaller than the one around it), and the grid and snapping follow the level.

## Working inside a device

- While zoomed into a device, its inside is the background you work on (double-click adds,
  dragging selects) and its name shows as a small header. Its border and ports still take lines.
- Things made inside a device while zoomed into it belong to it and stay inside it: dragging,
  nudging or resizing them (or a note's box) stops at its border.
- A device holds whatever lies completely inside it and in front of it. Moving it moves its
  contents, auto layout keeps them with it, and lines from inside may leave it.
- Copies pasted while zoomed in are made at that level's size.
- The panel shows sizes and line widths as they look at the item's own level.

Exports keep everything at its scale.
