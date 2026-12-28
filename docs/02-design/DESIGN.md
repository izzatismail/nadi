# Nadi: Design

Status: **Proposed**. Not approved. Based on PRD v0.4 (approved). One design for Android and iOS, Phase 1 only.

Related: [USER-FLOWS.md](USER-FLOWS.md), [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md), [mockups](mockups/README.md). Screen names below are the image names without `-teal2-<theme>.png`.

## Principles

- Speed for elderly users: one main action per card, large targets, few steps.
- Record, remind and summarise only. No judgement of a value or trend, and no red or green on data.
- The same screens, wording and layout on both platforms (NFR-02).

## Decisions by the product owner (2026-12-28)

These are design choices. They are not approval of the mockups and they do not change the PRD.

| Decision | Effect |
|---|---|
| Lighter teal `#367C80` | Colour option teal2. The earlier deep teal option was removed. |
| Editable time per medicine | Each medicine has its own Morning, Afternoon and Night times. |
| One home card per time | Medicines at different times get separate cards, also within the same period. |
| Tapping the time on an unticked period also ticks it | The period is selected with the new time. |
| Undo after "Taken" and "Skip", and "Not taken yet" | A wrong log can be taken back. |
| Dose Undo stays on the dose card | The delete snackbar stays free for deletes. DEL-09 is unchanged. |
| "Taken" in a notification only when every medicine is named | No button when details are hidden. |
| Wording "I took all 3" and "I took it" | Logging actions are in the past tense. |
| A logged dose stays logged after a time change | No second reminder that day. |
| Ask once in setup about hiding medicine names | If skipped, details are hidden. |
| The phone's own keyboard for numbers | No in-app keypad. |
| Tab label "Appointments" | It fits at normal text size. |
| Sample names "Aminah" and "Dr. Farah" | Used in mockups only. |
| A time changed to one already passed today, item not logged | Today's item keeps the old time; the change starts on the next scheduled day. Past days are never recalculated. A new medicine or time starts at its next time still ahead. Readings follow the same rule. |
| Dose text | Optional. |
| Dose Undo | 10 seconds; with a screen reader, until the user leaves the screen. Reverses only the doses logged by that action. |
| Due window and early logging | A dose is due from its time until logged, up to midnight or 2 hours after its time, whichever is later. Early logging only from the dose log, same day. |
| Reading reminders | Repeat after 30 minutes, "Snooze 10 min", no "Skip", also when details are hidden. |
| Pulse in blood pressure entry | Optional. |
| Appointment with a date but no time | One reminder at 9:00 am the day before. A reminder time already passed is not sent. |
| Hidden details | Include appointment details, and stay hidden until the user chooses to show them. |
| Hide-details wording (setup and notification screens) | The two new wordings are accepted as drawn. |
| A past day's dose with no log | Edit dose says "Not recorded". Today keeps "Not taken yet". |
| Optional fields | Dose and pulse are labelled "(optional)", like the note. |

The "per medicine" times rule is more specific than MED-01 ("each editable"). Several decisions above, including the eight from the second review, also need PRD wording. Changing the PRD needs approval.

## Navigation

Four tabs: **Today**, **Summary**, **Medicines**, **Appointments**. Settings opens from a button on Today. The tabs are Proposed; the label "Appointments" is decided.

## Screens

| Area | Screens |
|---|---|
| Setup | setup-language-default, setup-notice-default, setup-name-default, setup-medicines-empty, setup-medicines-added, setup-readings-default, setup-reading-times-default, setup-hide-details-default, setup-notification-permission-default, setup-test-reminder-sent, setup-test-reminder-not-seen, setup-done-default |
| Today | home-due, home-due-two-times, home-just-taken, home-partial, home-all-done, home-later, home-empty, home-notifications-off, home-loading, dose-log-partial, dose-log-just-taken |
| Notifications | notifications-full, notifications-hidden-details |
| Medicines | medicines-list, medicines-empty, medicines-deleted-undo, add-medicine, add-medicine-error, add-medicine-error-schedule, add-medicine-chosen-days, add-medicine-time-picker, edit-medicine-default |
| Readings | add-reading-choose, add-reading-bp, add-reading-bp-confirm, add-reading-glucose-filled, add-reading-pulse-filled, add-reading-weight-filled, error-save-failed |
| History | history-default, history-empty, history-deleted-undo, edit-reading-default, edit-dose-default |
| Summary | summary-week, summary-month-data, summary-empty |
| Appointments | appointments-list, appointments-empty, add-appointment-filled, edit-appointment-default, appointment-follow-up-default |
| Settings | settings-default, settings-readings-default, about-default, privacy-notice-placeholder, feedback-warning-default, delete-all-confirm |

Dark theme is drawn for home-due, home-notifications-off, add-reading-glucose, summary-month and settings. Large text (200%) with draft Bahasa Malaysia is drawn for home-due, setup-notice, add-medicine and add-reading-bp (whole screen, and with the keyboard open).

## Behaviour

### Today
- One card per reminder time, titled by period ("Morning medicines") with the time. Due cards, for medicines and readings, have a teal border.
- Due items first, then completed items, then later items. Only today is shown (SET-06).
- "I took all 3" logs every medicine on the card. A card with one medicine says "I took it". "Choose one by one" or "Skip or snooze" opens the dose log.
- Completed rows have a chevron. A dose row opens its dose log; a reading row opens Edit reading.
- When a medicine time and a reading time match before they are due, each has its own "Next" or "Later" row.
- With notifications off, a card at the top says reminders will not appear and opens the phone's settings.

### When something is due
- A dose is due from its time until it is logged, up to midnight or 2 hours after its time, whichever is later. A log made after midnight belongs to the scheduled day. No board shows a dose still due after midnight.
- Proposed: a reading is due from its time until it is logged, up to midnight.
- Only due items get a card with a logging button. Before its time, an item is a "Next:" or "Later:" row on a tinted surface.
- A dose can be logged early only from the dose log opened from such a row, on the same day. Due cards and notifications never log a future dose.
- A reading can be entered at any time.

### Correcting a dose
- After "I took it", "I took all" or "I skipped it", Undo appears in place on the dose card (home-just-taken) or on the dose row in the dose log (dose-log-just-taken).
- Undo stays 10 seconds; with a screen reader on, until the user leaves the screen. It reverses only the doses logged by that action. Each new log gets its own Undo. After that, the card moves to "Done today".
- Later, "Change" in the dose log, or Edit dose in history, offers Taken, Skipped and a third choice that removes the log: **Not taken yet** for today's dose, **Not recorded** for a past day's dose.
- Undo, "Not taken yet" and "Not recorded" are changes, not deletions. The delete snackbar and erase rules (DEL-01 to DEL-10) do not apply to them.
- Proposed: after Undo or removing a log, reminder times still ahead fire as usual (MED-02), times already passed are not sent again, and without a new log the dose is counted "not recorded" 2 hours after its time (SUM-03).

### Editing and adding medicines and reading times
- A dose already logged stays logged when its time changes, and no second reminder is sent for it that day.
- Past records keep the medicine name and dose as they were when logged. Past days are never recalculated.
- A dose not logged today follows a new time that is still ahead.
- If the new time has already passed today and the dose is not logged, today's dose keeps the old time and the change starts on the next scheduled day.
- A new medicine or a new time starts at its next time still ahead.
- Reading reminder times follow the same rules.

### Form checks
- Dose text is optional. Pulse is optional in blood pressure entry. Their labels say so: "Dose (optional)" and "Pulse (optional)", like "Note (optional)".
- Proposed: a medicine needs a name, at least one ticked time of day, and, with "Chosen days", at least one day. Errors are shown as text under the field or group, and the form keeps what was entered.

### Main button on forms
- At normal text size the main button stays fixed at the bottom of the screen, and the form scrolls behind it. With the keyboard open, the button sits directly above the keyboard.
- At large text sizes the button scrolls with the form.
- On iOS, the number pad has a "Done" button above it that closes it. It belongs to the keyboard, so the main button sits above it.
- Other buttons, such as "Delete medicine", are the last item of the scrolling form.
- Boards taller than 844 show the whole scrolling form with the fixed bar at the end.

### Setup
- Hiding details is asked once, before the notification permission (Step 4 of 5). "Skip" hides details. Details stay hidden until the user chooses to show them, in this step or in Settings.
- After the test reminder, "I can't see it" opens a screen with what to check, the phone's settings, "Send it again" and "Continue without reminders" (Proposed).

### Notifications
- A notification has "I took all 3" or "I took it" only when it names every medicine that the button would log. It logs only doses not already logged, and the 30-minute repeat names them again.
- With details hidden, or when not every medicine can be named in the space the system gives, there is no such button. Tapping opens the dose log (truncation rule Proposed).
- Reading reminders repeat after 30 minutes like medicine reminders (MED-05). They offer "Snooze 10 min" and no "Skip", also when details are hidden.
- Hidden details cover medicine names, readings and appointment details.
- With details hidden, a dose reminder keeps "Snooze 10 min" (Proposed).

### Reading entry
- The phone's own number keyboard, with a decimal key for glucose and weight. It opens with the screen (REC-02). The keyboard in the mockups is an illustration.
- Blood pressure moves from upper to lower to pulse by itself (REC-03). Proposed: it moves on when the number cannot take another digit within the input limits (OI-9). Tapping a field always moves there. Pulse can be left empty.
- The "Is this right?" dialog shows only the entered values. No limits are set or shown (OI-9). The "828" on add-reading-bp-confirm is an example of a typing error, not a limit.
- If saving fails, the values, tags and note stay on the screen behind the dialog.
- Date and time are filled with now and can be changed (REC-08).

### Appointments
- After a visit, neither "Attended" nor "Missed" is selected. The next appointment has a date and an optional time. A past appointment can be edited or deleted.
- An appointment with a date but no time gets one reminder, at 9:00 am the day before. A reminder time already passed is not sent.
- Proposed: saving with neither selected keeps "Not marked".

### Delete and undo
- A deleted item disappears at once. The snackbar with Undo stays 10 seconds (DEL-02). With a screen reader on, it stays until dismissed or the user leaves the screen.
- Without a screen reader, moving to another screen keeps the snackbar and Undo for the rest of the 10 seconds (DEL-10).
- A new delete replaces it (DEL-09).

### Summaries
- The week view has one row for each of the 7 days, newest first.
- Week starts on Monday (Proposed). Charts use one teal and one grey series, with different point shapes. Gridlines are at even steps (50, 100, 150). Missing days are gaps, not zeros.
- Blood pressure shows "Not recorded" as a number of days (SUM-03). The same applies to other tracked readings (SUM-03b); only the blood pressure card is drawn with it.
- "Highest" and "lowest" blood pressure are taken separately for upper and lower values (Proposed).
- Week and month both have "All records". Month lists that month's appointments (APT-04).

## Wording

- SET-07a is used exactly in English.
- The privacy notice is **placeholder text**, marked "[Placeholder]". It must be written before build.
- The two new hide-details wordings, "Not recorded" for a past day and the "(optional)" labels are accepted.
- All other wording is Proposed. All Bahasa Malaysia text is a **draft** and needs review by a fluent speaker, including the medical notice and the tag "Pening".

## Accessibility

### Large text (NFR-04)
- All text follows the system size. Nothing is truncated.
- Side-by-side items stack: chips, reading fields, the tick and time button, buttons beside text.
- Buttons grow in height and wrap. Screens scroll. The main button of a form scrolls with the form.
- In reading entry the keyboard stays at the bottom and the focused field scrolls to sit directly above it. Save is reached by scrolling or by closing the keyboard.
- The tab bar becomes two rows of two. This is a custom bar on both platforms.
- Drawn at 200% only. Larger iOS accessibility sizes are not drawn and must be tested.

### Screen reader (NFR-03)
- Reading order follows the visual order. Each card is announced with its title and time.
- Buttons name their object, for example "I took all 3 morning medicines", "Undo, 3 morning medicines taken", "Change Amlodipine".
- A period row has two controls: "Morning, ticked" and "Change morning time, 8:00 AM".
- Icon-only controls have labels: Settings, Back, Previous week, Next week.
- Calendar days say the date and whether it has records. Each chart has a text list of its values.
- Dialogs take focus and return it on close. Undo (snackbar or dose card) is announced. The snackbar stays until dismissed or the user leaves the screen.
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
| Keyboard for numbers | System numeric keyboard | System number or decimal pad, with a "Done" button above it that closes it. It has no "Next" key, so moving on relies on auto-advance or a tap |
| Date and time pickers | System (Material) | System (wheel or compact). The picker image is illustrative only |
| Notification permission | System prompt where the OS version requires it | System prompt |
| Notifications and actions | System style; actions shown on the notification | System style; actions appear when the notification is expanded |
| Phone settings shortcut | App notification settings | App settings |
| Feedback email | Email app chooser | Mail composer or default mail app |
| Screen reader and text size | TalkBack, font scale | VoiceOver, Dynamic Type |

Checked against Material and Human Interface Guidelines conventions from general knowledge only; their pages were not re-read for this draft. Choices that depart from a platform's usual control, kept so both match: the Undo snackbar on iOS (required by DEL-01), tick boxes instead of switches, and the two-row tab bar at large sizes.

Platform limits that may affect the design are **Unverified**: exact alarm and battery settings on Android (may need an extra setup step), a limit on pending local notifications on iOS, how many medicine names a notification shows before it is cut off, and the height of each system keyboard (a taller one leaves less of the form visible above the fixed Save button).

## Traceability

| Requirement | Where it appears |
|---|---|
| REL-01 to REL-07 | No UI: repository, distribution, signing and build release tasks. About names the Apache-2.0 licence |
| SET-01 | setup-* screens, one question each |
| SET-02 | setup-test-reminder-sent, setup-test-reminder-not-seen; test notification in notifications-full |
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
| MED-01 | add-medicine (also error states), add-medicine-chosen-days, add-medicine-time-picker, edit-medicine, medicines-list |
| MED-02 | notifications-full ("not logged yet", 30 minutes) |
| MED-03 | Grouped card and notification; home-due-two-times; dose-log-partial |
| MED-04 | dose-log-partial, dose-log-just-taken, home-just-taken, home-partial, notification actions, edit-dose |
| MED-05 | setup-readings, settings-readings, reading reminder notifications |
| MED-05a | setup-reading-times, settings-readings |
| MED-06 | setup-hide-details, settings-default tick row, notifications-hidden-details |
| MED-07 | "Not logged yet today" notification |
| REC-01 | add-reading-choose and the four entry screens |
| REC-02 | Reading notification opens the entry screen with the number keyboard |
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
| SUM-01 | summary-week (7 day rows below the chart, scrolling) |
| SUM-02 | summary-month |
| SUM-03, SUM-03a | Dose counts and "Not recorded" days on summaries; edit-dose replaces "not recorded" |
| SUM-03b | Midnight rule: no UI |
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
| DEL-09, DEL-10 | Delete and undo rules above |
| NFR-01, NFR-06 | No UI: reminder reliability, tested on phones |
| NFR-02 | This design; platform table |
| NFR-03, NFR-04, NFR-05 | Accessibility section; large-text mockups |
| NFR-07 | BP notification opens straight to entry, with Save above the keyboard at normal text size (to be tested on phones) |

## PRD gaps and open items (settle before build)

1. Input-error limits (OI-9).
2. Privacy notice text, and the feedback address and email draft text (OI-35).
3. Which scheduled reading an entry satisfies, and whether "not recorded" counts days or scheduled readings.
4. The maximum number of names in a notification before the "Taken" button is dropped (test on phones).
5. How "Snooze 10 min" interacts with the fixed 30-minute repeat.
6. Whether the notes and tags of REC-06 apply to edit dose.
7. Changing language or name after setup (drawn in Settings, Proposed).
8. What the app does if its encrypted data cannot be opened. No screen is drawn.
9. Whether a name or at least one reading is required in setup.
10. Time zone changes.

## Proposed items (need a yes or no)

Tabs; greeting; "Choose one by one" and "Skip or snooze"; "I skipped it"; dose log "Change"; how long a reading stays due; reminders after Undo; form checks other than the two optional fields; "I can see it" and "I can't see it" screens; "Not now" on the permission screen; snooze on a hidden dose reminder; no button on a cut-off notification; blood pressure auto-advance; follow-up saved unmarked; all records screen and its filters; choose-reading list; home empty, later, all-done and loading states; save error dialog; "Keep my data" as the main button on delete all; 12-hour display following the phone; week starting Monday; the error colour.
