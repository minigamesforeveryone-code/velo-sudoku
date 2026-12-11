## Privacy Policy for Velo Sudoku

*Last updated: December 11, 2026*

> **Summary of changes (December 11, 2026):**
> - Section 1: Added who the data controller is, to what extent, and the controller's address.
> - Section 2: Added the list of App permissions, including those added by Google's libraries. Clarified that the ad and analytics consent form applies to Users in the EEA, the United Kingdom and Switzerland, and that in other countries ads and analytics run by default. Described that on Android 12 and earlier reminders are on by default, and how to turn them off. Added a short note on data security.
> - Sections 3A and 3B: Described Google's role, the ads shown without consent, and what happens to analytics events before the User decides. Added selected game settings to the examples of analytics data. Added a link to Google's information on how it uses data in advertising, the version of the consent standard (IAB TCF 2.3 or later), and Google's role in payments and in copies on the Google account.
> - Section 3A: Added the ad partners that may deliver ads through AdMob.
> - Section 3D: The cloud copy now also includes themes, the "Ad-free day", achievements, the model name of the device, the solved puzzles in the statistics, and which messages have been seen and one-time bonuses claimed. Corrected the description of purchases: tool packs are no longer sold for money; tools are bought with coins.
> - Section 6: The ad and analytics consent form appears after a short introduction to the game, not on first launch. Corrected how the consents relate: analytics and ads depend on the same consent to store information on the device.
> - New sections 7–11: legal bases, retention periods and what refusing consent means, transfers outside the EEA, User rights (including how to request deletion of analytics data and crash reports) and complaints to a supervisory authority, children, and information for Users in the United States (state-law rights and how to opt out of targeted advertising). Contact is now section 12.
> - Section 11: Described the form, available in the App settings to residents of some U.S. states, for opting out of the sale and sharing of data.
> - Whole document: instead of full menu paths, the policy now says which part of the App settings or the Android system settings holds each option. Added how the Developer announces changes to this policy.

> **Summary of changes (October 10, 2026):**
> - Section 3D: The cloud copy now includes coins (counters of coins earned, purchased and spent), Google Play purchase transaction IDs together with the number of coins from each purchase, and daily puzzle medals (awarded weekly). Corrected the sentence about purchases: the contents of consumable purchases (coin bags, tool packs) are restored from the cloud copy, while the Google Play Store restores only one-time purchases such as "Remove Ads".
> - Section 2: Added that coins and purchase transaction IDs are also stored on the device.
> - Section 3B: Added examples of events sent to Firebase Analytics after consent, including earning and spending coins and purchases.
> - Sections 4 and 5: Added the purpose (protecting purchases) and what deleting data means for coins. Other changes are editorial and do not change the content.

> **Summary of changes (September 10, 2026):**
> - Section 2: Added a description of in-game reminders — they are created solely on the device, require consent (system permission and an in-app switch), can be turned off in Settings, and carry no advertising content.
> - Section 4: Added gameplay reminders to the list of purposes.

> **Summary of changes (August 25, 2026):**
> - Section 3D: Widened the scope of data copied to Play Games cloud save — besides statistics and resources, the copy now also carries game settings and notification preferences, the crash-reporting consent, the accepted version of the legal documents, and challenge progress (daily, weekly and monthly puzzles, including make-up days). Clarified that advertising consents (CMP/TCF) are **not** copied and stay on the device.
> - Section 2: Clarified that Android Auto Backup also covers the App's settings, excluding advertising consents.

> **Summary of changes (August 11, 2026):**
> - Section 2: Corrected the description of data storage — beyond the device's memory, data may be copied to the User's own Google account (Android's automatic app backup, and cloud save once the game is connected to Play Games). The Developer still has no backend server and no access to these copies.
> - Section 3D: Added Google Play Games Services (cloud save) — scope of copied data, the optional nature of connecting, turning it off and deleting the copy.
> - Section 5: Added management of cloud copies (deleting the Play Games copy, Android's automatic app backup).

> **Summary of changes (March 20, 2026):**
> - Section 2: Clarified that partner data is transmitted only after obtaining consent (not automatically).
> - Section 3B: Separated Firebase Analytics (Consent Mode v2 / TCF) from Crashlytics and Performance (separate consent). Added information about cookieless pings.
> - Section 3C: Added Google Play Services (payments).
> - Section 5: Added ability to delete individual statistics entries and manage consents in app settings.
> - Section 6: Expanded consent mechanisms description: CMP (IAB TCF v2.2) for ads and analytics, separate form for crash reports and performance data.

### 1. Introduction
This privacy policy explains how data is processed and protected in the **Velo Sudoku** mobile application (hereinafter "App"). It describes what data the App processes, where it goes, and how to delete it. The Developer announces changes to this policy in the App and in the summary of changes at the top of this document.

The data controller within the meaning of the GDPR is **Dariusz Grębowiec Software Development** (hereinafter "Developer"), to the extent that the Developer decides which services the App uses and for what purpose (ads, analytics, crash reports). The Developer does not run its own server or a database of Users: the data is collected and stored by the Google services described in Section 3. The Developer sees only App usage statistics and crash reports, linked to a random installation identifier, not to a name or an email address. For ads, payments and cloud save, Google is a separate controller.

Contact for personal data matters: **minigamesforeveryone@gmail.com**.
Controller's address: ul. Sokratesa 13a lok. 32, 01-909 Warszawa, Poland. Tax ID (NIP) 8672129750, REGON 364794989.


### 2. Data, Permissions and No Backend
The App does not have its own backend server and does not transmit personal user data to the Developer. We do not require account creation, login, or providing a name or email address.

The App processes data in the following ways:
* **Local Processing:** Game progress, settings, puzzle solving times, statistics, coins, and in-app purchase transaction IDs are stored in the internal storage of the User's device. Transaction IDs prevent the same purchase from being credited twice. Card and payment details never reach the App. Android keeps the App's storage separate from other apps, and data sent to Google's services is encrypted in transit. No method of storing or sending data is completely secure, however.
* **Copies on the User's Google account:** Two mechanisms may additionally copy this data **to the User's own Google account** — never to the Developer, who has no backend server and no access to these copies: **Android's automatic app backup** (the system "Auto Backup for Apps" feature, which copies app data and settings to the User's Google Drive — excluding advertising consents, which stay on the device; unrelated to Android Auto) and, once the game is connected to **Google Play Games**, **cloud save** (see section 3D).
* **Third-Party Processing:** The App uses external libraries (SDKs) from Google that may collect device identifiers and diagnostic data. For Users in the European Economic Area (EEA), the United Kingdom and Switzerland this happens only after obtaining explicit User consent. Before that, the App does not load ads, and no personal data or device identifiers are transmitted to partners. In other countries the ad and analytics consent form is not shown unless local law requires it — ads and analytics run by default there (see section 6). The only exception is anonymized, identifier-free measurement data (so-called cookieless pings) that Google Firebase may send as part of the Consent Mode v2 mechanism — details in section 3B.
* **Notifications (in-game reminders):** The App may display reminders about the User's daily streak, about the daily puzzle, and reminders to come back after a longer break. Notifications are created **solely on the User's device** — their content is not sent to the Developer or to any third party, and the App uses no server for this purpose. Reminders contain no advertising or commercial offers.
  * **Android 13 and later:** reminders require the User's consent — the system permission and a switch inside the App.
  * **Android 12 and earlier:** the system does not ask for this permission. The App turns reminders on by itself once, provided the App's notifications are not blocked in the system settings and the User has not made a choice about reminders before.
  * **Turning them off:** at any time — in the App settings (the "Enable notifications" toggle) or in the Android system settings. Once turned off, the App does not turn reminders back on by itself.
* **App permissions:** internet access and network state (ads, purchases, cloud save, analytics), Google Play purchases, the advertising ID (ads), vibration (touch feedback) and notifications (reminders). Google's libraries add technical permissions: background work (scheduled tasks such as reminders and cloud save), the install source from Google Play (analytics), and access to Android's advertising interfaces — the advertising ID, ad measurement and interest topics (Google AdMob ads, section 3A). The App does not ask for access to location, contacts, the camera, the microphone or the User's files.

### 3. Third-Party Partners and Data Sharing
The App uses the third-party services described below. The Developer has no direct access to the data these services collect. For payments (C), cloud save (D) and Android's automatic app backup, data goes to the User's Google account and Google processes it as a separate controller, under its own privacy policy (link in item A).

**A. Google AdMob (Advertising)**
Ad provider. May use device identifiers for ad personalization. For advertising, Google acts as a separate data controller. How Google uses data in its advertising products is described at https://business.safety.google/privacy/
* **Consent (EEA, United Kingdom and Switzerland):** Personalized ads are displayed only after consent is given in the CMP (Consent Management Platform) window compliant with the IAB TCF standard (version 2.3 or later). If the User consents only to storing information on the device (TCF Purpose 1), ads are non-personalized. Without that consent, only limited ads without personalization may be shown.
* **Ad partners:** Through AdMob, ads may also be delivered by other ad partners that work with Google. Their full list is in the CMP form. Each of them is a separate data controller. For Users in the EEA, the United Kingdom and Switzerland, they process data only on the basis of consent or of a legitimate interest, which the User can object to in the same form.
* Google Privacy Policy: https://policies.google.com/privacy

**B. Google Firebase (Analytics, Stability and Performance)**
The App uses three Firebase services that are subject to **separate consent mechanisms**. In these services Google processes data on the Developer's behalf (as a data processor).

1. **Firebase Analytics (usage statistics):**
   * Analytics consent (`analytics_storage`) is managed by a CMP compliant with the IAB TCF standard and mapped to **TCF Purpose 1** ("Store and/or access information on a device").
   * At app startup, all Consent Mode v2 signals (analytics_storage, ad_storage, ad_user_data, ad_personalization) are set to **DENIED** by default.
   * Until the User answers in the CMP, analytics collection is turned off and events wait on the device. After consent they are sent; after refusal they are deleted.
   * **Cookieless pings:** Even without user consent, Google Firebase may send anonymized measurement data without device identifiers (so-called cookieless pings) as part of the Consent Mode v2 mechanism. This data does not contain information that could identify the user and is used solely for statistical modeling.
   * After consent is given in the CMP, signals are updated to GRANTED, enabling full analytics data collection.
   * **Example events:** starting and finishing a puzzle with its score, using tools, earning and spending coins, the coin balance, in-app purchases (product ID; Google Play may add the price and currency), app updates, and selected game settings (for example the game variant and theme), recorded once a day. Events do not contain a name, email address or card details.

2. **Firebase Crashlytics (crash reports) and Firebase Performance (performance data):**
   * These are managed by a **separate consent mechanism**, independent of the CMP and TCF.
   * Upon first app launch, an introductory form is displayed where the User decides whether to enable crash and performance reporting.
   * Without this consent, Crashlytics and Performance are completely disabled — no reports are sent.
   * The User can change this decision at any time in the App settings, under "Privacy & Terms" (the "Stability & Performance" card; details in section 5).

* Firebase Privacy Policy: https://firebase.google.com/support/privacy

**C. Google Play Services (Payments)**
The App uses Google Play services for in-app purchases. The Developer does not have access to the User's financial data.

**D. Google Play Games Services (Cloud Save)**
Once the game is connected to Google Play Games, the User's progress is additionally saved to their Play Games profile ("Saved Games"), inside Google's infrastructure and linked to their Google account. This keeps progress available when changing phones or reinstalling the game.

* **Connecting is optional:** The App never forces sign-in. Silent sign-in happens only if the User has previously enabled automatic sign-in for games in their Google Play Games settings. Otherwise no data is sent until the User taps "Connect" in the App settings (the "Cloud backup" section).
* **Scope of copied data:** game statistics (results together with the solved puzzles), best streak, streak freezes, in-game resources (tool stocks and coin counters: coins earned, purchased and spent), daily puzzle medals (awarded weekly), achievements, challenge progress (completed daily, weekly and monthly puzzles together with the make-up state), unlocked themes, an active "Ad-free day", as well as game settings and notification preferences, the crash- and performance-reporting consent, the accepted version of the legal documents, which messages and tips the User has already seen, and which one-time bonuses have been claimed. The copy also contains the model name of the device it was saved from and the App version number.
* **Purchases in the copy:** The copy contains Google Play purchase transaction IDs (purchase tokens) and the number of coins from each purchase. They ensure that the same purchase is neither credited twice nor lost when copies from several devices are merged. The contents of consumable purchases (coin bags and, in older versions of the App, tool packs) and whatever the User bought with coins are restored from this copy. One-time purchases such as "Remove Ads" are restored by the Google Play Store. Card and payment details are not part of the copy.
* **Advertising consents (CMP/TCF) are not copied.** They stay on the device, so the User makes that choice again on a new phone.
* **Data received from Play Games:** the player ID and the Play Games display name. These are used solely to show which profile the game is connected to. The Developer still has no backend server, no access to the User's Google account, and no way to read these copies outside the device.
* **Turning it off:** the "Back up progress" toggle in the App settings (the "Cloud backup" section). New progress stops being saved immediately.
* **Deleting it:** the "Delete cloud copy" button in the same section of the App settings. Play Games data for this game — or the entire Play Games profile — can also be deleted directly at Google: https://support.google.com/googleplay/answer/9130646
* Turning saving off does **not** delete a copy that already exists — these are two separate actions. The App asks about deleting the copy when saving is turned off.

### 4. Purpose of Actions
The actions taken by the App are intended for:
1. **Game Functionality:** Saving game state (Save/Load) — local data and, optionally, a copy on the User's Google account. Protecting purchases from being credited twice or lost.
2. **Maintenance and Development:** Monitoring crashes and statistics — only with User consent.
3. **Monetization:** Displaying ads — personalized only with User consent.
4. **Reminders:** Displaying local gameplay reminders — only on the device; the User can turn them off at any time (section 2).

### 5. Data Deletion
The User can delete their data in several ways.

**Managing Game Progress (Local Data):**
* **Deleting individual entries:** The User can manually delete selected results in the Statistics section.
* **Complete data deletion:** To permanently delete all progress, uninstall the app or clear its data in the Android system settings. This also deletes the coins stored on the device and the tools, themes and ad-free days bought with them. The Developer cannot restore them; they can only be restored from a copy on the User's Google account, if one exists.

**Managing Copies on the Google Account:**
* **Cloud copy (Play Games):** the "Delete cloud copy" button in the App settings (the "Cloud backup" section). Deleting the copy does not affect the progress stored on the device. Play Games data for this game can also be deleted directly at Google: https://support.google.com/googleplay/answer/9130646
* **Android's automatic app backup:** managed in the Android system settings (Google account backup) and in the User's Google Drive.

**Managing Consents (External Data):**
The User can withdraw or change their consents at any time in the App settings, under "Privacy & Terms" (the "Manage" button). This opens the "Privacy & Ads" screen:
* **Ad and analytics consent** — the "Manage Consent" button reopens the CMP form. The button is visible where the form applies (sections 6 and 11).
* **Crash report and performance consent** — choose "I agree" or "I disagree" in the "Stability & Performance" card and confirm with "Save preferences".
Withdrawing consent will immediately stop the transmission of relevant data to partners.

**Advertising Data (Google):**
The User can additionally:
* reset or delete their advertising identifier in the Android system settings (Google ads settings).
* To manage data associated with your Google account, visit: https://myactivity.google.com/

### 6. GDPR (User Consent)
Users in the European Economic Area (EEA), the United Kingdom and Switzerland decide about their own data — this follows from the GDPR and from the corresponding UK and Swiss laws.

The App uses **two separate consent collection mechanisms:**

1. **CMP Form (Consent Management Platform):**
   * Shown to Users in the EEA, the United Kingdom and Switzerland after a short introduction to the game (the tutorial), always before the first ad. It is compliant with the **IAB TCF** standard (version 2.3 or later).
   * The User decides on consent to **storing information on the device** (TCF Purpose 1), which **analytics** and ads depend on, and on **ad personalization**.
   * Analytics (`analytics_storage`) requires consent to Purpose 1. The advertising signals require consent for Google as a vendor plus: `ad_storage` — Purpose 1, `ad_user_data` — Purposes 1 and 7, `ad_personalization` — Purposes 3 and 4. The User can therefore agree to analytics and refuse ad personalization.
   * The App treats no answer, a read error or no connection as a refusal.
   * The CMP form can be reopened with the "Manage Consent" button (section 5).

2. **Introductory Form (Crash reports and performance):**
   * Displayed on first launch, separately from the CMP.
   * The User decides whether to enable **Firebase Crashlytics** (crash reports) and **Firebase Performance** (performance data).
   * This decision can be changed at any time in the "Stability & Performance" card (section 5).

If a User in the EEA, the United Kingdom or Switzerland does not give consent:
* No device identifiers and no data used for ad personalization are sent to Google Firebase or AdMob. Limited ads (section 3A) only require sending the technical data of the ad request, including the IP address.
* Google Firebase may only send anonymized cookieless pings as part of Consent Mode v2, which do not contain data that could identify the user.

**Outside the EEA, the United Kingdom and Switzerland** the CMP form is not shown unless local law requires it (residents of some U.S. states can open an opt-out form themselves — section 11). Analytics and ads, including personalized ads, then run by default. Ad personalization can be limited in the Android settings (section 5). In every country, crash and performance reports stay off until the User turns them on in the introductory form or in Settings.

### 7. Legal Bases and Retention Periods
The table shows for what purpose, on what basis and for how long data is processed.

| Purpose | Data | Legal basis (GDPR) | Retention |
|---|---|---|---|
| Running the game, saving progress, handling purchases | progress, settings, coins, transaction IDs — on the device and in copies on the User's Google account | Art. 6(1)(b) — performance of a contract (Terms & Conditions) | until deleted by the User (section 5) |
| Personalized and non-personalized ads (Google AdMob) | advertising ID, device data, IP address | Art. 6(1)(a) — consent given in the CMP form | according to the policies of Google and its ad partners, which are separate controllers |
| Limited ads shown without consent | technical ad request data, IP address | Art. 6(1)(f) — legitimate interest: funding a free game | according to Google's policies |
| Analytics (Firebase Analytics) | App installation ID, in-game events, approximate location derived from the IP address | Art. 6(1)(a) — consent given in the CMP form | data linked to the identifier: up to 14 months; aggregate statistics without identifiers — no limit |
| Identifier-free measurement (cookieless pings) | events without device identifiers | Art. 6(1)(f) — legitimate interest: aggregate knowledge of how often the App is opened | aggregate statistics only |
| Crash and performance reports (Crashlytics, Performance) | installation ID, crash trace, device model, system version | Art. 6(1)(a) — consent given in the introductory form | up to 90 days |
| Replies to emails and User requests | email address, message content | Art. 6(1)(f) — handling the request; Art. 6(1)(c) for GDPR requests | until the matter is resolved and the limitation period for claims has passed |

**Consent is voluntary — what refusing means.** The App does not require any personal data, and each consent described here is voluntary. Refusing does not block the game. The effects are:
* **no consent in the CMP form** — analytics stays off and ads are limited (not personalized); rewarded ads may then be available less often;
* **no consent to crash and performance reports** — no reports are sent; the game works the same;
* **no Google Play Games connection** — no cloud copy is created. Progress cannot be moved to another device this way, and after uninstalling the App or clearing its data, progress, coins (including purchased ones) and the tools, themes and ad-free days bought with them may be lost. Only Android Auto Backup can then restore them, if it is turned on (section 5);
* **notifications turned off** — the App does not remind the User to play.

The Developer makes no decisions about Users based solely on automated processing. Personalized ads, if the User has consented to them, rely on profiling carried out by Google. The App does not process special categories of data (such as health data) or precise location.

### 8. Transfers Outside the EEA
The services described here are provided by Google (Google Ireland Limited and Google LLC). Data may be sent to the United States and other countries where Google operates servers. The transfer relies on the European Commission's adequacy decision for companies participating in the EU–U.S. Data Privacy Framework and, additionally, on the standard contractual clauses included in Google's terms. For data from the United Kingdom and Switzerland, the basis is the UK Extension to that framework and the Swiss–U.S. Data Privacy Framework respectively.

### 9. User Rights
The User has the right to access their data, have it corrected or erased, restrict its processing, receive it in a portable form, object to processing based on legitimate interest, and withdraw consent at any time (withdrawal does not affect the lawfulness of earlier processing).

* **How to use them:** the User exercises most of these rights directly in the App and in their Google account (section 5). For anything else, a message to the address in section 12 is enough. We reply within one month.
* **A limit that comes from having no server:** the Developer does not know who the Users are and cannot link data held in Google's services to a specific person. Analytics data is tied to a random installation identifier. Uninstalling the App or clearing its data removes that identifier from the device, and data collected earlier expires after the period given in section 7.
* **Deleting data from Firebase Analytics and Crashlytics:** First withdraw consent (section 5) — new data stops being sent right away. A request to delete data collected earlier can be sent to the address in section 12. The App does not show the installation identifier, so the message should include details that help find the installation: the device model, the country, the approximate installation date and the App version. The Developer will delete the data in Google's services if it can be clearly identified. If it cannot, the reply will explain why. Regardless of any request, the data expires after the periods given in section 7.
* **Complaints:** the User may lodge a complaint with the supervisory authority in their country. In Poland this is the President of the Personal Data Protection Office (ul. Stawki 2, 00-193 Warsaw, https://uodo.gov.pl).

### 10. Children
The App is intended for a general audience and is not directed at children under 13. The App does not ask for the User's age and receives no information about it. The Developer does not knowingly collect children's data. Where the law of the User's country sets a higher age for consenting to data processing (16 in Poland, for example), a parent or guardian should decide about the consents described in this policy. A parent or guardian who believes a child is using the App without their knowledge can write to the address in section 12.

### 11. Information for Users in the United States
This section adds to the rest of the policy for residents of the United States. In the United States the ad and analytics consent form does not appear on its own; ads and analytics run by default (section 6).

* **Categories of data from the last 12 months:** identifiers (advertising ID, App installation ID, IP address), information about activity in the App (in-game events), approximate location derived from the IP address, device data, and purchase transaction IDs. Purposes and recipients are described in sections 3, 4 and 7.
* **Selling and sharing data:** The Developer does not sell personal data for money. In some states, showing personalized ads through Google AdMob and its ad partners (section 3A) may be treated as "selling" or "sharing" data, or as targeted advertising. The Developer does not know the age of Users and does not knowingly sell or share the data of people under 16.
* **How to opt out:** Residents of states whose laws provide for it can open Google's form in the App settings, under "Privacy & Terms" (the "Manage" button, then "Manage Consent"), and opt out of the sale and sharing of their data for targeted advertising. After opting out, AdMob shows ads with restricted data processing. In any state, you can also opt out of targeted advertising in the Android system settings by deleting the advertising identifier (Google ads settings). Android then gives apps an empty identifier, and the setting applies to every app on the device.
* **Rights under state laws:** Depending on the state, the User may have the right to access their data, receive a copy of it, have it corrected or deleted, and opt out of the sale of data, of targeted advertising and of profiling. A request sent to the address in section 12 is enough. We reply within 45 days. A refusal can be appealed by replying to the message that contains it. The limit described in section 9 (no server, and Users whose identity is unknown) applies to these requests as well.
* **Equal treatment:** Using these rights does not change how the App treats the User.
* **Automatic signals:** The App is not a browser, so it does not receive or respond to "Do Not Track" or "Global Privacy Control" signals.
* **Sensitive data:** The App does not process it (section 7).

### 12. Contact
For questions about this privacy policy, email us at:
**minigamesforeveryone@gmail.com**

*Tip: put "Privacy" or "GDPR" in the subject line and we'll reply sooner.*
