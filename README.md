# Seating Planner

A seating chart tool for weddings and other sit-down events.

**One file: `index.html`.** Double-click it in any browser. No server, no database,
no build step, no dependencies, no account. Works offline, works on a phone
(guest list on top, floor plan below, drag it with your finger).

Everything you build is saved in that browser automatically, and can be exported
to a `.json` file to move between machines.

## Getting started

The app opens with an **example project**: a fictional couple, 52 guests and a
two-floor venue, so you can click around before committing to anything.

When you are ready:

1. **⋯ → Start a blank project** clears guests, tables, objects and floors.
2. **⋯ → Event details…** sets the couple/event name, venue and date. These appear
   in the header and on printouts.
3. **Import guests** takes a CSV list (see below).
4. **Edit venue** is where you lay out your own floor plan.

**⋯ → Load example project** brings the demo back at any time.

## Building the venue

Click **Edit venue** to enter edit mode. While it is on:

- **Click** a table or object to select it. A dashed outline shows what is selected,
  and an action bar appears along the bottom.
- **Shift-click** (or Ctrl/Cmd-click) to add more items to the selection.
- **Drag** the selection to move it. Everything selected moves together, snapping
  to a 10-unit grid.
- **Delete** or **Backspace** removes the selection. So does the red **Delete** button
  in the action bar. You are only asked to confirm when it matters: several items at
  once, or a table that still has guests seated at it (they become unseated, they are
  never lost).
- **Duplicate** copies the selection, offset slightly, and selects the copies.
- **Double-click** an item, or hit **Settings…** in the action bar, to open its settings.
- **Drag the small square** at a selected object's bottom-right corner to resize it.
- **Click empty floor**, or press **Esc**, to clear the selection.
- **+ Table** adds a table to the current floor.
- **+ Object** opens the object picker.
- **+ Floor** adds a floor; **⚙** on the active floor tab renames, resizes or deletes it.

Tables and objects can also be deleted one at a time from their own settings window.

### Tables

Name, chair count, shape (rectangular or round), orientation (↔ / ↕), floor, and
**one side only** for a head table. A rectangular table's size follows its chair
count automatically; a round table grows so the chairs never overlap.

### Objects

Anything on the plan that is not a table:

| | |
|---|---|
| **Structure** | Wall, Door, Column, Blank box, Text label |
| **Circulation** | Stairs, Lift, Entrance, Cloakroom |
| **Facilities** | Restrooms, Kitchen, Smoking area, Kids corner |
| **The party** | Music / DJ, Stage, Dance floor, Bar, Buffet, Cake table, Gift table, Photo booth |

Each has a label (override it with your own text), width, height, rotation, and the
floor it sits on. Pick a different type at any time and the object changes shape.

Walls, doors and columns are drawn solid and unlabelled. Chain a few walls together
to trace an irregular room, and use rotation for anything not square to the grid.

### Floors

A venue can have as many floors as you like: main hall, mezzanine, terrace, garden.
Each floor has its own name and plan size, and its own tab showing how many seats
on it are taken.

**Stairs** and **Lift** objects have a **Leads to** setting. Point one at another
floor and it becomes clickable outside of edit mode, so you can walk between floors
the way guests would.

## Seating guests

- **Seat:** click one or more guests in the left list, then click a table.
  Or click a table and type names into its search box.
- **A full table rejects new guests**, and tells you how many seats are free.
- **Unseat:** the `✕` next to the guest, in the list or in the table window.
- **Move:** select an already-seated guest and click a different table, across
  floors too.
- **Search** ignores accents (`colovic` finds `Čolović`).

## Guest list format

**Import guests** takes a CSV shaped `Group;Name`. A template lives in
[`examples/guests.csv`](examples/guests.csv). Edit it, or export from Excel with
*Save As → CSV*.

```csv
Group;Name
Bride's Family;Margaret Morgan
;Robert Morgan
;Henry Morgan*
;Alice Morgan**
```

- **A blank group** inherits the group from the row above.
- `Name*` = child (4–12), `Name**` = infant (<4). **Both take a seat** and count
  towards the totals.
- Semicolon, tab and comma delimiters are all detected. A header row is optional.
- Re-importing **keeps the existing seating**, matched by name, so you can fix
  typos or add late arrivals without losing your work.

## Saving, moving, printing

- **Save** → downloads the whole project (event, floors, tables, objects, guests,
  seating) as one `.json`.
- **Open** → loads such a file back.
- **Export CSV** → one row per seated guest (Table; Floor; Name; Group; Age),
  with unseated guests at the end.
- **Print** → a tidy per-table list, grouped by floor, three columns to a page.

## Roadmap

- Undo/redo, alignment guides, and marquee (drag-a-box) selection in edit mode.

## Licence

Do what you like with it. Good luck to whoever is using it. 🥂
