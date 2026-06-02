# Veya — Privacy Policy

**Effective date**: 2026-06-02

**Last updated**: 2026-06-02

**Contact**: appfactory.support@gmail.com

---

## The short version

Veya is a private menopause and HRT journal. We do not collect, share, or sell your health data.

Everything you log — symptoms, sleep, mood, cycle, medication, reflections and appointment notes — is stored locally on your iPhone unless you choose to export it. There are no accounts, no social feed, no advertising, and no sale of personal data.

That is the entire premise of the app. The long version below explains the technical details.

---

## What stays on your device

When you use Veya, the following data is created and stored locally on your iPhone in a SwiftData database inside the app's sandbox:

- Daily symptom logs — hot flashes, night sweats, sleep quality, mood, cycle / bleeding state
- Custom symptom entries you choose to track (brain fog, anxiety, joint pain, fatigue, palpitations, and others from the in-app catalog)
- Hormone replacement therapy and other treatment records — name, dosage, schedule, reminders
- Treatment adherence records — which doses you marked as taken, skipped, or snoozed
- Free-form reflection text — daily reflections and weekly look-backs
- Appointment questions and notes you want to bring to your doctor
- Onboarding preferences — your first name (for the greeting), your declared transition stage if you provided one, which symptoms you chose to track

This data is **not transmitted to any server we operate**. We do not operate a server. We do not have a database of users.

## iCloud (if enabled in a future version)

Veya v1.0 stores all journal data locally on the device only. If a future version of Veya enables optional iCloud sync, this data will be stored in your **private iCloud database** under your Apple ID. Apple manages the encryption and access — we do not see or hold the data either. You will be able to enable or disable iCloud sync from the in-app Privacy & Data screen.

## In-app purchases (Veya Pro)

If you subscribe to Veya Pro:

- The purchase is processed by Apple's StoreKit. We do not see your credit card details, billing address, or Apple ID — Apple does.
- We use [RevenueCat](https://www.revenuecat.com) to validate the subscription status and to support "Restore Purchases". RevenueCat receives an anonymous app-install identifier from Apple and the associated App Store receipt — not your name, email, or journal contents. See [RevenueCat's privacy policy](https://www.revenuecat.com/privacy).
- This is the only data that leaves your phone, and only when needed to honour your purchase.

## Notifications

If you create a treatment reminder, Veya schedules a **local notification** via Apple's UserNotifications framework. These notifications:

- Are scheduled on your device and fire from your device
- Are not routed through any server (no Apple Push Notification service push for treatment reminders)
- Contain only the treatment name and dosage you entered yourself

You can revoke notification permission at any time in iOS Settings → Notifications → Veya.

## Analytics — none

Veya v1.0 does **not** use any analytics SDK that identifies you. There is no Mixpanel, Amplitude, Firebase, Sentry, or comparable telemetry in the production build.

If we add anonymous usage analytics in a future version (e.g. via TelemetryDeck), this policy will be updated and the analytics will be:

- Anonymous (no user identifier, no IP retention)
- Coarse-grained (event-based, no payloads containing your health data)
- Disclosed in Apple's App Privacy Nutrition Labels on the App Store listing

## Sharing with your doctor

The "Appointment Report" PDF export feature renders a report on your device and presents the standard iOS share sheet. You choose the destination — Mail, Messages, AirDrop, Files, Notes, or anywhere else. Veya does not see what you do with the file once you share it.

CSV export (planned) works the same way.

## What we do not do

- We do not sell your data. There is nothing to sell.
- We do not share your data with third parties (other than the RevenueCat purchase identifier described above).
- We do not use your data to train AI or machine-learning models.
- We do not target advertising at you. Veya contains no advertising.
- We do not require an account, login, or email signup.
- We do not run a public profile, social feed, or compare you with other users.

## Children

Veya is intended for adults — specifically women navigating perimenopause and menopause, typically aged 40 to 60. Veya is not directed at children under 13 and we do not knowingly collect any data from anyone, including children. If you believe a child has used Veya, contact us at the email below — there is nothing for us to delete on a server because the data lives only on the device, but we will help if needed.

## Medical disclaimer

Veya is a personal journal that helps you record self-reported symptoms and treatments and prepare a report for your healthcare professional. **Veya is not a medical device. It does not diagnose, treat, cure, prevent, or replace medical advice.** Always consult a qualified healthcare professional for medical decisions, including any change in hormone replacement therapy.

## Your rights

Because all data is on your device, you control it directly:

- **Access**: open the app to see everything you have logged
- **Export**: use Appointment Report PDF export, or CSV export (planned), to take a copy
- **Delete**: open Me → Data & privacy → **Delete all data** to remove every log, treatment, reflection, reminder and preference from this device

Because we do not store anything on a server, there is no separate "data subject access request" process — every action you can take, you can take in the app itself.

## Changes to this policy

If we make material changes to this policy, we will update the "Last updated" date above and present an in-app notice the next time you launch Veya. Continued use of Veya after the update constitutes acceptance of the revised policy.

## Contact

Questions, concerns, or anything else?

- **Email**: appfactory.support@gmail.com

We reply personally. There is no ticket system. Veya is an independent app made by a small team.

---

*This policy is provided in good faith and reflects how Veya works at the time of writing. It is not legal advice. Veya is an independent application and not affiliated with any healthcare organisation.*
