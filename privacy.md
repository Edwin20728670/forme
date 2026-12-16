---
title: forme privacy policy
permalink: /privacy/
---

# forme privacy policy

Last updated: 16 December 2026

This policy explains what forme collects, why, where it is kept, who else is involved and how you delete it. forme is made by Edwin Liju ("we", "us"). If anything here is unclear, contact us at edwin@konohamedia.com.au.

The short version: forme keeps your food, training and weight on your iPhone and syncs a copy to your private account so nothing is lost. We do not sell your data, we do not show ads, and we do not track you across other apps or websites. There are no analytics, advertising or tracking tools in forme.

## 1. What forme collects

### Your account
- **Email address.** Used to create your account and sign in. If you sign up with email, we also send account emails (confirm your email, reset your password).
- **Sign in with Apple.** If you use Sign in with Apple, Apple shares an email address with us. You can choose Hide My Email, in which case we only receive an Apple relay address. Apple may also share your name the first time you sign in. If your forme profile has no name yet, forme saves it there so the app can greet you, and it syncs with the rest of your profile. You can choose not to share your name in the Apple sheet.
- **Account ID.** A random identifier our backend gives your account, used to keep your rows separate from everyone else's.
- **Password.** If you use email sign-in, your password is handled by our authentication provider (Supabase) and stored only as a secure hash. We never see it in plain text.

### What you enter in forme
- **Profile:** your name (from Sign in with Apple, if shared), sex, birth year, height, goal (lose, maintain, gain or body recomposition) and pace, training days per week, your calorie and macro targets and the history of target changes, units and appearance settings, and whether Apple Health is connected.
- **Food:** foods you create or save (name, brand, serving, calories, protein, carbs, fat, and fibre, sugar and sodium where known, barcode if scanned), and every food entry you log (day, meal, time, amount and nutrition).
- **Training:** routines and their exercises, sessions (start and end times, how the session felt), and every set (weight, reps, warm-up or working set, records, and for cardio, duration, distance and incline).
- **Weight:** weigh-ins you log, and weigh-ins imported from Apple Health (see section 3).

### What forme does not collect
- No location, contacts, photos, microphone, browsing history or device advertising identifier.
- No analytics, crash reporting, advertising or tracking SDKs.
- Camera: the barcode scanner reads barcodes on your device. No photos or video are saved or sent anywhere. Only the barcode number is used (see section 5).

## 2. Why we use it

We use your data only to run forme for you:
- to work out and show your calorie and macro targets, what you have eaten, what to lift next, your records and your progress;
- to sync your data between your devices and restore it if you reinstall or change phones;
- to sign you in and keep your account secure;
- to send account emails you ask for (confirmation and password reset).

We do not use your data for advertising, marketing, profiling or selling, and we do not share it with data brokers.

## 3. Apple Health

forme works with Apple Health only if you turn it on, and you can change each permission at any time in the Health app (Profile > Apps > forme) or in iOS Settings.

**What forme reads from Apple Health**
- Weight (body mass) from other apps and devices, such as a smart scale, so your targets and history stay current.
- Food other apps save to Apple Health (dietary energy, protein, carbohydrates, fat, and fibre, sugar and sodium when present), so your day's totals are complete. forme shows it as one "From Apple Health" line per day, with the names of the apps that saved it.
- Workouts other apps save to Apple Health (activity type, start time, duration, active energy and distance, and the app's name), shown read only in your training history and calendar.
- Steps and active energy (daily totals as Apple Health works them out), so Today can show your steps and an estimate of the day's energy balance: what you ate against your resting energy plus your active energy.
- forme does not read its own food or workouts back as other apps' data, and it does not read any other type.

**What forme saves to Apple Health**
- Weigh-ins you log in forme.
- Your finished strength and cardio sessions as workouts, with an estimate of active energy.
- Food you log, as dietary energy, protein, carbohydrates and fat.

**How Health data is handled**
- Weigh-ins forme imports from Apple Health become forme weigh-ins. They are saved in forme on your iPhone, marked as coming from Apple Health, and, like your other weigh-ins, they are synced to your private forme account so your weight history is complete on any device you sign in on.
- Food and workouts forme reads from other apps, and your steps and active energy, stay on your iPhone. forme reads them from Apple Health when you open the app and keeps them only in memory while it runs; they are never saved to your forme account and never sent to our servers.
- Data from Apple Health is never used for advertising, marketing or data mining, never sold, and never shared with third parties. It is never stored in iCloud by forme.
- forme only writes accurate data to Apple Health: what you actually logged. If you edit or delete an entry in forme, forme updates or removes the matching sample it wrote.

## 4. Where your data is stored

- **On your iPhone.** forme stores everything locally first, so the app works offline (for example at the gym). A small summary of today's calories and macros, and your next routine name, is shared with forme's own Home Screen and Lock Screen widgets through a private container on your device. During a session, the Live Activity shows the current exercise and rest timer on your Lock Screen and Dynamic Island. None of this leaves your device.
- **In your forme account.** A copy of the data listed in section 1 is synced to our backend, hosted by Supabase in the Asia Pacific (Singapore) region (AWS ap-southeast-1). Your rows are protected by row-level security, so a signed-in user can only ever read or change their own data. Data is encrypted in transit (HTTPS) and at rest by our hosting provider.
- Your data may therefore be stored and processed outside Australia, in Singapore and wherever Supabase's sub-processors operate. We take reasonable steps to make sure they protect it consistent with the Australian Privacy Principles.

## 5. Third parties

We only use these services, and only to run forme:

| Service | What it does | What it receives |
|---|---|---|
| Supabase (Supabase Inc.) | Account sign-in and the database that syncs your data | Your email, name (if shared through Sign in with Apple), account ID, password hash (email sign-in only), the forme data in section 1, and standard request details such as IP address and device type in its service logs |
| Apple | Sign in with Apple, Apple Health, widgets, Live Activities | Governed by Apple's privacy policy. Apple Health data stays in Apple Health on your device |
| Open Food Facts (Open Food Facts association, France) | Public food database used when you search for a food or scan a barcode | The words you search for, or the barcode number, plus your IP address and a generic app identifier, as with any web request. No account details, email or personal data are sent |
| GitHub (raw.githubusercontent.com) | Hosts the exercise demonstration images from the free-exercise-db project | A request for the image, with your IP address, as with any web request. No account or personal data |

We do not sell personal information. We will only disclose your data if the law requires it, and we will tell you where the law allows.

## 6. How long we keep it

- We keep your data for as long as you have a forme account.
- When you delete something in forme, it is removed from your devices and marked deleted in your account so the deletion syncs to your other devices. The marked row is removed for good when you delete your account.
- When you delete your account, your account and all your forme data are permanently deleted from our database straight away. Copies may remain in our hosting provider's backups for a limited time before they are overwritten.
- Data on your iPhone is removed when you delete your account, sign out and delete the app, or use Delete all data in Profile.

## 7. Deleting your account and your data

You can delete your account inside the app at any time: tap your avatar (top right of Today, Train or Progress) to open Profile, then under Account tap **Delete account** and confirm. This permanently deletes your account and everything synced to it, and clears your iPhone. It cannot be undone.

If you signed in with Apple, deleting your account also revokes forme's access to your Apple ID. You can also stop using Sign in with Apple for forme in iOS Settings > [your name] > Sign-In & Security > Sign in with Apple.

Data forme wrote to Apple Health is kept in Apple Health, which you control. You can delete it in the Health app.

If you cannot access the app, email edwin@konohamedia.com.au from the address on your account and we will delete it for you.

## 8. Your rights

You can access, correct and export your data in the app, and delete it as described above. You can also ask us for a copy of your data or to correct it by emailing edwin@konohamedia.com.au. If you are in Australia, you can complain to us first, and if you are not satisfied, to the Office of the Australian Information Commissioner (oaic.gov.au). If you are in the EU, UK or another region with similar laws, you have equivalent rights, including to object and to complain to your local regulator.

## 9. Minimum age

forme is not for anyone under 16. It handles health information such as weight, food and calorie targets, and its targets are not designed for children or young teens. You must be 16 or older to use forme, and the app does not accept a birth year that makes you younger than 16. We do not knowingly collect data from anyone under 16. If you believe someone under 16 has created an account, contact us and we will delete it.

## 10. Notifications

forme can send local notifications from your iPhone, such as when a rest timer ends and an optional weekly food summary. They are created on your device. forme does not use push notifications and does not send your data to a notification service.

## 11. Security

We use HTTPS for every connection, row-level security in the database, and Apple's Keychain to store your sign-in session on your iPhone. Only the public (publishable) key for our backend is in the app. No method of storage or transmission is perfectly secure, but we work to protect your data and will notify you and the regulator of an eligible data breach as the law requires.

## 12. Changes to this policy

If we change this policy, we will update the date at the top and, for significant changes, tell you in the app before they take effect.

## 13. Contact

Edwin Liju, Australia

Email: edwin@konohamedia.com.au

This policy is also in the forme app: Profile > About > Privacy policy.
