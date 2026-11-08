A frame is a border with a header and footer around the whole diagram: a title block, a slide, a
document control table. With nothing selected, pick a **Frame** template in the panel. The panel
then shows the fields that template uses.

## Templates

**Basic**
- **lines**: a plain outline, title in a ruled header, footer below
- **banner**: a colored header band with the title in white and a tinted footer band
- **minimal**: no outline; a large title above, a thin rule and small print below
- **card**: a rounded card with a soft shadow

**Business**
- **corporate**: an accent bar down the left, company name and logo top right, one line of small print
- **report page**: centered title, rules, page number in the middle, the note in capitals on the right
- **presentation**: a 16:9 slide around the diagram, with a large title and a slim footer with logo,
  page number and an accent bar
- **executive summary**: a title band and a summary text panel beside the diagram, wrapped to fit
- **customer proposal**: the customer's logo left and yours right, "Prepared for" and "Prepared by",
  a confidentiality notice

**Technical drawing**
- **title block**: double border and a labeled table along the bottom with title, author, note, page
  and last change
- **ISO title block**: coordinate zones 1, 2, 3… and A, B, C… around the edges and a title block in the
  bottom right corner with drawing number, revision, sheet, drawn and checked by, and date
- **revision block**: the title block with a revision table above it, one row per line in the panel
  (*rev | date | change | by*)
- **blueprint**: white lines and text on blueprint blue with a grid; the diagram keeps its colors
- **as-built**: a red AS-BUILT stamp and a handover table (installed by, commissioned, accepted by
  with a signature line, last change, page)

**Documentation & governance**
- **controlled document**: a document control table with ID, version, classification, owner, next
  review and last change; "Uncontrolled when printed" in the footer
- **sign-off**: three signature boxes (prepared, reviewed and approved by), each with signature and
  date lines
- **solution design**: version, owner, reviewers and a status badge (draft, in review, final)
- **change request**: change ID under the title and a status badge (draft gray, approved green,
  implemented blue, rejected red); footer with author and approver
- **classification banner**: bars at the top and bottom with the level (PUBLIC green, INTERNAL blue,
  CONFIDENTIAL amber, RESTRICTED red)

**Operations**
- **site sheet**: site name, address and a site code box in the header, and a legend in the footer
  of the line types the diagram uses, with a sample of each
- **data center location**: a location path like EU › Berlin › HQ › Room 2.14 above the title and
  the location code in a box
- **incident report**: a severity badge (P1 critical to P4 low) and a colored top bar, incident ID,
  start and end, affected services
- **NOC display**: a dark wall display with a status pill (operational, degraded, outage,
  maintenance); dark lines show little contrast on it

## What every template can show

- a **watermark** (e.g. DRAFT, CONFIDENTIAL, SAMPLE): large, faint and diagonal over the diagram;
  red for confidential or restricted
- a **logo**: a PNG or JPEG of up to 1 MB, kept inside the .stratagram file so it travels with it
- a **second logo** (the customer's): left in the customer proposal, otherwise beside the first
- a page number (e.g. 1/3), the file name, the date and time of the last change
- the margin and the color

## How it behaves

The frame sizes itself to everything shown plus the margin, widens to fit its texts, and follows the
diagram as it changes. The time of the last change is saved with the file.

It lives on its own **Frame** layer at the bottom of the stack, which holds only the frame: it cannot
be the active layer, items cannot be moved onto it, and items found on it in a file move to the
first other layer. Untick the layer to hide the frame, and remove the layer (or pick *none*) to drop
it. Clicks go through it.

SVG export uses the frame as the page. draw.io gets it as plain shapes on the Frame layer (left out
when opened or pasted back into Stratagram, and not copied to the clipboard).

## Defaults

Defaults for the fields go into the configuration file (see [[Configuration]] for where it is): keys
under `[frame]` apply to every template, keys under `[frame-<template>]` (e.g. `[frame-site]`,
`[frame-classification]`) override them for that one.

```ini
[frame]
auto=true
template=site
author=Shin
company=ACME Networks
color=#0f766e
logo=/home/shin/Pictures/acme.png
show_file=true

[frame-site]
doc_id=BER-01
address="Hauptstr. 1, Berlin"

[frame-classification]
level=confidential
```

- A new frame takes all of them; switching templates fills in only what is still empty, so nothing
  typed is lost.
- `logo=` takes the path of a PNG or JPEG. `auto=true` gives every new diagram a frame right away
  (with `template=`, default lines).
- The file is read whenever a frame is made, so changes apply without a restart. Values that do not
  fit (e.g. `margin=wide`) are reported in the status bar.

Keys: title, subtitle, author, note, company, customer, doc_id, version, revision, owner,
review_date, reviewer, approver, status, level, severity, start, end, services, address, location,
installer, commissioned, summary, page, watermark, show_date, show_file, margin, color, logo, logo2.
Sections per template use the names in the [[File format]]: `[frame-proposal]`, `[frame-incident]`,
`[frame-asbuilt]` and so on.

### Save as default

**Save as default** in the Frame section writes the current frame's reusable fields there for you:
**All templates** into `[frame]` (with the template, which `auto=true` uses), **Only <template>** into
that template's section.

Saved are author, company, note, color, margin, the show date and file name options, classification
level, owner, reviewer, approver, installer and both logos (copied to `stratagram/logos/` next to
the configuration file, so they keep working when the diagram moves). Title, subtitle, IDs,
versions, dates, customer, status and revisions stay with the diagram. Fields left empty are taken
out of that section; the rest of the file is kept.
