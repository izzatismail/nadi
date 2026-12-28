# Nadi: Product Requirements

Version 0.5. Status: **Approved** (2026-12-28). One document for Android and iOS.
Source: [project brief](../00-overview/PROJECT-BRIEF.md) and later product owner decisions. Where they differ, this PRD applies (section 10).

## How to read

| Label | Meaning |
|---|---|
| Approved | Decided by the product owner |
| Inferred | Follows from an approved decision or brief item, but its application here is the author's reading |
| Proposed | A suggestion; not a requirement unless accepted |
| Unverified | A rule, legal point or platform behaviour not confirmed |

Nothing is built or tested yet. `OI-n` points to an open item (section 9).

## 1. Overview

Nadi ("pulse" in Malay) is an offline-first app for Android and iOS to track medicine times, blood pressure (BP), blood glucose and other readings, and to remember appointments. It records, reminds and summarises. It does not interpret readings or give advice. The top priority is convenience and speed, especially for elderly users.

**Phase 1 is the only planned work.** It is a patient app on one phone, released as open source. Phases 2 (accounts and caregiver) and 3 (camera scan) are backlog (section 8).

## 2. Goals, users and non-goals

Goals (Approved):
- An elderly person can set up and record with little effort.
- Reminders work offline, without an account.
- Reviews and feedback on Phase 1 are gathered before investing further.

Phase 1 review (Approved): 4 weeks after family testers first install, note how many are still logging and what feedback was received, without tracking tools (they are asked directly: Inferred). Bar for restarting the backlog (Approved): at least half of family testers still logging in week 4.

Users: elderly parents and close family first, on both Android and iPhone. Other invited testers follow only after the privacy and regulatory checks (section 9). The only mode in Phase 1 is Patient; there is no account, backup or caregiver.

Non-goals:
- Interpreting readings, high or low alerts, out-of-range highlighting, suggesting conditions or medicine changes, predicting risk.
- A release on the Play Store or App Store.
- Bluetooth device sync, lab and clinic readings, photo or PDF uploads.

## 3. User stories

| ID | As a patient, I want to... so that... |
|---|---|
| US-01 | set up quickly without an account, so I can start at once |
| US-02 | be reminded to take medicines and readings, so I do not forget |
| US-03 | enter a reading in a few taps, with a note or tag, so logging is easy |
| US-04 | be reminded of appointments, so I attend prepared |
| US-05 | see weekly and monthly summaries, so I can show my doctor |
| US-06 | correct or delete a mistake, and undo a delete, so an accidental tap costs nothing |

US-07 to US-10 are backlog.

## 4. Phase 1 requirements and acceptance criteria

All apply to both platforms. Test with sample data only.

### Release

| ID | Criterion | Basis |
|---|---|---|
| REL-01 | The source is in a public GitHub repository under the Apache-2.0 licence. | Approved |
| REL-02 | The public repository holds source only; no APK is published there. Family testers get the Android APK directly or through Firebase App Distribution. That service's cost and terms are Unverified, and no Firebase SDK in the app is assumed. | Approved |
| REL-03 | iPhone family testers receive the app through internal TestFlight, under a personal Apple Developer account. Each tester holds an App Store Connect role (section 7). | Approved |
| REL-04 | The repository holds no real health data, secrets or signing keys. | Approved (project rules) |
| REL-05 | Each new APK installs over the previous one without losing data. | Approved |
| REL-06 | Every distributed APK is signed with the same release key. The key and its passwords are kept outside the repository, with one backup copy in a separate place held by the product owner. A lost key means testers must uninstall to update, which loses their records. | Approved |
| REL-07 | A new TestFlight build is uploaded at least 14 days before the current one expires. | Approved |

### Setup and general

| ID | Criterion | Basis |
|---|---|---|
| SET-01 | Setup asks one question per screen: language; name; medicines (can skip) with times; readings to track; whether to hide medicine names and other health details in notifications (MED-06); notification permission. No account or caregiver question. Target: about 2 minutes, not counting the privacy notice. | Approved (no caregiver question and timing scope: Inferred) |
| SET-02 | After notification permission is allowed, setup sends a test reminder that appears on the phone. | Approved |
| SET-03 | Every screen and notification is available in English and Bahasa Malaysia. | Approved |
| SET-04 | Setup, tracking, reminders and summaries work with no network and no account. | Approved |
| SET-05 | Records on the phone are stored encrypted. Test: app data files copied from a test device show no readable sample names, medicines, readings or notes. | Approved |
| SET-06 | The home screen shows only what is due today, with large buttons and text. | Approved |
| SET-07 | The app shows a "not medical advice" notice. | Approved |
| SET-07a | The notice reads: "Nadi is not a medical device and does not diagnose, treat, cure, or prevent any medical condition. Always consult a doctor or pharmacist before making medical decisions." It appears at first launch and in About, in both languages. | Approved |
| SET-08 | The app states that records are not backed up, so a lost or replaced phone, or uninstalling, loses them. | Approved |
| SET-09 | A "Send feedback" button opens an email to a dedicated project address. The app and the email draft warn not to include health details or readings. GitHub Issues is also a feedback channel and carries the same warning. | Approved |
| SET-11 | Health data is excluded from cloud backup and phone-to-phone transfer. Test on both platforms: after restoring a cloud backup or transferring to another phone, no sample health data appears. A platform path that cannot be excluded is reported before release. | Approved |
| SET-12 | A privacy notice in English and Bahasa Malaysia is readable in the app without a network. It covers: data kept on the phone, encryption, no backup, deletion, what a feedback email reveals, that GitHub Issues are public, and no tracking. | Approved |
| SET-13 | If notifications are refused or later switched off, setup still completes, and the home screen states that reminders will not appear and offers a button to the phone's settings. | Approved |
| SET-14 | No tracking or analytics tools are included. | Approved |
| SET-15 | First launch runs in this order: language; the medical notice (SET-07a) and privacy notice with an "I agree" button; then the rest of setup. No health data can be entered before the user agrees. | Approved (blocking entry and order: Inferred) |
| SET-16 | The app is free, has no ads and is intended for adults. | Approved (no age check: Inferred) |

### Medicines and reminders

| ID | Criterion | Basis |
|---|---|---|
| MED-01 | The patient can add, edit and delete medicines. A medicine has a name, dose text and meal relation, repeats daily or on chosen weekdays, and is timed as Morning, Afternoon or Night, with default clock times of 08:00, 14:00 and 20:00, each editable. The meal relation is before meal, after meal or any time. | Approved |
| MED-01a | Changing a time on a medicine applies to that medicine only, and changing a reading's time applies to that reading only. New medicines start with the default times. | Approved |
| MED-01b | A new or changed schedule applies from the next scheduled time still ahead. If a dose or reading is not logged and its new time has already passed today, today's keeps its old time and the change starts on the next scheduled day. Past days are not recalculated. | Approved |
| MED-01c | A medicine needs a name, at least one time of day and, if it repeats on chosen weekdays, at least one day. Dose text is optional. | Approved |
| MED-02 | A reminder appears at the scheduled time and again 30 minutes later if the item is not logged. The delay is fixed. No reminder is sent for an item already logged. A dose already logged stays logged if its time is changed, and no second reminder is sent for it that day. | Approved |
| MED-03 | Medicines due at the same time produce one grouped reminder. | Approved |
| MED-04 | A dose can be marked taken, skipped or snoozed for 10 minutes. "Taken" can be marked from the notification only when the notification names every medicine it would log, and it logs only doses not already logged. When details are hidden (MED-06), or not every medicine is named, there is no "Taken" button. Tapping a medicine reminder opens the dose log. Skipped counts as logged. | Approved |
| MED-04a | After doses are marked taken or skipped in the app, Undo is offered in place, on the dose card or row, for 10 seconds; with a screen reader on, until the user leaves the screen. It reverses only the doses logged by that action. Later, a logged dose can be changed to taken, skipped or "Not taken yet" (shown as "Not recorded" for a past day). Undo and "Not taken yet" return the dose to not logged: only reminder times still ahead are sent (MED-02), and SUM-03 applies. These are changes, not deletions: DAT-02 applies, and the delete snackbar and erase rules (DEL-01 to DEL-10) do not. | Approved |
| MED-04b | A dose is due from its time until logged, up to midnight or 2 hours after its time, whichever is later. It can be logged earlier on the same day only from the dose log; due cards and notifications never log a future dose. | Approved |
| MED-05 | The patient chooses readings to track and is reminded of them in the same way. Reading reminders repeat after 30 minutes and can be snoozed for 10 minutes. A reading cannot be marked skipped. | Approved |
| MED-05a | Each tracked reading has one or more times, daily or on chosen weekdays, editable. Default times are the same as for medicines. | Approved |
| MED-06 | A setting, also asked once during setup, hides medicine names and other health details, including appointment details, in notifications, so the lock screen shows only a general reminder. Details stay hidden until the user chooses to show them, including when the question is skipped. | Approved |
| MED-07 | At 9 pm phone time, a local reminder appears if a tracked BP or glucose reading that is due that day, and whose scheduled time has passed, is not logged. It goes to the patient and works offline. | Approved (only tracked and due readings, and only those whose time has passed: Inferred) |

### Records

| ID | Criterion | Basis |
|---|---|---|
| REC-01 | BP (mmHg), glucose (mmol/L), pulse (beats per minute) and weight (kg) can be entered manually. | Approved |
| REC-02 | Tapping a reading reminder opens the number pad for that reading. | Approved |
| REC-03 | In BP entry the cursor moves from systolic to diastolic to pulse without extra taps. Pulse is optional. | Approved |
| REC-04 | A value outside the input-error limits prompts "Is this right?"; the user can confirm or correct it. The limits are wide, catch typing errors only and make no health judgement. They are listed and approved before build (OI-9). | Approved (limit values: not decided) |
| REC-05 | A glucose reading is tagged fasting, before meal or after meal. | Approved |
| REC-06 | Every record takes an optional note and these one-tap tags: Dizzy, Headache, Just exercised, Ran out of medicine. There are no custom tags. | Approved |
| REC-07 | Notes and tags appear beside readings in history and trends. | Approved |
| REC-08 | Records can be edited and back-dated. An edited or late entry counts at the date and time the user sets, in history and summaries. | Approved |

### Appointments

| ID | Criterion | Basis |
|---|---|---|
| APT-01 | The patient can add an appointment with date, time, clinic or hospital, doctor and note. | Approved |
| APT-02 | Reminders fire 1 day and 3 hours before, with no network. A reminder whose time has already passed is not sent. An appointment with a date but no time gets one reminder, at 9:00 am the day before. | Approved |
| APT-03 | Afterwards it can be marked attended or missed, and the next appointment date recorded. | Approved |
| APT-04 | The monthly summary lists that month's appointments. | Approved (listing as the form of the link: Inferred) |

### Summaries

| ID | Criterion | Basis |
|---|---|---|
| SUM-01 | A weekly view shows the week day by day. | Approved |
| SUM-02 | A monthly view shows a calendar of logging days, charts and averages. | Approved |
| SUM-03 | Summaries show doses taken, skipped and not recorded. A dose is not recorded if it is neither taken nor skipped 2 hours after its time; a BP or glucose reading, if not logged by the end of the day. Only doses and readings that were scheduled under MED-01b are counted. | Approved |
| SUM-03a | A later log or back-dated entry replaces "not recorded". | Inferred |
| SUM-03b | The end of the day is midnight, phone time: a reading counts as "not recorded" only after it. Pulse and weight follow the same "not recorded" rule as BP and glucose. | Inferred |
| SUM-03c | Past doses of a medicine that is hidden while Undo is available stay in summaries. | Inferred |
| SUM-04 | For each reading type: average, highest, lowest and count. | Approved |
| SUM-05 | Charts use no "good" or "bad" colours; no text judges a value or trend (including "improving" or "worsening"). | Approved |
| SUM-06 | Summaries show notes and tags by date and work offline. | Approved |

### Data, deletion and undo

| ID | Criterion | Basis |
|---|---|---|
| DAT-01 | Data stays on the phone until the user deletes it; the app removes nothing by age. | Approved |
| DAT-02 | Changes to records, medicines and appointments are recorded. There is no history screen. Erasing an item also erases its change history. | Approved (erasing history: Inferred) |
| DEL-01 | Deleting a record, medicine or appointment hides it at once and shows a snackbar with Undo, a custom component that looks the same on Android and iOS. | Approved |
| DEL-02 | The snackbar stays 10 seconds. With a screen reader on, it stays until dismissed or the user leaves the screen. | Approved |
| DEL-03 | Undo restores the item and its reminders. There is no "Recently deleted" screen. | Approved |
| DEL-04 | When the Undo snackbar closes, the deleted item is permanently erased from the phone. For a medicine, this covers the medicine, its schedule and future reminders; past dose records, showing the medicine name, are kept (see DEL-06). | Approved (erase point for medicines and appointments, and the name on past doses: Inferred) |
| DEL-04a | If the app is closed while the snackbar is showing, the item is erased no later than the next launch. | Approved |
| DEL-05 | "Delete all data" in the app, after a confirm step, erases all user data at once, with no Undo. | Approved |
| DEL-06 | Deleting a medicine does not erase its past doses. | Approved |
| DEL-07 | After "Delete all data", no reminder fires and the app returns to first launch. | Inferred |
| DEL-08 | While an item is hidden and Undo is available, it sends no reminders and is left out of summaries, except that past doses of a hidden medicine stay (SUM-03c). | Inferred |
| DEL-09 | Deleting another item while the snackbar shows erases the first item and shows Undo for the new one. | Approved |
| DEL-10 | Without a screen reader, moving to another screen leaves the snackbar and Undo available for the rest of the 10 seconds. | Approved |

## 5. Non-functional needs

| ID | Criterion | Basis |
|---|---|---|
| NFR-01 | Reminders fire with the app closed and after a phone restart. | Inferred |
| NFR-02 | Android and iOS are native, with matching screens, flows and wording. | Approved |
| NFR-03 | All screens support a screen reader and large text. | Approved |
| NFR-04 | At the largest system text size, no text or button is cut off or unreachable on any screen. | Approved |
| NFR-05 | Touch targets are at least 48 dp (Android) and 44 pt (iOS). | Approved |
| NFR-06 | On each family tester's phone model, a reminder appears within 5 minutes of its time, with the app closed, idle overnight and after a restart. | Approved |
| NFR-07 | From a reading reminder, a BP entry is saved in 15 seconds or less by a user who has done it before. | Approved |

Android battery restrictions may affect reminders (Unverified). Minimum OS versions are chosen in the architecture plan.

## 6. Privacy and medical boundary

- Health data is sensitive and stays on the phone. A feedback email reveals the sender's address and whatever they write.
- Whether and how Malaysia's PDPA applies is **Unverified**.
- Phase 1 has no export. PDF, the only planned export format, is considered after Phase 1 feedback (Approved).
- In scope: recording, user-set reminders, charts and summaries. Check with a regulator before any out-of-range highlighting or high or low alerts. Never: suggesting conditions, recommending medicine changes, predicting risk.
- The disclaimer does not decide regulatory classification, which is unconfirmed (OI-32).
- If Firebase App Distribution is used, testers' details are likely handled by that service (Unverified).

## 7. iPhone distribution

The route is internal TestFlight (Approved). Read at Apple's pages on 2026-12-27:
- Internal testers (up to 100) must hold an App Store Connect role. The pages read do not say their builds need review (Unverified).
- External testers need TestFlight review, and TestFlight builds "should be intended for public distribution" (App Review guideline 2.2). External testing is not planned.
- Builds last 90 days (from a page summary; Unverified), so new builds must be uploaded regularly.

Each tester is given the most limited role that allows internal testing (Approved).

## 8. Backlog (not planned)

These are not acceptance criteria. IDs are reserved.

### Phase 2: accounts, backup, caregiver, push

Summary of earlier approved direction:
- Optional account with a 6-digit emailed code; verified email before anything is stored on a server; backup and sync; explicit patient consent, with no proxy consent (ACC-01 to ACC-07, US-07).
- One caregiver per patient, many patients per caregiver; linking by QR or invite code; remote management of medicines, reminders and appointments; caregiver-created accounts; the patient can remove the caregiver (CG-01 to CG-09, SET-10, APT-05, SUM-07, US-08, US-09).
- Push "Missed" alert to the caregiver after 2 hours for medicines; 9 pm alert to patient and caregiver for BP and glucose; "No update" when the patient's phone has not synced (ALR-01 to ALR-05).

Settle before restarting (suggested points are **Proposed**):
- A caregiver's draft patient record stays on the caregiver's phone until the patient consents.
- A caregiver-issued QR cannot be used to consent as the patient or to regain removed access.
- A sign-in QR lasts about 10 minutes; an invite lasts up to 24 hours and the patient confirms it.
- The email step when removing a caregiver can be skipped; define exactly when access ends.
- Sign-in code expiry, attempt limit and resend limit.
- No health details in push messages; a setting to hide details.
- Also: PDPA duties (notice, consent and withdrawal, access, correction, portability, breach notice); immediate account deletion option; a security review gate; hosting, email and push costs; who publishes, if a store release is reconsidered.

### Phase 3: camera scan

Read values from a photo of a monitor screen, not tied to one model, with the user confirming and able to edit every value, behind an internal feature flag (SCN-01 to SCN-03, US-10). Earlier approved test: at least 9 of 10 photos of an Omron HEM-7180-AP (EZ LITE) read fully correctly. Glucometer scanning is untested and stays hidden. Settle before restarting: how the BP and glucose flags are separated, whether other monitors are tested, and whether photos are discarded.

### Other

PDF export; Chinese and Tamil; SpO2; temperature; refill alerts; custom date range; adjustable reminder delays; change history screen; multiple caregivers; medicine label photo to pre-fill a form; Bluetooth sync; lab and clinic readings; high or low alerts (regulatory check first).

## 9. Open items (Phase 1)

### Before build

| ID | Question | Decision or suggestion |
|---|---|---|
| OI-9 | Input-error limits for systolic, diastolic, pulse, glucose and weight | Approved: the product owner approves one table of limits before build. A check by a doctor or pharmacist is an optional suggestion. No limits are set in this version |

### Release prerequisites

Actions are Approved unless marked.

| ID | Prerequisite | Action | When |
|---|---|---|---|
| OI-32 | Whether Nadi is a medical device under Malaysian rules is unconfirmed | Send the Medical Device Authority (MDA) a query | Before testers beyond family |
| OI-33 | "Nadi" name clearance is not done; an existing app, Nadi Tarangini, uses the word | Search app stores, MyIPO and domains | Before wider promotion |
| OI-34 | Effect of Android developer verification on installing the APK (Unverified) | Check Google's current rules | Before the first Android release |
| OI-35 | No feedback address yet | Set up a dedicated project address | Before the first release |
| OI-37 | Apple Developer Program (paid yearly) | Enrol | Before the first iPhone build (Inferred) |

## 10. Differences from the brief

| Brief | This PRD |
|---|---|
| One proof of concept with both modes | Phase 1 patient only; the rest is backlog |
| Missed-day alert | Removed; a 9 pm reminder to the patient covers unlogged BP or glucose |
| Phone number and one-time code | Email code (backlog) |
| Four languages | English and Bahasa Malaysia |
| Doses "taken, missed, not recorded" | "Taken, skipped, not recorded" |
| Delays adjustable | Fixed |
| PDF export | After Phase 1 feedback |
| Not covered | Open-source release with no public APK, undo and erase, backup exclusion, feedback channels, no tracking, rules for schedule changes, due times, dose corrections and notification details (0.5) |

## Main risks

- Reminders may not fire reliably on some Android phones. Prototype early.
- With no backup, a lost or replaced phone loses the history.
- An iPhone build that expires would stop the app from opening, and its reminders may stop.
- Elderly users may deny or switch off notifications.
- Installing an APK outside a store may be hard for elderly users and may need family help.
- A lost Android signing key would force a reinstall and lose records.
