## Layers

The **Layers** list is at the bottom of the properties panel.

- **+ Layer** adds one and makes it active. Every new device, link, text, quick add or duplicate
  goes into the active (highlighted) layer, which you choose by clicking it. Double-click to rename.
- The **tick box** shows or hides a layer. Hidden items cannot be clicked or selected, a link is
  hidden when its own layer or either of its devices is, and adding something to a hidden active
  layer shows it again.
- The **padlock** locks a layer: its items stay visible but are read only. They cannot be clicked,
  selected, moved, edited or connected to (clicks go through to what is underneath, and lines
  cannot be dropped on locked devices). New items cannot be added while a locked layer is active,
  and a locked layer cannot be removed. Locked items still serve as Ctrl+drag alignment targets.
- The **tag** icon shows the layer's name in the lower right corner of each of its devices (on
  screen and in exports). It is off by default and can be turned on per layer. With a device
  selected, drag its layer name anywhere, also outside the device; it moves along with the device,
  and **Auto position** beside the name in the panel puts it back in the corner.
- **Remove** deletes the active layer with everything on it (asking first if it is not empty;
  Ctrl+Z restores it). The last layer cannot be removed.
- Move a selection to another layer with the **Layer** box in the panel.

Changing layers (showing, hiding, locking, choosing one) leaves the list where it was scrolled to.

### Sub-layers and order

**+ Sub-layer** adds a layer under the active one. A layer's sub-layers are listed indented under
it, and its ▸ / ▾ shows them or folds them away. Hiding or locking a layer hides or locks the
layers under it too (their own tick boxes keep their state, greyed out); auto layout keeps
sub-layers with their layer; removing a layer removes the layers under it.

Drag a layer up or down to change the order (an insertion line shows where it goes; the layer it
would be under lights up lightly), or onto the middle of another layer to put it under that one
(which lights up as its new parent). Its sub-layers move with it, as deep as layers go. One undo
step each; a layer cannot go under itself, and the frame's layer stays.

### Ports on layers

Ports can be on a layer of their own: the **Layer** box of a selected port (by default a port is on
its device's layer). Hiding that layer hides the port and its name, while its lines stay, and
locking it makes the port read only. New ports go into the active layer when that is not their
device's, so with an "Interfaces" layer active, the ports you make (also by drawing lines) land on
it. Removing a layer puts its ports back on their devices' layers.

### Cabling through hidden patch panels

Cabling that runs on through patch panels stays end to end, whether drawn by hand (a line into a
socket at the front, one from the same socket's back) or from NetBox (its cable paths). Hide the
layer of the patch panels and the server's line goes straight to the switch port it reaches, looking
like the line it starts with; hide only one of two panels and it runs from the other one on.

These lines are drawn on screen, in SVG and PNG, routed afresh clear of what is shown. Clicking one
selects the first cable it stands for (its type, color and label set the line) with the ports at
both ends lit, and pointing at one tells what it connects end to end. They are not bent by dragging
(show the layer to change the cabling), and draw.io export does not have them.

### Layers in files and exports

Layers are saved in the file. SVG export leaves hidden layers out; draw.io export writes them as
draw.io layers (hidden ones hidden), and sub-layers as layers named after both ("Servers / srv-01").

## Layer backgrounds

Select a layer in the list and its background settings show right above the list: a rectangle
behind the layer's devices and texts, and those of the layers under it, grouping them, with a
**margin** around them. The checkbox turns it on or off, and changing any setting turns it on (the
frame's layer has none). Where a layer
under it has a background of its own, the outer background holds it, so backgrounds nest (a
building around its rooms, a room around its racks). Choose **rounded** (with a radius) or **square**
corners, a **border** (none, solid, dashed, dotted) with its width and color, and a **fill** color
with its **opacity** in percent.

It follows the devices as they move and resize, sits under everything else (clicks go through it),
is left out while the layer is hidden or empty, and the frame and Fit include it. A layer with a
background is a group for [[auto layout|Auto layout]]: its devices are kept together. Lines do not
count, since they may run to other layers. SVG, PNG and draw.io show it (on the layer's draw.io
layer, skipped when read back).

## Sheets

A document can hold several sheets (pages), shown as tabs under the canvas.

- Click a tab to switch; **+** adds an empty sheet after the current one.
- **Double-click** a tab to rename it in place (Enter keeps the name, Escape cancels).
- **Drag** a tab sideways onto another to move it there (a blue bar shows where; the sheet in view
  stays in view).
- The **×** on each tab removes it with everything on it, asking first unless it is empty; the last
  sheet cannot be removed.

Adding, removing, renaming and moving sheets are undone with Ctrl+Z like any edit, and undo or redo
shows the sheet the change was on. Each sheet keeps its own zoom and position. All sheets are saved
in the one file; draw.io export writes one page per sheet, named after it, while SVG and PNG show
the sheet in view (the first sheet from the command line).

## Stacking order

One front-to-back order is shared by all layers, so an item on any layer can sit in front of or
behind items on any other. New items go on top.

Use **Arrange** in the panel, or with the canvas focused: Home to front, Page Up or Ctrl+] one step
forward, Page Down or Ctrl+[ one step backward, End to back. A step moves past the next item that
overlaps it. Links take part too, so a link can be drawn over a device. Older files keep their look:
links under devices, texts on top.
