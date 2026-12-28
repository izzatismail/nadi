# Nadi: Design System (draft)

Status: **Proposed**, first exploratory set for feedback. Based on PRD v0.4. One design for Android and iOS. Mockups: [mockups/README.md](mockups/README.md).

## Direction

Calm and plain: warm paper background, deep teal for actions, large rounded cards, one main action per card. No red or green for values, doses or trends (SUM-05).

## Font

**Atkinson Hyperlegible Next** (Braille Institute), designed so that similar characters are easy to tell apart. Weights used: 400, 600, 700.

- Licence: SIL Open Font License 1.1, read on 2026-12-28 in [OFL.txt](https://github.com/googlefonts/atkinson-hyperlegible-next/blob/main/OFL.txt) of the Google Fonts repository. It allows bundling and redistribution with software; the font may not be sold by itself. The [Braille Institute page](https://www.brailleinstitute.org/freefont/) also states free commercial use, under its own agreement (not read).
- Bundle the OFL release, the same files on both platforms, and keep its licence text in `shared/fonts/` when added.
- English and Bahasa Malaysia use basic Latin, which the font covers. No currency symbols are needed.

## Colour tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | #F6F3EC | #0F1615 | Screen background |
| surface | #FFFFFF | #19221F | Cards, inputs, tab bar |
| surface-variant | #ECE7DC | #26312E | Logged or later items |
| text | #17211F | #F1EEE6 | Main text |
| text-secondary | #46524F | #BAC5C1 | Supporting text, second chart series |
| primary | #0B5F5A | #82D3C8 | Buttons, links, selection, first chart series |
| on-primary | #FFFFFF | #052724 | Text on primary |
| primary-container | #DAECE9 | #1E3E3A | Selected state background |
| on-primary-container | #063B38 | #CFF0EB | Text on selected state |
| outline | #737E7B | #7F8D88 | Input and chip borders |
| divider | #DDD7CA | #33403C | Chart gridlines |

Calculated contrast for option 1, both themes: text pairs are at least 6:1; input borders are at least 3.7:1 against their backgrounds. Gridlines are decorative.

## Colour option 2: lighter teal (teal2)

**Chosen colour** (product owner, 2026-12-28). Option 1 (the table above) is kept for reference. Only the tokens below differ; all others are shared. Penpot colour groups: `teal2-light`, `teal2-dark`. The teal2 screens reuse the same components and text styles, with colour overrides.

| Token | Light | Dark | Use |
|---|---|---|---|
| primary | #367C80 | #80C7CB | Button fills, borders, selection, chart series |
| primary-text | #317175 | #80C7CB | Teal text on any background |
| on-primary | #FFFFFF | #092325 | Text on primary |
| primary-container | #DCEBEB | #1E3A3C | Selected state background |
| on-primary-container | #123F42 | #D3ECEE | Text on selected state |

Why `primary-text`: `#367C80` as small text falls below 4.5:1 on three light backgrounds. `#317175` is the same hue, darkened until all pass. The dark accent is the same hue (about 183 degrees), lightened.

| Text on | #367C80 | #317175 |
|---|---|---|
| surface #FFFFFF | 4.83 | 5.60 |
| bg #F6F3EC | 4.35 (fails) | 5.05 |
| surface-variant #ECE7DC | 3.91 (fails) | 4.54 |
| primary-container #DCEBEB | 3.94 (fails) | 4.57 |

Other option 2 pairs: white on `#367C80` 4.83; light on-primary-container 9.43; dark accent on bg, surface, surface-variant and container 9.56, 8.49, 7.01, 6.35; dark on-primary 8.56. As a border or chart line (3:1 needed) `#367C80` passes.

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
| key | 28 | 600 | 1.2 | Keypad digits |

## Spacing and shape

- Screen side padding 20; card padding 16; gaps 6 to 14.
- Radius: inputs 12, chips and keys 14, cards 16 to 24, buttons fully rounded.
- Touch targets at least 48 (NFR-05). Main buttons are 56 high.

## Components

Penpot library components: `button/primary`, `button/secondary`, `button/text`, `chip/off`, `chip/selected`, `tab-bar/today`, `tab-bar/summary`.

Drawn in the screens and not yet made into components: top bar, cards, text input, time row with checkbox, reading field, keypad, statistic, chart, icons (drawn for this project, no third-party set).

States shown: button default; chip off and selected; reading field idle and active; dose due and taken; time row off and on. Pressed, disabled, focus, error, empty, loading and the Undo snackbar are not designed yet.

### Time row with time button (add medicine)

Penpot component: `teal2/time-button`, inside a row with a tick box and the period name (Morning, Afternoon, Night). Basis: MED-01.

- Two separate targets. Tapping the time button opens the system time picker. Tapping anywhere else on the row ticks or unticks that period.
- The button is 48 high, with a pencil icon (drawn for this project) and the time. Ticked: `primary` border, width 2. Unticked: `outline` border, width 1. Text and icon use `primary-text` on `surface`.
- Times are pre-filled with 08:00, 14:00 and 20:00 and shown in the phone's time format, with no "~".
- A changed time applies to that medicine only.
- Screen readers need two controls per row, each naming the period (Proposed).
- Not designed yet: the unticked time tap (whether it also ticks the row), the picker, pressed and focus states, large text.

### Reading tags

The tags sit under the label "Anything to note? (optional)" (REC-06).

## Not yet covered

Large-text and Bahasa Malaysia layout checks (NFR-04, SET-03), screen reader labels and order, dark theme beyond the home screen, and platform differences (to be listed in DESIGN.md).
