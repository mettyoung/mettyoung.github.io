---
layout: page
title: Deconstruct Chinese Privacy Policy
permalink: /deconstruct-chinese/privacy/
description: Privacy policy for the Deconstruct Chinese Android app.
---

**Effective 22 December 2026**

This privacy policy explains how the Android app **Deconstruct Chinese** (package `com.mettyoung.deconstructchinese`, "the app") handles your information. The app is developed by Emmett Young (Mettyoung), based in Singapore ("we", "us").

## The short version

- There is no account or login.
- There are no ads, and we do not use advertising or analytics SDKs.
- Your saved words, word counts and settings are stored on your device, not on our servers.
- Text you submit for translation is sent through our service to an AI model (Alibaba Cloud's Qwen) to produce the translation. We do not store it.
- To prevent abuse, we check that the app is genuine and limit how much each IP address can translate in a day.
- We do not sell your data or share it for advertising.

## What the app does

Deconstruct Chinese helps you learn Chinese. You type text to translate, and the app breaks the result down into its vocabulary. You can "watch" words; the app keeps a count of how often each watched word comes up and shows them in a Vocab Watchlist ranked by that count.

## Information stored on your device

The app stores the following on your device:

- your Vocab Watchlist;
- the frequency counts for watched words; and
- your settings, such as Simplified or Traditional Chinese.

This data is not uploaded to us. If backup is turned on for your device, Android may include it in the backup kept in your own Google Account; we have no access to that backup. Without a backup, it will be lost if you uninstall the app or change phones. You can delete it from your device at any time by clearing the app's data in Android settings or by uninstalling the app, and manage backups in your Google Account settings.

## Text you submit for translation

When you ask the app to translate text, that text is sent over an encrypted (HTTPS) connection, solely to generate the translation and vocabulary breakdown shown to you. It passes through:

1. our own translation service, which runs on **Cloudflare**;
2. **OpenRouter**, which routes the request to the AI model; and
3. **Alibaba Cloud**, which runs the Qwen model that produces the translation.

We do not store this text. Our service records only technical details of a request, such as the length of the text, whether it succeeded and how long it took. Each company processes the data under its own terms and privacy policy: [Cloudflare](https://www.cloudflare.com/privacypolicy/), [OpenRouter](https://openrouter.ai/privacy) and [Alibaba Cloud](https://www.alibabacloud.com/help/en/legal/latest/alibaba-cloud-international-website-privacy-policy).

Please do not submit sensitive personal information (for example, passwords, ID numbers, financial or health details) for translation.

## Preventing abuse

To keep the service available and stop others from misusing it:

- **IP address.** Our service uses your IP address to limit the number of requests and the amount of text translated each day. For the daily limit, we keep only a character count linked to your IP address, and delete it after the day ends. We do not use your IP address to identify you or to work out your location.
- **App and device check.** The app uses the **Google Play Integrity API** to confirm that it is the genuine app, installed from Google Play, on a genuine Android device. Google processes information about the app, your device and your Google Play licence for the app, along with a code calculated from the request that does not contain your text. We receive only the result of the check. If it fails, our service records the reason, without your IP address or text. See the [Google Privacy Policy](https://policies.google.com/privacy).

## In-app purchases

We plan to offer optional in-app purchases (such as a subscription or a one-time lifetime unlock) through Google Play Billing. Payments are handled entirely by Google; we never receive your card or payment details. Google may share with us the purchase status and order information needed to give you access to what you bought. Google's handling of your information is described in the [Google Privacy Policy](https://policies.google.com/privacy).

## What we don't do

- We don't require an account or collect your name, email or contact details through the app.
- We don't show ads or use advertising or analytics SDKs.
- We don't sell your data or share it for advertising.

## Children

The app is not directed at children; its target audience is adults aged 18 and over. We do not knowingly collect personal information from children. If you believe a child has provided personal information through the app, please contact us and we will help address it.

## Security

Text sent for translation is transmitted over encrypted HTTPS connections. Data stored on your device is protected by your device's own security, so we recommend keeping your device locked and up to date.

## Changes to this policy

We may update this policy from time to time, for example when new features such as in-app purchases launch. Changes will be posted on this page with a new effective date.

## Contact

If you have any questions about this policy or the app, please email [mail@mettyoung.com](mailto:mail@mettyoung.com).
