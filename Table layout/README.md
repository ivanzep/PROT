# Table Layout — seating planner

Single-file, no-dependency web app for planning seat assignments for an event (built around ~150 guests, works for any size). Open `index.html` in a browser — no server needed.

## How it works

- **Guests** are cards in the left panel (bottom panel on phones), color-coded by **group** (family, friends, work…). Add one at a time, or **Bulk add / paste list** with `Name, Group, Table, Menu` per line — straight from Excel/Google Sheets, or a CSV file. A header row is detected (`Name`/`Nombre`, `Group`/`Grupo`, `Table`/`Mesa`); a numeric table like `3` maps to `Table 3`, and unknown tables are created with 10 seats. **More → Download guest CSV template** gives a blank `Name, Group, Table, Menu` sheet to fill in and import.
- **Tables**: **+ Table** adds one or several at once — any seat count (1–40), round or rectangular. Drag a table by its center to move it. Tap a table to open its panel: rename, change seats/shape (seat count can't go below the guests already seated; reducing it keeps everyone seated — only guests in removed seats move into the table's open seats), see who's seated, duplicate, unseat all, delete.
- **Seating**: drag a guest card onto a table (takes the next free seat) or onto a specific seat. Dropping on an occupied seat swaps the two guests. Drag a seated guest back to the list to unseat. On touch screens, press-and-hold a card briefly before dragging (so the list can still scroll); seated guests drag immediately.
- **Menus**: as many as you need — **Edit** in the Menu section adds, removes, renames and recolors them (removing a menu sets its guests back to "not chosen", after a confirmation). Set per guest in the add form, guest editor, CSV `Menu` column (the menu's name or its number), or tap the menu button in a table's panel to cycle through them. Seats carry a small badge with the menu's number in its color; each table shows per-menu counts, the header shows totals, and the Menu chips highlight one menu across the room.
- **Shapes**: **+ Shape** adds a labeled rectangle or circle/oval — presets for Dance floor, Bar, Stage, DJ, Buffet, Cake, Gifts, Photo booth, Entrance, Lounge, or custom. Drag to move, drag the corner handle to resize; tap one to edit label, size, form, color, rotate 90°, duplicate or delete. Shapes sit under the tables and are included in Fit and the print-out.
- **Show / hide**: **Elements** lists every table and shape with an eye toggle. Tick several (or shift-click tables/shapes on the floor) and use **Hide** / **Show**; **Show all** brings everything back. Hidden items aren't deleted — guests stay seated and counts don't change — but they're left off the floor, Fit, auto-arrange/auto-seat, the print preview, the guest-list page and the PDF. Clicking a name in the list jumps to it (and unhides it).
- **Colors**: tap the color dot on any group or menu chip to change its color (menus can also be set in **Rename**). Menu badges pick black or white text automatically.
- **At a glance**: seat colors show how groups are clustering; tap a group chip to dim everyone else. Each table shows `seated/seats`; header pills show totals, unseated count, and any seat shortfall.
- **More menu**: auto-arrange tables in a grid, auto-seat remaining guests (keeps groups together where they fit), export seating CSV (`Table, Seat, Name, Group, Menu`), save/load the whole plan as `.json`, print the layout, load a 150-guest sample.
- Tap a guest card or seat (without dragging) to edit name/group/table or delete.

## Layout & printing

- **☰** (top left) collapses the guest panel to give the floor plan the whole screen.
- Seats show each guest's **full name**, written outward from the table; **Names** toggles them off.
- **More → Print preview…** shows real pages: Letter, Legal, Tabloid, ARCH C/D/E, A4–A1, landscape or portrait, margins, and a title (defaults to the event name). **Fit to page** scales the plan to the printable area; **− / +** (or Ctrl/⌘-scroll) zooms it and you can drag the plan to reposition it on the sheet. Optional **Guest list pages** add the same table-style list as **Guest list by table** (same columns, header details and layout choices — **List options…** opens them), laid out on the plan's paper size and margins. **Export PDF** (in the preview, or **More → Export PDF…**) writes exactly what the preview shows as a vector PDF — sharp at any zoom, real text, same on every computer — and is the reliable way to get a print-ready file; the browser's own Print dialog can still rescale or add margins/headers depending on its settings.

## Guest list by table

**More → Guest list by table…** opens a printable list of every guest grouped by table. Each part can be switched on or off (your choices are remembered):

- **Columns**: Seat #, Group, Group color, Menu, Check-in box (for the door), Notes (blank column to write in) — Name is always shown.
- **Table header**: seat count, menu totals, group mix (e.g. "Bride family 6, Cousins 4").
- **Include**: unseated guests, empty tables, hidden tables.
- **Layout**: **Columns − / +** sets how many columns per page (up to as many as fit at ≥ 2 in wide — e.g. 3 on Letter portrait, 6 on Tabloid landscape; also in the floor-plan print preview), new page per table; **Tables** order — plan order, name A→Z / Z→A (natural: Table 2 before Table 10), most or fewest guests (also in the floor-plan print preview); **Guests** within a table by seat or by name; paper size, orientation and title.

The preview shows the real pages at the chosen paper size and orientation (page count next to the options). Long names and groups wrap onto a second line instead of being cut off; long tables continue onto the next column/page marked "(cont.)". **Export PDF** and **Print** produce exactly the pages shown.

## Saving files

Type an **event name** next to the title — it's the default file name for everything you save. **Save plan as…**, **Export seating CSV…** and **Save guest CSV template…** let you name the file: Chrome/Edge open the native Save dialog (pick name and folder); other browsers ask for a name, then save to Downloads.

## Storage

The plan autosaves to the browser's `localStorage` (`table-layout-plan-v1`) — it lives in that one browser only. Use **Save plan (.json)** to back it up or move it to another device, **Load plan** to restore.
