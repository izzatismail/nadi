# Nadi: User Flows

Status: **Approved** (2026-12-28, APR-043). Based on PRD v0.5. Same flows on Android and iOS. Screen details, and what is not yet approved: [DESIGN.md](DESIGN.md).

## 1. First launch (US-01, SET-01, SET-15)

```
Language -> Medical and privacy notice --[I agree]--> Name -> Medicines (add or skip)
  -> Readings to track -> Times for each reading
  -> Hide details in notifications?  Hide | Show names | Skip (= hidden)
  -> Notification permission
       allowed: test reminder -> "I can see it" -> "You are all set" (no backup) -> Today
                              -> "I can't see it" -> Open phone settings | Send it again
                                                   | Continue without reminders
       refused or "Not now": "You are all set" -> Today
                             (reminders-off card shown when notifications are off)
```
No health data can be entered before "I agree".

## 2. Medicine reminder (US-02, MED-02 to MED-04, MED-06)

```
Reminder at its time (one per time)
  names every medicine:  "I took all 3" / "I took it" -> logs those not yet logged
  details hidden, or names cut off: no such button
  "Snooze 10 min"  -> reminds again in 10 minutes
  tap              -> Dose log: I took it / I skipped it per medicine, Snooze
  nothing          -> repeats after 30 minutes (names those not logged)
                      2 hours after the time: counted "not recorded" until logged
From Today (due cards): "I took all 3", or "Choose one by one" -> Dose log
From Today (Next / Later rows): Dose log -> log early, same day
Due: from its time until logged, up to midnight or 2 hours after its time, whichever is later
                (a log after midnight belongs to the scheduled day)
Correct a log:  Undo on the card or row, 10 s (screen reader: until leaving the screen);
                reverses only what that action logged
                later: Change (dose log) or Edit dose (history) -> Taken | Skipped | Not taken yet (today) or Not recorded (past day)
```

## 3. Reading (US-03, REC-02, REC-03)

```
Reading reminder, or "Enter reading" on Today -> entry screen with number keyboard
"+ Add a reading" -> choose type -> entry screen
  BP: upper -> lower -> pulse; glucose: fasting / before meal / after meal
  optional tags and note -> Save
      outside input limits -> "Is this right?" -> Change it | Yes, save it
      save fails          -> "Could not save" -> Try again | Cancel (entries kept)
Reminder not acted on -> repeats after 30 minutes
Reading reminder: "Snooze 10 min", no "Skip", also with details hidden
BP: pulse is optional, labelled "(optional)"
9 pm: due BP or glucose not logged -> "Not logged yet today"
```

## 4. Medicines (MED-01)

```
Medicines tab -> Add medicine: name, dose (optional), meals, repeat (days), periods and times -> Save
  tap a time  -> time picker -> time set and period ticked
  tap the row -> tick or untick
  missing name, no time ticked, or no chosen day -> error text, entries kept
Medicines tab -> a medicine -> Edit -> Save changes | Delete (flow 7)
```

After an edit or add:
- A dose already logged stays logged; no second reminder that day. Past records keep the name and dose.
- A dose not yet logged today follows a new time that is still ahead.
- A changed time that has already passed today: today's dose keeps the old time; the change starts on the next scheduled day. Past days are never recalculated.
- A new medicine or time starts at its next time still ahead. Reading times follow the same rules.

## 5. Appointments (US-04, APT-01 to APT-04)

```
Appointments -> Add appointment -> Save -> reminders 1 day and 3 hours before
                 date but no time -> one reminder, 9:00 am the day before
                 a reminder time already passed is not sent
Appointments -> upcoming appointment -> Save changes | Delete (flow 7)
Appointments -> past appointment -> Attended | Missed, next date and time (optional) -> Save
                                 -> Edit this appointment | Delete appointment (flow 7)
```

## 6. Summaries and history (US-05, US-06)

```
Summary: Week <-> Month, previous and next period
  -> All records -> filter -> a reading: Edit reading | a dose: Edit dose
```

## 7. Delete and undo (US-06, DEL-01 to DEL-10)

```
Delete -> item hidden at once, snackbar with Undo
  stays 10 s; with a screen reader, until dismissed or the user leaves the screen (DEL-02)
  another screen, no screen reader -> snackbar stays for the rest of the 10 s (DEL-10)
  Undo                -> item and reminders restored
  closes              -> erased for good
  another delete      -> first one erased, Undo offered for the new one (DEL-09)
  app closed meanwhile -> erased by the next launch
```

Dose Undo (flow 2) is on the dose card. Changing a dose log is not a deletion, so these rules do not apply to it.

## 8. Settings

```
Today -> Settings: language, name, readings and times, hide notification details,
         privacy notice, About, Send feedback, Delete all data
Send feedback   -> warning (no health details) -> email draft
Delete all data -> confirm -> everything erased, no Undo -> first launch
```
