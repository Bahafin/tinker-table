# Reply to App Review: Guideline 1.3 (Kids Category)

Received 4 December 2026 for build 29. Paste the text below into the reply box in App Store Connect (Resolution Center > Reply). It is written from the code and from `public/privacy.html`; each answer was checked against the source of build 29.

---

Hello, and thank you for the review.

Bumpity is a puzzle game for children aged 5 to 8. It collects no data of any kind, has no third-party code, and does not connect to a server of ours. The answers to your four questions:

**1. Does the app include third-party analytics?**
No. The app has no analytics, crash-reporting, attribution or measurement tools, from us or from anyone else. It has no analytics SDK, and it sends no events anywhere.

**2. Does the app include third-party advertising?**
No. The app contains no advertising, no ad network, no ad SDK, no sponsored content and no cross-promotion. There is nothing to link to in an ad network's policy. The app has no in-app purchases and no subscription.

**3. Will data be shared with any third parties?**
No. The app does not collect data, so there is nothing to share. Everything the child makes (progress, stickers, kept machines and puzzles they made) is kept only on the device, in its local storage. It is not uploaded, synced or backed up by us. The app does not contact any server of ours: the one network-style request it makes is for its own spoken-voice sound files, which are bundled inside the app and loaded from the app's own package. It works fully offline. It has no accounts, no sign-in and no identifiers: it does not read the advertising identifier (IDFA), the vendor identifier, location, contacts, photos, the camera or the microphone.

**4. Is the app collecting any user or device data for other purposes?**
No. It collects no user data and no device data for any purpose, and it does not ask for any permission. Our App Privacy answer is "Data Not Collected", and our privacy policy is at https://bumpity.app/privacy.html.

The only third-party components in the app are open-source libraries that run on the device with no network access: the planck.js physics engine, and Apple's own and Capacitor's open-source plugins that give the app a full-screen window, local storage of progress, the orientation lock, the splash screen, the device's built-in text-to-speech, and the system share sheet. None of them sends any data anywhere.

**Parental gates and outside links.** Anything that leaves the game is behind a grown-ups' gate, a PIN the parent sets (or, before one is set, a spoken sum a young child can't do):
- the grown-ups' corner (talk cards, settings, the privacy policy link);
- sharing a puzzle the child made, which opens the system share sheet. The shared link contains only the puzzle's layout (parts and positions), nothing about the child or the device, and it is created only when a parent chooses to share.

The child's screens contain no links, no web views of other sites, no purchases and no text input. There are no chat, social or user-generated-content features other than the puzzle layout described above.

Please let us know if you need anything else, or a demo of the grown-ups' gate.

---

## Before sending, check three things (owner)
1. **Wording of the gate:** the reply says the sum before a PIN is set is "spoken". Confirm that in the app (the first-launch card and the grown-ups' button). If it is a written sum in words, change "a spoken sum" to "a sum".
2. **The privacy label in App Store Connect:** open App Privacy and make sure it still says "Data Not Collected" with no tracking.
3. **Kids Category age band:** it must be set to 5 and under, 6 to 8, or 9 to 11, and match the store listing (5 to 8).

## Things found while writing this (not blocking)
- The iOS project has no **privacy manifest** (`PrivacyInfo.xcprivacy`). Apple expects one for apps that use certain system APIs (the local storage plugin uses UserDefaults). It was not part of this rejection. If Apple asks next, add one declaring no tracking, no collected data, and the UserDefaults reason (CA92.1). It is small and goes into 1.0.1.
