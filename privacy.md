---
title: forme privacy policy
permalink: /privacy/
---

# forme privacy policy

Last updated: 20 December 2026

This policy explains what forme collects, why, where it is kept, who else is involved and how you delete it. forme is made by Edwin Liju ("we", "us"). If anything here is unclear, contact us at info@konohamedia.com.au.

The short version: forme keeps your food, training and weight on your iPhone and syncs a copy to your private account so nothing is lost. We do not sell your data, we do not show ads, and we do not track you across other apps or websites. If you ask for an AI estimate, the meal you type, say or photograph is sent to Anthropic's Claude, only after you allow it. forme Pro purchases go through Apple and RevenueCat. We use PostHog to see how the app is used, with counts and choices only, never your food, training or body data, and you can turn that off in the app.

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

### AI estimates
- **What you type.** When you use Estimate with AI, the words you type to describe a meal (for example "eggs on toast with a flat white") are sent through our backend to Anthropic's Claude, which works out the foods, amounts, calories and macros. This only happens after you allow it on the AI consent screen, and you can turn AI estimates off again in Profile.
- **What you say.** When you use Say a meal, forme uses the microphone only while it is listening. Your speech is turned into text on your iPhone by Apple's on-device speech recognition; the audio is never sent anywhere and never stored. The text is then sent to Anthropic's Claude exactly like a meal you type.
- **Meal photos (forme Pro).** When you use Snap a meal, the photo you take or choose is shrunk on your iPhone, with its location and other details removed, and sent through our backend to Anthropic's Claude to estimate the food. forme does not store the photo.
- Your name, email, weight, targets and Apple Health data are never sent to Anthropic. Anthropic does not use what you send to train its models.
- **Usage count.** To apply the 24-hour limit, our backend records your account ID and the time of each estimate. It does not keep what you typed or said, or the photo.

### forme Pro
- If you subscribe to forme Pro, Apple handles the payment. We never see or receive your card or payment details.
- **RevenueCat** manages the subscription for us. It receives an app user ID, which is your forme account ID (a random identifier, not your email or name), and the purchase records Apple provides: which plan, when it started, whether it is a trial, when it renews or expires, and refunds. Our backend keeps a copy of your current plan and expiry date so it knows whether you have Pro.

### Usage data
- **Events.** forme sends PostHog a short list of app events, such as app opened, an onboarding step viewed, the plan screen shown, a trial started, an AI estimate used, or a food logged, with choices and counts only (for example which plan, how many items an estimate returned, or that a food was logged by barcode). Every event also carries the app version, build, your plan (free, trial or Pro), light or dark appearance and metric or imperial units. After you sign in, events are linked to your forme account ID. They never include your email, name, food names, calories, macros, weights, reps or Apple Health data.
- **Masked session replay.** For a sample of sessions (about 1 in 5), forme records a masked replay of a few screens only: onboarding, the plan and paywall screens, the AI consent screen and Profile settings. Text you type and images are masked. forme never records Today, Food, Train or Progress, any screen that shows your food, training or body data, or the camera.
- **Turning it off.** Switch off **Share usage data** in Profile and forme stops sending events and replays straight away. It stays off on that iPhone until you turn it back on.

### What forme does not collect
- No location, contacts, photos (except a meal photo you choose to send for Snap a meal), audio recordings, browsing history or device advertising identifier.
- No advertising or cross-app tracking SDKs, and no crash reporting service.
- Camera: the barcode scanner reads barcodes on your device, and only the barcode number is used (see section 5). With Snap a meal (forme Pro), the photo is sent to Anthropic as described in section 1. forme never saves photos or video.
- Microphone: used only while Say a meal is listening. Speech becomes text on your iPhone, and the audio is never sent or stored. Only the text leaves your iPhone, as described in section 1.

## 2. Why we use it

We use your data only to run forme for you:
- to work out and show your calorie and macro targets, what you have eaten, what to lift next, your records and your progress;
- to sync your data between your devices and restore it if you reinstall or change phones;
- to sign you in and keep your account secure;
- to send account emails you ask for (confirmation and password reset);
- to give you AI estimates when you ask for one, and to apply the 24-hour limit;
- to sell and manage forme Pro subscriptions;
- unless you turn it off, to understand how forme is used (where people get stuck in onboarding, which features are used) and to fix problems.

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
- **In your forme account.** A copy of the data listed in section 1 is synced to our backend, hosted by Supabase in the Asia Pacific (Singapore) region (AWS ap-southeast-1).  Your rows are protected by row-level security, so a signed-in user can only ever read or change their own data. Data is encrypted in transit (HTTPS) and at rest by our hosting provider.
- Your data may therefore be stored and processed outside Australia, in Singapore and wherever Supabase's sub-processors operate. AI estimate text and meal photos are processed by Anthropic in the United States, subscription records by RevenueCat in the United States, and usage data by PostHog in the European Union. We take reasonable steps to make sure they protect it consistent with the Australian Privacy Principles.

## 5. Third parties

We only use these services, and only to run forme:

| Service | What it does | What it receives |
|---|---|---|
| Supabase (Supabase Inc.) | Account sign-in and the database that syncs your data | Your email, name (if shared through Sign in with Apple), account ID, password hash (email sign-in only), the forme data in section 1, and standard request details such as IP address and device type in its service logs |
| Apple | Sign in with Apple, Apple Health, widgets, Live Activities | Governed by Apple's privacy policy. Apple Health data stays in Apple Health on your device |
| Open Food Facts (Open Food Facts association, France) | Public food database used when you search for a food or scan a barcode | The words you search for, or the barcode number, plus your IP address and a generic app identifier, as with any web request. No account details, email or personal data are sent |
| Anthropic (Anthropic PBC, United States) | Claude, the AI model behind Estimate with AI, used only after you allow it | The meal description you type, or the meal photo you send (shrunk on your iPhone with its location removed), for an estimate, sent from our backend. No name, email, account details, weight or Apple Health data. Anthropic does not use it to train its models |
| RevenueCat (RevenueCat Inc., United States) | Manages forme Pro subscriptions bought through Apple | Your forme account ID as an anonymous app user ID, purchase records from Apple (plan, trial, renewal, expiry, refunds), and device and app details such as the app version and country of your App Store account. No payment card details |
| PostHog (PostHog Inc., EU cloud) | Usage analytics and masked session replay, unless you turn off Share usage data | Your forme account ID after sign in, the app events and properties described in section 1, masked replays of onboarding, plan, paywall, AI consent and Profile settings screens, and standard request details such as IP address and device type |
| GitHub (raw.githubusercontent.com) | Hosts the exercise demonstration images from the free-exercise-db project | A request for the image, with your IP address, as with any web request. No account or personal data |

We do not sell personal information. We will only disclose your data if the law requires it, and we will tell you where the law allows.

## 6. How long we keep it

- We keep your data for as long as you have a forme account.
- When you delete something in forme, it is removed from your devices and marked deleted in your account so the deletion syncs to your other devices. The marked row is removed for good when you delete your account. - When you delete your account, your account and all your forme data are permanently deleted from our database straight away. Copies may remain in our hosting provider's backups for a limited time before they are overwritten. - Anthropic processes the text or photo of an AI estimate to answer it and keeps it only for a limited time under its commercial terms. - Usage events and session replays are kept by PostHog for a limited period and then deleted. - RevenueCat keeps purchase records for as long as needed to manage your subscription and meet tax and accounting obligations.
- Data on your iPhone is removed when you delete your account, sign out and delete the app, or use Delete all data in Profile.

## 7. Deleting your account and your data

You can delete your account inside the app at any time: tap your avatar (top right of Today, Train or Progress) to open Profile, then under Account tap **Delete account** and confirm. This permanently deletes your account and everything synced to it, and clears your iPhone. It cannot be undone.

If you signed in with Apple, deleting your account also revokes forme's access to your Apple ID.  You can also stop using Sign in with Apple for forme in iOS Settings > [your name] > Sign-In & Security > Sign in with Apple.

Deleting your account does not cancel a forme Pro subscription. Apple bills it, so cancel it in iOS Settings > [your name] > Subscriptions. If you ask, we will also delete your usage data from PostHog and your customer record from RevenueCat.

Data forme wrote to Apple Health is kept in Apple Health, which you control. You can delete it in the Health app.

If you cannot access the app, email info@konohamedia.com.au from the address on your account and we will delete it for you.

## 8. Your rights

You can access, correct and export your data in the app, and delete it as described above. You can also ask us for a copy of your data or to correct it by emailing info@konohamedia.com.au. If you are in Australia, you can complain to us first, and if you are not satisfied, to the Office of the Australian Information Commissioner (oaic.gov.au). If you are in the EU, UK or another region with similar laws, you have equivalent rights, including to object and to complain to your local regulator.

## 9. Minimum age

forme is not for anyone under 16. It handles health information such as weight, food and calorie targets, and its targets are not designed for children or young teens. You must be 16 or older to use forme, and the app does not accept a birth year that makes you younger than 16. We do not knowingly collect data from anyone under 16. If you believe someone under 16 has created an account, contact us and we will delete it.

## 10. Notifications

forme can send local notifications from your iPhone, such as when a rest timer ends and an optional weekly food summary. They are created on your device. forme does not use push notifications and does not send your data to a notification service.

## 11. Security

We use HTTPS for every connection, row-level security in the database, and Apple's Keychain to store your sign-in session on your iPhone. Only public keys are in the app: the publishable key for our backend and the public app keys for RevenueCat and PostHog. The Anthropic key stays on our backend. No method of storage or transmission is perfectly secure, but we work to protect your data and will notify you and the regulator of an eligible data breach as the law requires.

## 12. Changes to this policy

If we change this policy, we will update the date at the top and, for significant changes, tell you in the app before they take effect.

## 13. Contact

Edwin Liju, Australia

Email: info@konohamedia.com.au

This policy is also in the forme app: Profile > About > Privacy policy.
