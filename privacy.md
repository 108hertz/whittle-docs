# Privacy Policy

**Effective date:** January 1, 2027

Zeromade was called Whittle before version 2.0.0.

Zeromade ("the app", "we") is built around a simple principle: **your work stays on your device unless you share it.** There are no accounts, no cloud sync, and no servers of ours that can read the apps you build.

To keep the app working we do collect a small amount of **anonymous usage and crash data**. This policy explains exactly what that is, what it is not, and who receives it.

## The short version

| | |
|---|---|
| **Your apps, their code and their data** | Stay on your device. If you share an app with a link, we keep an encrypted copy that we can't read for 7 days. |
| **Anonymous usage & crash data** | Collected via Google Firebase, so we can see which screens are used and fix crashes. |
| **Accounts, names, email, contacts, location, ads** | Not collected. No advertising, no data selling, no user profiling. |
| **Camera, microphone, location** | Only for apps you add, and only after you allow it for that app. Zeromade never sends any of it to us or anywhere else. |

## What stays on your device

Everything you create in Zeromade — the apps you build or import, their code (HTML, CSS, JavaScript), any data those apps save, your library, and your settings — is stored **locally, in the app's private storage**. We never see it. Only an app you choose to share with a link is uploaded, encrypted (see [Shared links](#shared-links)).

Because your work lives only on your device:

- Deleting the app deletes your apps and their data.
- We cannot recover your data for you, because we never had it.
- To move your work to another device, export or share it yourself.

The apps you install are served to Zeromade's built-in viewer by a **local-only preview server running inside the app** (`127.0.0.1`). It is not reachable from the internet and sends nothing anywhere.

## Camera, microphone and location {#camera-microphone-location}

Zeromade itself never uses your camera, microphone or location. **Apps you add** can ask for them through the same standard web features a website uses, and Zeromade stands in between:

- **You decide, per app.** The first time an app asks, Zeromade asks you first, naming the app and what it wants. Your answer is remembered for that app only: allowing one app never lets another one in. If you allow it, your device may then ask once whether Zeromade itself may use it.
- **Only while the app is open.** Location is "while using the app" only, and Zeromade never asks your device for background location. When an app leaves the screen, Zeromade also stops its camera, microphone and location access until you return to it. While an app is using one of them, a small indicator shows at the top of the screen.
- **Change your mind any time** in **Settings → Permission Center**, on the app's own page (hold the app, then tap **Permissions**), or by turning access off for Zeromade as a whole in your device's settings.

**Zeromade never sends camera images, microphone audio or your location to us or anyone else.** It passes them only to the app that asked, inside Zeromade's viewer on your device.

**What Zeromade stores, on your device only:** your answer for each app and permission (allowed or not, and when), and a short usage log — when each use started and ended, keeping roughly the last 50 per app and permission — which is what the Permission Center shows. Neither is sent to us. Deleting an app deletes its answers and log with it; uninstalling Zeromade deletes everything.

**What an app does with the access you grant is up to that app.** Apps you add are third-party content — whether you wrote them, an AI did, or someone sent them to you — and we don't review them. Like any web page, an app you allow can send what it receives over the internet if its code does so. Only allow apps you trust.

## What we collect

### Usage analytics (Google Analytics for Firebase)

Zeromade uses Google Analytics for Firebase to understand how the app is used in aggregate — which screens people reach, and whether a release broke something. It is tied to a randomly generated **app instance ID**, not to you.

What is recorded:

- **Screen views** — the name of the screen you navigate to (for example "Library", "Create", "Settings"). Screen names only; never the contents of your apps.
- **Notification events** — when a campaign notification from us is received or opened, together with the in-app destination it points at.
- **Standard Firebase events** — first open, app updates, session starts and session length.
- **Device and app context** collected automatically by the Firebase SDK — device model, operating system version, app version, language, and an approximate country or region derived from your IP address.

We do **not** set any custom user properties, and we do not collect an advertising identifier. Zeromade does not ask for App Tracking Transparency permission on iOS, does not track you across other apps or websites, and shows no ads.

### Crash reports (Firebase Crashlytics)

When Zeromade crashes or hits an internal error, Crashlytics files a report so we can fix it. A report contains the stack trace, the app and OS version, device state at the time of the crash, a randomly generated Crashlytics installation ID, and Zeromade's own recent warning and error log lines as breadcrumbs.

Those breadcrumbs are diagnostic messages written by Zeromade, not your content. They can, however, mention the internal identifier or storage path of an app you installed, or repeat an error message produced by that app's own JavaScript. Crash reports never include the code of the apps you build, the data they store, or the prompts you write.

### Push notifications (Firebase Cloud Messaging)

If you allow notifications, your device registers with Firebase Cloud Messaging and receives a **registration token** from Google, so we can send occasional announcements about the app. The token identifies a device installation, not a person; we do not upload it to any server of ours, and we do not build audiences from it. Campaign notifications are sent to everyone (or to a broad segment), never to an individual.

Notifications that **apps you build** schedule are a separate thing: those are local reminders delivered by your device's own operating system. No servers are involved and nothing leaves your device. You can revoke the notification permission at any time in system settings.

### Turning it off

There is currently no in-app switch to disable analytics or crash reporting. Uninstalling Zeromade stops all of it. If you would like data associated with your installation deleted, [contact us](#contact) — see [Your rights](#your-rights) below for what we can and cannot do with pseudonymous data.

## What we never collect

- No name, email address, phone number, or account of any kind — there is no sign-up.
- No precise location, contacts, photos, calendar, or microphone data.
- No camera images, microphone audio or location from the apps you add — those go only to the app you allowed (see [Camera, microphone and location](#camera-microphone-location)).
- No contents of the apps you build, the prompts you write, or the data your apps store. An app you share with a link reaches us encrypted, so we can't read it (see [Shared links](#shared-links)).
- No advertising ID, no cross-app or cross-site tracking, no ad networks.
- We do not sell or share personal information, and we do not use your data to train AI models.

## Other services, and when they are used

### AI assistants you choose

Zeromade can hand an app-building prompt to a third-party AI chat assistant you already have (for example ChatGPT, Claude, Gemini, Perplexity, Copilot or Poe) and let you paste the result back. If you use this workflow, the prompt and any code you share are sent to that service **by you, through their app**, under **their** terms and privacy policy. We do not operate, control, or receive anything from them.

### Feedback form

"Send feedback" opens a Google Form in your browser. Whatever you type there — including any contact details you choose to give — is submitted to us through Google Forms and governed by Google's privacy policy. Please don't include passwords or API keys.

### Explore

When you open Explore, Zeromade downloads its list of ready-made apps from our website, **zerobeat.space**, at most about once a day. If you preview or add one of those apps, Zeromade downloads it from there too. These downloads carry no identifier and nothing about you or your apps. As with any website, our hosting provider, Cloudflare, receives your IP address to deliver the files.

### Shared links {#shared-links}

When you share an app, you choose between creating a link and sending a file. If you send a file, nothing is uploaded to us.

If you choose **Create link**, Zeromade encrypts a copy of the app on your device and uploads it to our storage on **zerobeat.space**, run by Cloudflare:

- **What is in it:** the app's code, name and icon. The data you saved in the app is not included, but anything written into the app's own code is.
- **Who can open it:** anyone who has the link. The key that decrypts the app is part of the link and is never sent to our server, so we can't read the file.
- **How long:** the copy is deleted automatically after 7 days. To have it deleted sooner, [contact us](#contact) with the part of the link before the **#**.
- **What else we receive:** nothing that identifies you. Cloudflare receives your IP address to carry the upload, and the IP address of anyone who opens the link. It may also be used briefly to limit too many uploads in a row.

If someone reports a shared app to us, their email contains the whole link, so we can then open that app to check it.

### Apps you install

An app you build or import runs in a sandboxed web view and can make its own network requests if its code does so. Zeromade does not monitor, proxy, or log that traffic — but it also cannot vouch for it. Review code from an AI or a third party before installing it. If you let an app use your camera, microphone or location, the same goes for what it does with them — see [Camera, microphone and location](#camera-microphone-location).

### Summary

| Service | When it's used | What it receives |
|---|---|---|
| Google Analytics for Firebase | Always, while the app runs | Anonymous usage events, device/app context, approximate region from IP |
| Firebase Crashlytics | On a crash or internal error | Stack trace, device state, app log breadcrumbs, installation ID |
| Firebase Cloud Messaging | If you allow notifications | A device registration token |
| zerobeat.space (hosted by Cloudflare) | When you open Explore, or preview or add a downloaded app | Your IP address and which file is requested |
| Shared links on zerobeat.space (hosted by Cloudflare) | Only if you create a link to share an app, or open one | The encrypted app, and the IP address of whoever creates or opens the link |
| Google Forms | Only if you send feedback | Whatever you write in the form |
| External AI assistants | Only if you use the AI workflow | Whatever you yourself share with them |
| Google Play / Apple App Store | Installing and updating the app | Governed by Google's and Apple's own policies |

## Where the data goes, and for how long

Analytics and crash data are processed by **Google LLC** as our service provider, on Google's infrastructure, which may include servers outside your country. Google's handling is described in the [Firebase privacy documentation](https://firebase.google.com/support/privacy) and [Google's privacy policy](https://policies.google.com/privacy).

- Analytics data is retained for the period set on our Firebase project, following Google's default retention for app-instance data.
- Crash reports are retained by Crashlytics for approximately 90 days.
- Apps shared with a link are stored by Cloudflare, possibly on servers outside your country, and deleted after 7 days.
- Aggregated, non-identifying statistics may be kept longer.

If you are in the EEA or the UK, our legal basis for collecting anonymous usage and crash data is our **legitimate interest** in keeping Zeromade stable and improving it (Art. 6(1)(f) GDPR). When you create a link, we store the encrypted app in order to provide the sharing you asked for (Art. 6(1)(b) GDPR).

## Your rights

Depending on where you live, you may have the right to access, correct, delete, or object to the processing of your personal data, and to lodge a complaint with your data-protection authority.

Please note that everything described above is **pseudonymous**: it is tied to a random installation identifier, and we have no way to connect it to you as a person, so we usually cannot locate "your" records from an email address alone. If you contact us with the details of your installation we will do what we can, and you can always stop all collection by uninstalling the app.

## Children's privacy

Zeromade is not directed at children under 13 (or the equivalent minimum age where you live), and we do not knowingly collect personal data from them. If you believe a child has provided us with personal data, contact us and we will delete what we can.

## Changes to this policy

If Zeromade's data practices change, we will update this policy and its effective date before the change ships. Material changes will also be noted in the app's release notes.

## Contact

Questions about this policy, or a privacy request: **1008hertz@gmail.com**, or via our [Support page](support.html).
