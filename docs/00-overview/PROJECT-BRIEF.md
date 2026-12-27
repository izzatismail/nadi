# Product Brief: Nadi (Medicine and Health Readings Tracker)

> **Historical brainstorm.** Later decisions replace parts of it: the current work is Phase 1 only, a patient app that keeps data on the phone, released as open source. Accounts, caregiver mode and camera scan are backlog, and the first languages are English and Bahasa Malaysia.

Brainstorm output, 26 to 27 December 2026.

**App name: Nadi** ("pulse" in Malay). **[Confirmed]** Trademark and app store clearance not yet done.

- Known overlap: a pulse wellness app called Nadi Tarangini uses the word.
- Before launch: search the App Store and Play Store (including similar spellings) and MyIPO, and check domain and social handles. Consider advice from a trademark agent. Input for PRDs, designs and system architecture.

**Status labels**
- **[Confirmed]**: decided by the product owner.
- **[Proposed]**: suggested during brainstorming, not yet confirmed. Validate before treating as a requirement.

## 1. Vision

An offline-first native mobile app to track medicine times, blood pressure, blood glucose and other important readings. **[Confirmed]**

- Platforms: **both iOS and Android**, including the POC. **[Confirmed]**

- Primary users: elderly parents and close family members. **[Confirmed]**
- Top priority: convenience and speed, especially for elderly users. **[Confirmed]**
- Two modes: **Patient** and **Caregiver**. **[Confirmed]**

## 2. Accounts and roles

### Patient mode
- Account and login are optional. **[Confirmed]**
- Without an account: tracking and reminders work, data stays on the device. **[Confirmed]**
- With an account: data syncs to a cloud database, and records can be shared with a caregiver. **[Confirmed]**
- Records saved before sign-up carry over to the account. **[Confirmed]**

### Caregiver mode
- Account is required. **[Confirmed]**
- Can view patient records. **[Confirmed]**
- Can add and edit the patient's medicines and reminders. **[Confirmed]**

### Relationships
- POC: one caregiver to many patients, each patient has one caregiver. **[Confirmed]**
- Database must be designed to support multiple caregivers per patient later (link table). **[Confirmed]**

### Linking, login and consent
- Patient links a caregiver by QR or invite code, and can remove the caregiver at any time. **[Confirmed]**
- Easy login: phone number with one-time code, stay signed in. **[Confirmed]**
- Explicit consent for health data (sensitive data under Malaysia's PDPA, if launched there). **[Confirmed]**
- Caregiver can create a patient account with details, medicines and past readings; patient scans a QR code to sign in, then consents and confirms their phone number. **[Proposed]**

## 3. Reminders and alerts

- Reminders are a must. Medicine and reading reminders go to the patient only; appointment reminders are the exception. **[Confirmed]**
- If a patient misses a day of records, both patient and caregiver are alerted. **[Confirmed]**
- No high or low reading alerts for now, to avoid false alarm. **[Confirmed]**

### Proposed behaviour
All **[Proposed]**:
- Medicines: remind on time, again after 30 minutes, alert caregiver after 2 hours. Delays adjustable.
- BP and glucose: same patient reminders, caregiver alerted only at end of day.
- One grouped reminder for medicines due at the same time.
- Server keeps a copy of the schedule. Phone syncs each log immediately when online and retries in the background.
- Two caregiver alert types: **Missed** (phone synced, nothing logged) and **No update** (phone has not synced; show last sync time).
- A late sync showing the dose was taken on time clears the alert.
- Caregiver schedule changes show **Pending** until the patient's phone confirms them.
- History of who changed what.

### Doctor's appointments
- Appointment reminders are part of the POC, sent to both patient and caregiver. **[Confirmed]**

All **[Proposed]**:
- Fields: date, time, clinic or hospital, doctor, note (e.g. "fast from midnight").
- Added by patient or caregiver.
- Reminders one day before and a few hours before. Work offline on the patient's phone.
- Caregiver can switch their reminders off.
- Mark as attended or missed afterwards, and record the next appointment date.
- Shortcut to the monthly summary, to show the doctor.

## 4. Records

- Manual entry is a must. Any scanned value stays editable. **[Confirmed]**
- Optional note on every record. **[Confirmed]**
- One-tap quick tags (e.g. Dizzy, Headache, Just exercised, Ran out of medicine). **[Confirmed]**
- Caregivers can see notes, and the app tells the patient so. **[Confirmed]**
- Notes appear beside readings in history and trends. **[Confirmed]**
- Readings: BP and glucose **[Confirmed]**; pulse and weight **[Proposed]**; SpO2 and temperature as optional **[Proposed]**.
- Medicine status: taken, skipped, snoozed; refill alerts. **[Proposed]**

## 5. Speed and ease of use

All **[Proposed]**.

### Initial setup (about 2 minutes, one question per screen)
1. Choose language, then "For myself" or "I'm a caregiver".
2. Enter name. No account needed for patients.
3. Add medicines or skip. Pick times as Morning, Afternoon, Night, linked to meals.
4. Choose readings to track.
5. Allow notifications and send a test reminder.

A caregiver can set up on the parent's phone, or link first and set up remotely.

### Adding a reading
- Reminder tap opens the number pad directly.
- Cursor moves from systolic to diastolic to pulse.
- Unlikely values prompt "Is this right?" (input check only, no health judgement).
- Glucose tagged fasting, before meal or after meal.
- Home screen shows only what is due today, with large buttons and text.
- Mark medicine "Taken" from the notification.

## 6. Summaries

- Factual summaries only, no medical notices or judgements. **[Confirmed]**
- Weekly and monthly views. **[Confirmed]**
- Trends for both patient and caregiver. **[Confirmed]**
- PDF export: good to have. **[Confirmed]**

### Proposed content
All **[Proposed]**:
- Doses taken, missed, not recorded.
- Average, highest, lowest and count per reading type.
- Simple charts without "good" or "bad" colours; avoid "improving" or "worsening".
- Notes and tags by date.
- Weekly: day by day. Monthly: calendar of logging days, charts, averages.
- Works offline for patients. Caregivers can switch between patients.
- Custom date range.

## 7. Localisation

English, Bahasa Malaysia, Chinese and Tamil. **[Confirmed]**

## 8. Scope

### POC
- Both iOS and Android **[Confirmed]**
- Patient and caregiver modes, optional patient account, sync and sharing
- Medicine schedule and reminders, missed-record alerts
- Doctor's appointment reminders for patient and caregiver **[Confirmed]**
- Manual entry with notes and tags
- Weekly and monthly summaries
- Camera scan of Omron BP monitor and glucometer, as a test. Move to backlog if unreliable. **[Confirmed]**

### Good to have
- PDF export **[Confirmed]**
- Medicine label photo to pre-fill the form, only if it needs little third-party library use. User must check the result. **[Confirmed]**

### Backlog / deferred
- Bluetooth sync, until there is demand **[Confirmed]**
- Lab and clinic readings **[Confirmed]**
- Photo or PDF uploads **[Confirmed: not included]**
- High or low reading alerts (check regulatory position first) **[Confirmed]**

## 9. Medical and regulatory boundary

Agreed direction **[Confirmed]**: record, remind and summarise. Do not interpret readings or give advice.

- In scope: recording, user-set reminders, charts, summaries, missed or unsynced record alerts.
- Check first: highlighting out-of-range readings, high or low alerts.
- Avoid: suggesting conditions, recommending medicine changes, predicting risk.
- Include a "not medical advice" notice. A notice alone does not decide regulatory classification.
- Confirm with Malaysia's Medical Device Authority (MDA) if the scope moves toward interpretation. This brief is not a legal ruling.

## 10. Technical notes (not yet discussed)

Tech stack and database are deliberately undecided. **[Confirmed]**

Things the architecture needs to handle:
- Offline-first local storage, with encryption **[Proposed]**
- Sync and conflict handling between patient and caregiver edits
- Server-side detection of missed and unsynced records
- Android battery restrictions affecting reminders; test across phone brands
- Text recognition on seven-segment LCD digits may be unreliable; test early
- Backup or recovery for patients without an account, who lose data if the phone is lost

## 11. Open questions

1. Both platforms are confirmed. What does "native" require: separate codebases, or is cross-platform acceptable?
2. What counts as a "missed day": no records at all, or any scheduled item not logged?
3. How is consent handled if a parent cannot give it themselves?
4. When a caregiver is removed, what happens to their access to past records and the schedules they set?
5. Can one person be both a patient and a caregiver?
6. How are time zones handled if caregiver and patient are in different places?
7. How long is data kept, and how can a user export or delete it?
8. Who tests glucometer scanning, and with which device?

## 12. Suggested next steps in Claude Code

Clear the name "Nadi" (see top) before using it in branding or store listings.

1. Resolve the open questions and confirm or reject **[Proposed]** items.
2. Write the PRD with user stories and acceptance criteria.
3. Design patient and caregiver flows, starting with setup and reading entry.
4. Propose system architecture and data model, with options and trade-offs.
5. Prototype the two riskiest parts early: reliable reminders and camera scan.
