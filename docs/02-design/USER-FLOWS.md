# Nadi: User Flows

Status: **Proposed**. Based on PRD v0.4. Same flows on Android and iOS. Screen details: [DESIGN.md](DESIGN.md).

## 1. First launch (US-01, SET-01, SET-15)

```
Language -> Medical and privacy notice --[I agree]--> Name -> Medicines (add or skip)
  -> Readings to track -> Times for each reading -> Notification permission
       allowed: test reminder -> "You are all set" (no backup) -> Today
       refused or "Not now": "You are all set" -> Today with reminders-off card
```
No health data can be entered before "I agree".

## 2. Medicine reminder (US-02, MED-02 to MED-04)

```
Reminder at its time (one per time)
  "All taken"      -> logged, no repeat
  "Snooze 10 min"  -> reminds again in 10 minutes
  tap              -> Dose log: Taken / Skip per medicine, Snooze
  nothing          -> repeats after 30 minutes
                      2 hours after the time: counted "not recorded" until logged
From Today: "Take all", or "Choose one by one" -> Dose log
```

## 3. Reading (US-03, REC-02, REC-03)

```
Reading reminder, or "Enter reading" on Today -> entry screen with keypad
"+ Add a reading" -> choose type -> entry screen
  BP: upper -> lower -> pulse; glucose: fasting / before meal / after meal
  optional tags and note -> Save
      outside input limits -> "Is this right?" -> Change it | Yes, save it
      save fails          -> "Could not save" -> Try again | Cancel
9 pm: due BP or glucose not logged -> "Not logged yet today"
```

## 4. Medicines (MED-01)

```
Medicines tab -> Add medicine: name, dose, meals, repeat (days), periods and times -> Save
  tap a time  -> time picker -> time set and period ticked
  tap the row -> tick or untick
  missing name -> error under the field
Medicines tab -> a medicine -> Edit -> Save changes | Delete (flow 7)
```

## 5. Appointments (US-04, APT-01 to APT-04)

```
Visits -> Add appointment -> Save -> reminders 1 day and 3 hours before
Visits -> past appointment -> Attended | Missed, next date (optional) -> Save
```

## 6. Summaries and history (US-05, US-06)

```
Summary: Week <-> Month, previous and next period
  -> All records -> filter -> a reading: Edit reading | a dose: Edit dose
```

## 7. Delete and undo (US-06, DEL-01 to DEL-10)

```
Delete -> item hidden at once, snackbar with Undo (10 s; with a screen reader, until dismissed or leaving)
  Undo                -> item and reminders restored
  closes              -> erased for good
  another delete      -> first one erased, Undo offered for the new one
  app closed meanwhile -> erased by the next launch
```

## 8. Settings

```
Today -> Settings: language, name, readings and times, hide notification details,
         privacy notice, About, Send feedback, Delete all data
Send feedback   -> warning (no health details) -> email draft
Delete all data -> confirm -> everything erased, no Undo -> first launch
```
