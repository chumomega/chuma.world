---
layout: page
title: DoodleClue — Privacy Policy
permalink: /doodleclue/privacy/
---

*Last updated: December 2026*

## Summary (plain English)

DoodleClue is a doodle-guessing game. It needs to send the drawings you make inside the app to an AI vision model to guess what they are. Beyond that, it collects effectively nothing about you.

- **No account.** You don't create a login.
- **No tracking.** No analytics, no third-party SDKs, no advertising IDs.
- **No personal data on our servers.** We don't have a user database.
- **Payments** are handled entirely by Apple via the App Store.

## What we send off your device, and where

When you tap **Guess**, DoodleClue sends:

- The current doodle (a PNG of your drawing, max 512×512)
- A fixed text prompt asking the AI to name what the drawing depicts

That request goes to a **Cloudflare Worker** operated by Okoro Tech Consulting LLC, which forwards it to **Anthropic** (makers of the Claude AI model) and returns the three guesses to your phone. Anthropic's handling of the request is governed by their [Privacy Policy](https://www.anthropic.com/legal/privacy) and [Usage Policies](https://www.anthropic.com/legal/aup). Per Anthropic's commercial terms, API inputs and outputs are not used to train Anthropic's models.

No part of the request includes your name, email, device ID, IP address, or any other identifier beyond what is automatically present in a standard TLS connection.

## What stays on your device

The following are stored locally on your iPhone in standard iOS `UserDefaults` and never leave the device:

- Your free-tier usage count for the current calendar month
- Whether you have completed the one-time onboarding
- Streak count

Uninstalling the app clears all of this.

## Payments and subscriptions

Subscriptions are processed through **Apple's App Store**. We never see your credit card, Apple ID, or billing address. Apple tells our app whether you have an active entitlement — nothing more. Apple's handling of payment data is governed by their [Privacy Policy](https://www.apple.com/legal/privacy/).

## Children

DoodleClue does not collect data from anyone, so it does not knowingly collect data from children. The app is rated appropriately for all ages but no account or profile is ever created.

## Data retention

We do not store any data about you on our servers. Cloudflare and Anthropic may log request metadata (timestamps, response codes) for operational purposes per their respective policies; we do not retain copies.

## Changes to this policy

If this policy changes materially, the "Last updated" date above will reflect it and the in-app Settings will link to the current version.

## Contact

Questions? <a href="mailto:chuma@okorotechconsulting.com?subject=DoodleClue%20Privacy">chuma@okorotechconsulting.com</a>

DoodleClue is a product of **Okoro Tech Consulting LLC**.
