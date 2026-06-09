# SafeLens Privacy Policy

Last updated: June 10, 2026

SafeLens is built on a simple promise: your browsing stays yours. This policy explains what SafeLens does, what it stores locally, and what it does not collect.

## The short version

SafeLens does not collect, sell, or share your personal data. URL risk analysis happens locally inside your browser. The websites you visit are not sent to a SafeLens backend, analytics service, advertising service, or third-party URL-analysis API.

## What data SafeLens collects

SafeLens does not collect, store, or transmit personal data.

There are no accounts, no sign-ups, no analytics trackers, and no advertising trackers. SafeLens does not create a profile based on your online activity.

## How SafeLens analyzes URLs

When you use SafeLens, the extension reads the URL of the current browser tab and checks it locally using built-in security rules. These checks look for signals such as suspicious domain structure, raw IP addresses, encoded lookalike domains, typosquatting, brand impersonation, and misleading URL authority patterns.

SafeLens uses Chrome navigation events to detect certain misleading URLs, including links where a trusted-looking name appears before the real destination host. This navigation evidence is kept in memory for the current tab/navigation flow so SafeLens can explain the risk accurately. SafeLens does not store your browsing history.

## OpenPhish threat feed

SafeLens compares URLs against a locally cached copy of the public OpenPhish community phishing feed.

To keep this protection current, SafeLens periodically downloads the OpenPhish feed to your browser. Your visited URLs are not sent to OpenPhish. The feed comes to your device, and comparisons happen locally.

## Local storage usage

SafeLens uses `chrome.storage.local` to store the downloaded OpenPhish feed and basic feed-refresh metadata, such as last sync time, sync status, sync error, and feed line count.

SafeLens does not use local storage to store browsing history, personal identifiers, passwords, form contents, analytics events, or advertising data.

## What SafeLens never does

- Sends the URLs you visit to a SafeLens backend
- Sends the URLs you visit to OpenPhish
- Records or stores your browsing history
- Reads page content for analysis
- Reads passwords, payment details, or form entries
- Uses analytics tools or advertising trackers
- Sells your data

## Permissions

SafeLens requests Chrome permissions required to analyze URLs locally, detect misleading navigation patterns, download and refresh the OpenPhish threat feed, and store feed data locally in the browser.

These permissions are used only for SafeLens security features and are not used for advertising, analytics, user profiling, or browsing-history collection.

The extension does not use these permissions to modify webpages, read passwords, collect page content, or track you across the web.

## Third parties

SafeLens does not share your information with third parties.

The only external network activity performed by SafeLens is downloading the public OpenPhish phishing feed so phishing comparisons can happen locally in your browser.

## Changes to this policy

If anything changes about how SafeLens handles privacy, this policy will be updated before that change takes effect.

## Questions

SafeLens is an independent project developed by ANASS NASSIRY. If you have questions about this policy, contact: anassennassiri001@gmail.com
