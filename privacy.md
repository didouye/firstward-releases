---
title: Privacy Policy — Firstward
lang: en
permalink: /privacy/
---

# Firstward Privacy Policy

*Beta version — last updated: December 8, 2026* · [Version française](/confidentialite/)

Firstward is a personal assistant that runs **on your Mac**. It reads the sources you connect (email, calendar, Slack, meetings) to turn them into tasks. One principle drives this policy: **your content stays on your devices**. We, the publisher, do not receive it.

## 1. Who we are

Firstward is published by **AppInS**, a French simplified joint-stock company (SAS), 83 avenue des Deux Châteaux, 77600 Guermantes, France, SIREN 882 808 751 ("we").
Contact for any question about your data: **privacy@firstward.app**.

## 2. What stays on your devices (and we never see)

The following data is processed **only on your Mac**, in an encrypted database whose key is stored in the macOS Keychain:

- the emails, calendar events and Slack messages you choose to connect;
- your meeting audio and transcripts (audio is encrypted, then deleted by default after transcription);
- your tasks, notes, summaries and settings;
- the sign-in credentials for your accounts (stored in the macOS Keychain).

The artificial intelligence (language models, transcription) runs **locally** on your Mac.

**iPhone sync.** Your Mac and iPhone talk either directly over your local network or through a mailbox in **your own iCloud** (Apple's CloudKit private database). Data is **end-to-end encrypted** with a key created during pairing: neither Apple nor we can read it.

## 3. Services you connect with your own accounts

At your request, and with your own credentials, Firstward connects to:

- **Google (Gmail, Google Calendar)**;
- **Slack**;
- **your email provider** (IMAP);
- **Apple Calendar** (through macOS permissions).

Data received from these services is processed on your Mac and never sent to our servers. You can disconnect a service at any time in Settings; its access tokens are then deleted.

**Google user data.** Firstward's use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. This data is used only to show and organize your tasks in Firstward; it is not sold, not used for advertising, not used to train general-purpose AI models, and not read by humans unless you explicitly agree to it for a diagnosis you request.

**Online AI fallback (optional).** If you turn it on, category by category, Firstward may send content to **Anthropic (Claude)** using **your own API key** when the local model is not enough. The request goes directly from your Mac to Anthropic, under your agreement with Anthropic; it does not go through us. Each request is flagged and recorded in the local outbound log, which you can view in the app. This fallback is off by default.

## 4. What we receive

We only receive **technical information, without any content** (never the text of a task, email, message or transcript):

| Data | Purpose | Provider | Legal basis |
|---|---|---|---|
| Anonymized usage statistics (screens opened, features used, durations, counts) | Improve the product | TelemetryDeck (EU) | Consent, which you can change at any time |
| Crash reports (technical trace, Mac model, macOS and app version) | Fix bugs | Sentry | Consent, which you can change at any time |
| Beta invitation email address | Run the beta (TestFlight) | Apple | Performance of the beta program |
| Support conversations | Help you | Discord, email | Legitimate interest |
| A diagnostic you choose to send | Solve your issue | — | Consent, each time |

Statistics and crash reports are filtered **on your device, before anything is sent**, to remove any content and any direct identifier. You can turn them off in Firstward's settings; you are asked about this at installation.

**Technical downloads.** To work, Firstward downloads its updates from GitHub and its AI models from Hugging Face. As with any download, these services see your IP address; no personal data is sent to them.

## 5. Retention

- Data on your devices: as long as you decide; deleting it or uninstalling Firstward erases it.
- Usage statistics and crash reports: 13 months at most.
- Beta data (invitation email, support conversations): until the end of the beta, then 3 months.

## 6. Meeting recording

Firstward can record and transcribe your meetings, **never silently**: a visible indicator stays on, and a message to inform participants is offered to you. **You are responsible for informing participants and obtaining their consent** where the law requires it. Audio and transcripts stay on your Mac.

## 7. Your rights

Under the GDPR, you have the right to access, rectify, erase, restrict, object to and port the data we hold (section 4). Write to us at **privacy@firstward.app**. The data in section 2 is on your devices and under your sole control.

You can lodge a complaint with the French data protection authority, the **CNIL** ([cnil.fr](https://www.cnil.fr)), or your local authority.

## 8. Transfers outside the European Union

Some providers (Sentry, Apple, Discord, and Anthropic if you turn on the fallback) may process data outside the EU. These transfers rely on the European Commission's standard contractual clauses or on the EU–US Data Privacy Framework.

## 9. Children

Firstward is not intended for people under 15.

## 10. Changes

We will let you know in the app about any significant change to this policy.
