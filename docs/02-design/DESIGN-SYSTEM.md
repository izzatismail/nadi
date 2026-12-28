# Nadi: Design System

Status: **Proposed**. The colour (teal2) is chosen; nothing else is approved. Based on PRD v0.4. One design for Android and iOS. Behaviour and accessibility: [DESIGN.md](DESIGN.md). Mockups: [mockups/README.md](mockups/README.md).

## Direction

Calm and plain: warm paper background, teal for actions, large rounded cards, one main action per card. No red or green for values, doses or trends (SUM-05).

## Font

**Atkinson Hyperlegible Next** (Braille Institute), designed so that similar characters are easy to tell apart. Weights used: 400, 600, 700.

- Licence: SIL Open Font License 1.1, read on 2026-12-28 in [OFL.txt](https://github.com/googlefonts/atkinson-hyperlegible-next/blob/main/OFL.txt) of the Google Fonts repository. It allows bundling and redistribution with software; the font may not be sold by itself. The [Braille Institute page](https://www.brailleinstitute.org/freefont/) also states free commercial use, under its own agreement (not read).
- Bundle the OFL release, the same files on both platforms, and keep its licence text in `shared/fonts/` when added.
- English and Bahasa Malaysia use basic Latin, which the font covers. No currency symbols are needed.

## Colour tokens

Teal2 is the chosen colour (product owner, 2026-12-28). The Penpot library colours use these names, in the groups `light` and `dark`.

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | #F6F3EC | #0F1615 | Screen background |
| surface | #FFFFFF | #19221F | Cards, inputs, tab bar |
| surface-variant | #ECE7DC | #26312E | Logged items, "Next" and "Later" rows, the illustrated keyboard |
| text | #17211F | #F1EEE6 | Main text |
| text-secondary | #46524F | #BAC5C1 | Supporting text, second chart series |
| primary | #367C80 | #80C7CB | Button fills, borders, selection, first chart series |
| primary-text | #317175 | #80C7CB | Teal text on any background |
| on-primary | #FFFFFF | #092325 | Text on primary |
| primary-container | #DCEBEB | #1E3A3C | Selected state background |
| on-primary-container | #123F42 | #D3ECEE | Text on selected state |
| outline | #737E7B | #7F8D88 | Input and chip borders |
| divider | #DDD7CA | #33403C | Chart gridlines (even steps: 50, 100, 150) |
| error | #9B1C1C | #F4B6B0 | Form errors, the reminders-off card border, the final delete-all button. Never for readings or doses |

Why `primary-text`: `#367C80` as small text falls below 4.5:1 on three light backgrounds. `#317175` is the same hue, darkened until all pass. The dark accent is the same hue (about 183 degrees), lightened.

| Text on | #367C80 | #317175 |
|---|---|---|
| surface #FFFFFF | 4.83 | 5.60 |
| bg #F6F3EC | 4.35 (fails) | 5.05 |
| surface-variant #ECE7DC | 3.91 (fails) | 4.54 |
| primary-container #DCEBEB | 3.94 (fails) | 4.57 |

Other pairs: white on `#367C80` 4.83; light on-primary-container 9.43; dark accent on bg, surface, surface-variant and container 9.56, 8.49, 7.01, 6.35; dark on-primary 8.56. As a border or chart line (3:1 needed) `#367C80` passes. Error text on bg and white text on an error button, light theme, both exceed 7:1; dark pairs use `on-primary` on `error`. Gridlines are decorative.

## Text styles

Size in dp/pt; all scale with the system text size. Nothing is below 16.

| Style | Size | Weight | Line height | Use |
|---|---|---|---|---|
| display | 32 | 700 | 1.2 | Screen greeting and tab titles |
| title | 24 | 700 | 1.25 | Top bar, summary figures |
| heading | 20 | 700 | 1.3 | Card titles |
| body | 18 | 400 | 1.4 | Body and input text |
| body-strong | 18 | 600 | 1.4 | Buttons, item names |
| label | 16 | 600 | 1.3 | Field labels, chips, tabs |
| caption | 16 | 400 | 1.35 | Supporting text |
| number | 44 | 700 | 1.1 | Reading entry values |
| key | 28 | 600 | 1.2 | Digits in the illustrated keyboard only |

## Spacing and shape

- Screen side padding 20; card padding 16; gaps 6 to 14.
- `space-title-gap` 24: below a large title or top-bar title, before the next item. A line directly under a title (date, subtitle) stays with it, and the 24 goes below that line.
- Radius: inputs 12, chips and keys 14, cards 16 to 24, buttons fully rounded.
- Touch targets at least 48 (NFR-05). Main buttons are 56 high.

## Components

Penpot library components (on the `Components` page): `button/primary`, `button/secondary`, `button/text`, `button/danger`, `chip/off`, `chip/selected`, `time-button/default`, `snackbar/default`, `tab-bar/today`, `tab-bar/summary`, `tab-bar/medicines`, `tab-bar/visits` (the tab labelled "Appointments"; the component name is unchanged). All screens use these. Dark screens override their colours with the `dark` group.

| Component | Make-up | States |
|---|---|---|
| Button | 56 high, fully rounded, grows with text | default; pressed, disabled and focus not drawn |
| Chip | 48 high, radius 14 | off, selected (border width 2 and tint) |
| Period row with time button | Tick box, period name, pencil and time | ticked, unticked; large text stacks |
| Reading field | Label, large value, unit. In blood pressure entry the three fields are 104, 104 and 126 wide at 390, so "Pulse (optional)" fits on one line | idle, active, empty. An input-limit problem is shown by the dialog, with no red border |
| Number keyboard | The phone's own, not a Nadi component. The mockups show an illustration | with a decimal key for glucose and weight |
| Text input | Label above, 56 high. An optional field's label ends "(optional)" | empty, filled, focused, error |
| Bottom bar | Fixed bar with a 1 px `divider` line and the main button; drawn in place | at the bottom; above the keyboard. At large text there is no fixed bar: the button scrolls with the form |
| Chart legend | Round teal marker and square grey marker, each with a `text-secondary` label | same on week and month |
| Card | Radius 20 or 24 | plain, due (teal border, medicines and readings), just logged (summary and Undo, no border), completed, warning |
| List row | Title, detail, chevron, icon or status | default; done (tick and chevron); Next or Later (surface-variant) |
| Tab bar | Four tabs, icon and label. Widths at 390 wide: 78, 92, 96, 116 | one selected; two rows at large text |
| Snackbar | Message and Undo button | shown, hidden |
| Dialog | Scrim, title, text, stacked buttons | confirm, warning, error |
| Empty state | Icon circle, heading, one line, action | used on Today, Medicines, History, Summary, Appointments |
| Loading | Placeholder blocks | Today only; local data should load at once |

Only the components listed for the Penpot library are reusable there; the rest are drawn in place. Icons are drawn for this project; no third-party set.

### Time button behaviour (MED-01)

- Two targets per row. Tapping the time button opens the system time picker; tapping elsewhere on the row ticks or unticks the period.
- Choosing a time on an unticked period also ticks it.
- Times are pre-filled with 08:00, 14:00 and 20:00, shown in the phone's format, with no "~".
- A changed time applies to that medicine only. Reading reminder times (MED-05a) use the same row and apply to that reading only.
- Ticked: `primary` border, width 2. Unticked: `outline`, width 1.

### Dose actions

- Logging actions are in the past tense: "I took all 3", "I took it", "I skipped it".
- In the dose log, the two buttons sit side by side; the primary one takes the remaining width.
- A logged row shows one text action: "Undo" while it is still offered, then "Change".

### Form errors

Error text in `caption`, `error` colour, directly under the field or group it belongs to.

### Reading tags

The tags sit under the label "Anything to note? (optional)" (REC-06).

## Not yet covered

Pressed, disabled and focus states; motion; app icon and splash; dark theme for most screens; sizes above 200% text; landscape and tablets.
