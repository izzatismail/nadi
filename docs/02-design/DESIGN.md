# Nadi: Design

Status: **Proposed**. Not approved. Based on PRD v0.4 (approved). One design for Android and iOS, Phase 1 only.

Related: [USER-FLOWS.md](USER-FLOWS.md), [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md), [mockups](mockups/README.md). Screen names below are the image names without `-teal2-<theme>.png`.

## Principles

- Speed for elderly users: one main action per card, large targets, few steps.
- Record, remind and summarise only. No judgement of a value or trend, and no red or green on data.
- The same screens, wording and layout on both platforms (NFR-02).

## Decisions by the product owner (2026-12-28)

| Decision | Effect |
|---|---|
| Lighter teal `#367C80` | Colour option teal2. The earlier deep teal option was removed. |
| Editable time per medicine | Each medicine has its own Morning, Afternoon and Night times. |
| One home card per time | Medicines at different times get separate cards, also within the same period. |
| Tapping the time on an unticked period also ticks it | The period is selected with the new time. |

The "per medicine" rule is more specific than MED-01 ("each editable"). Changing the PRD wording needs approval.

## Navigation

Four tabs: **Today**, **Summary**, **Medicines**, **Visits** (the screen title is "Appointments"). Settings opens from a button on Today. All of this is Proposed.

## Screens

| Area | Screens |
|---|---|
| Setup | setup-language-default, setup-notice-default, setup-name-default, setup-medicines-empty, setup-medicines-added, setup-readings-default, setup-reading-times-default, setup-notification-permission-default, setup-test-reminder-sent, setup-done-default |
| Today | home-due, home-due-two-times, home-partial, home-all-done, home-later, home-empty, home-notifications-off, home-loading, dose-log-partial |
| Notifications | notifications-full, notifications-hidden-details |
| Medicines | medicines-list, medicines-empty, medicines-deleted-undo, add-medicine, add-medicine-error, add-medicine-chosen-days, add-medicine-time-picker, edit-medicine-default |
| Readings | add-reading-choose, add-reading-bp, add-reading-bp-confirm, add-reading-glucose-filled, add-reading-pulse-filled, add-reading-weight-filled, error-save-failed |
| History | history-default, history-empty, history-deleted-undo, edit-reading-default, edit-dose-default |
| Summary | summary-week, summary-month-data, summary-empty |
| Appointments | appointments-list, appointments-empty, add-appointment-filled, edit-appointment-default, appointment-follow-up-default |
| Settings | settings-default, settings-readings-default, about-default, privacy-notice-placeholder, feedback-warning-default, delete-all-confirm |

Dark theme is drawn for home-due, home-notifications-off, add-reading-glucose, summary-month and settings. Large text (200%) with draft Bahasa Malaysia is drawn for home-due, setup-notice, add-medicine and add-reading-bp.

## Behaviour

### Today
- One card per reminder time, titled by period ("Morning medicines") with the time.
- Due items first, then completed items, then later items. Only today is shown (SET-06).
- "Take all" logs every medicine on the card. "Choose one by one" or "Skip or snooze" opens the dose log.
- With notifications off, a card at the top says reminders will not appear and opens the phone's settings.

### Reading entry
- An in-app keypad, the same on both platforms. It meets "number pad" (REC-02) but is not the system keyboard.
- Blood pressure moves from upper to lower to pulse by itself (REC-03). How it decides a field is complete is not designed (see gaps).
- The "Is this right?" dialog shows only the entered values. No limits are set or shown (OI-9).
- Date and time are filled with now and can be changed (REC-08).

### Delete and undo
- A deleted item disappears at once. The snackbar with Undo stays 10 seconds, or until dismissed with a screen reader on (DEL-02). A new delete replaces it (DEL-09).

### Summaries
- Week starts on Monday (Proposed). Charts use one teal and one grey series, with different point shapes. Missing days are gaps, not zeros.
- "Highest" and "lowest" blood pressure are taken separately for upper and lower values (Proposed).

## Wording

- SET-07a is used exactly in English.
- The privacy notice is **placeholder text**, marked "[Placeholder]". It must be written before build.
- All other wording is Proposed. All Bahasa Malaysia text is a **draft** and needs review by a fluent speaker, including the medical notice.

## Accessibility

### Large text (NFR-04)
- All text follows the system size. Nothing is truncated.
- Side-by-side items stack: chips, reading fields, the tick and time button, buttons beside text.
- Buttons grow in height and wrap. Screens scroll. The keypad and Save button scroll with the content.
- The tab bar becomes two rows of two. This is a custom bar on both platforms.
- The focused reading field scrolls into view.
- Drawn at 200% only. Larger iOS accessibility sizes are not drawn and must be tested.

### Screen reader (NFR-03)
- Reading order follows the visual order. Each card is announced with its title and time.
- Buttons name their object, for example "Take all 3 morning medicines", "Change Amlodipine".
- A period row has two controls: "Morning, ticked" and "Change morning time, 8:00 AM".
- Icon-only controls have labels: Settings, Back, Previous week, Next week, Delete digit.
- Calendar days say the date and whether it has records. Each chart has a text list of its values.
- Dialogs take focus and return it on close. The Undo snackbar is announced and stays until dismissed.
- Errors are announced and shown as text, not by colour alone.

### Targets and contrast
- Targets are at least 48 high (NFR-05). Contrast figures are in DESIGN-SYSTEM.md.

## Platform differences

Only what the operating system owns differs.

| Item | Android | iOS |
|---|---|---|
| Status bar | System | System |
| Back | System back gesture or button, plus the arrow | Edge swipe, plus the arrow |
| Keyboard for text fields | System | System |
| Date and time pickers | System (Material) | System (wheel or compact). The picker image is illustrative only |
| Notification permission | System prompt where the OS version requires it | System prompt |
| Notifications and actions | System style; actions shown on the notification | System style; actions appear when the notification is expanded |
| Phone settings shortcut | App notification settings | App settings |
| Feedback email | Email app chooser | Mail composer or default mail app |
| Screen reader and text size | TalkBack, font scale | VoiceOver, Dynamic Type |

Checked against Material and Human Interface Guidelines conventions from general knowledge only; their pages were not re-read for this draft. Choices that depart from a platform's usual control, kept so both match: the in-app keypad, the Undo snackbar on iOS (required by DEL-01), tick boxes instead of switches, and the two-row tab bar at large sizes.

Platform limits that may affect the design are **Unverified**: exact alarm and battery settings on Android (may need an extra setup step), and a limit on pending local notifications on iOS.

## Traceability

| Requirement | Where it appears |
|---|---|
| REL-01 to REL-07 | No UI: repository, distribution, signing and build release tasks. About names the Apache-2.0 licence |
| SET-01 | setup-* screens, one question each |
| SET-02 | setup-test-reminder-sent; test notification in notifications-full |
| SET-03 | Language choice; all screens in both languages. Drafts drawn for four screens |
| SET-04 | No screen needed a network or account; no sign-in exists |
| SET-05 | No UI: storage encryption |
| SET-06 | home-* |
| SET-07, SET-07a | setup-notice-default, about-default |
| SET-08 | setup-done-default, about-default, privacy notice |
| SET-09 | settings-default, feedback-warning-default, the warning in the email draft (no screen: draft text not written) and on GitHub Issues (outside the app) |
| SET-11 | No UI: backup exclusion. A path that cannot be excluded is reported before release |
| SET-12 | privacy-notice-placeholder, linked from setup, Settings and About |
| SET-13 | setup-notification-permission-default ("Not now"), home-notifications-off |
| SET-14 | No UI: no tracking; stated in the privacy notice |
| SET-15 | setup-language, then setup-notice with "I agree", then the rest |
| SET-16 | No UI: no ads, price or age screen |
| MED-01 | add-medicine, add-medicine-chosen-days, add-medicine-time-picker, edit-medicine, medicines-list |
| MED-02 | notifications-full ("not logged yet", 30 minutes) |
| MED-03 | Grouped card and notification; home-due-two-times; dose-log-partial |
| MED-04 | dose-log-partial, home-partial, notification actions, edit-dose |
| MED-05 | setup-readings, settings-readings, reading reminder notification |
| MED-05a | setup-reading-times, settings-readings |
| MED-06 | settings-default tick row, notifications-hidden-details |
| MED-07 | "Not logged yet today" notification |
| REC-01 | add-reading-choose and the four entry screens |
| REC-02 | Reading notification opens the entry screen with its keypad |
| REC-03 | add-reading-bp |
| REC-04 | add-reading-bp-confirm (limits not decided) |
| REC-05 | add-reading-glucose |
| REC-06 | Note and four tags on entry and edit screens |
| REC-07 | history-default, summary-week |
| REC-08 | "Change" on entry, edit-reading, edit-dose |
| APT-01 | add-appointment, edit-appointment, appointments-list |
| APT-02 | Two appointment notifications |
| APT-03 | appointment-follow-up, list status |
| APT-04 | summary-month |
| SUM-01 | summary-week (day rows below the chart, scrolling) |
| SUM-02 | summary-month |
| SUM-03, SUM-03a | Dose counts on summaries; edit-dose replaces "not recorded" |
| SUM-03b | No UI: midnight rule. Readings "not recorded" counts are **not drawn** (see gaps) |
| SUM-03c | No separate UI: past doses of a hidden medicine stay in counts |
| SUM-04 | Average, highest, lowest, count on summaries. Pulse and weight cards follow the same pattern, not drawn |
| SUM-05 | Neutral chart colours, no judging text |
| SUM-06 | Notes and tags in day rows and history |
| DAT-01 | No UI: nothing is removed by age |
| DAT-02 | No UI: change records, no history screen |
| DEL-01, DEL-02 | medicines-deleted-undo, history-deleted-undo |
| DEL-03 | Undo button; no Recently deleted screen |
| DEL-04, DEL-04a | No separate UI: erase when the snackbar closes or at next launch |
| DEL-05, DEL-07 | delete-all-confirm, then setup-language |
| DEL-06 | History keeps past doses with the medicine name |
| DEL-08 | No UI: hidden items send nothing and leave summaries |
| DEL-09, DEL-10 | Snackbar rules above |
| NFR-01, NFR-06 | No UI: reminder reliability, tested on phones |
| NFR-02 | This design; platform table |
| NFR-03, NFR-04, NFR-05 | Accessibility section; large-text mockups |
| NFR-07 | BP notification opens straight to entry with keypad and Save on one screen |

## PRD gaps (not filled here)

1. Input-error limits (OI-9).
2. Privacy notice text, and the feedback address and email draft text (OI-35).
3. "Taken" on a grouped notification: all medicines or one? Drawn as "All taken" (Proposed).
4. How snooze interacts with the fixed 30-minute repeat.
5. When a dose can be logged early, and whether a logged dose can be cleared.
6. How blood pressure auto-advance handles two- and three-digit values.
7. How "not recorded" is shown for readings on summaries (SUM-03).
8. Appointment added less than 1 day or 3 hours ahead.
9. Changing language or name after setup (drawn in Settings, Proposed).
10. What the app does if its encrypted data cannot be opened. No screen is drawn.
11. Whether a name or at least one reading is required in setup.
12. Time zone changes.

## Proposed items (need a yes or no)

Tabs and their labels; greeting; "Take all"; "Skip or snooze"; dose log "Change"; in-app keypad; step counter in setup; "I can see it" after the test reminder; "Not now" on the permission screen; all records screen and its filters; choose-reading list; home empty, later, all-done and loading states; save error dialog; "Keep my data" as the main button on delete all; 12-hour display following the phone; week starting Monday; the error colour.
