# StopDoomScrolling — Privacy Policy

**Effective date:** 2026-05-18

StopDoomScrolling ("the app," "we," "us") is a personal screen-time
self-limitation tool for adults. This policy describes what the app
does with your information.

## Summary

- **We do not run any servers.** There is no StopDoomScrolling cloud
  account, no telemetry pipeline, no analytics SDK.
- All app data — chat history with the in-app coach (Pip), goals,
  daily intentions, memory items, app rules, daily notes — lives on
  your device only.
- The app talks to **Anthropic's Messages API** (`api.anthropic.com`)
  using **your own Anthropic API key**, which you paste into the
  app's Settings. We never see this key; it is stored only in your
  device's Keychain.
- The Family Controls authorization, the apps you choose to limit,
  the time-of-day windows, and the limit values are all configured
  and modifiable only by you on this device.

## What data the app handles

### Stored on your device

The following are written into the device-local SwiftData store and
the App Group container (`group.com.johannes.stopdoomscrolling`):

- App rules you create (which apps you've chosen to limit, your
  daily-minute limits, your interruption interval, and any time-of-
  day window).
- Goals and daily intentions you set ("what's today actually about").
- Daily todos you check off.
- Chat history with Pip (your messages plus Pip's replies).
- Memory items — short notes about you that you let Pip save, and
  short auto-generated session summaries.
- Daily notes — Pip's short once-per-day reflection.

The SwiftData store is excluded from iCloud and Finder backups by
default so this content does not leave the device through Apple's
automatic backup channels.

### Transmitted to Anthropic

When you chat with Pip, or when the app generates a shield blurb or
daily note, the app makes a network call to Anthropic's Messages
API using your own API key. The request body contains:

- A system prompt describing Pip's persona, voice rules, and the
  current chat context — including your active goals, recent chat
  summaries, derived patterns of use, and what you chose to save in
  the "what I know about you" memory section.
- The recent (up to 20) messages of the current chat.
- (For shield blurbs and daily notes) the same context plus a
  trigger asking for the appropriate output shape.

Anthropic's handling of these requests is governed by their own
[Privacy Policy](https://www.anthropic.com/legal/privacy) and the
terms of your Anthropic account. We do not have access to or
control over Anthropic's logs.

### Family Controls authorization data

The Family Controls framework requires you to authorize the app
to monitor and shield apps on your device. We use this
authorization to:

- Present the system app picker so you can choose which apps to
  limit (we receive an opaque selection token, not a list of app
  names or bundle identifiers).
- Schedule DeviceActivity monitoring events at your chosen
  thresholds.
- Apply ManagedSettings shields to apps you've already chosen,
  when you've reached a threshold you set.

We never transmit selection tokens, Family Controls auth state,
or usage time data off the device.

## What we do not do

- We do not use analytics SDKs, crash reporters, ad networks,
  attribution networks, fingerprinting, or any third-party
  tracking.
- We do not sell or share your data.
- We do not provide a parent-side or manager-side interface.
  StopDoomScrolling is voluntary and individual — only you
  configure your own limits on your own device.
- We do not collect age, gender, location, contacts, photos,
  health data, calendar, or any data outside what is listed
  above.

## Children's privacy

The app is intended for adults. We do not knowingly collect data
from children under the age applicable in your jurisdiction. If
you are not legally an adult, please do not use the app.

## Permissions the app requests

- **Family Controls** — required for the core blocking
  functionality.
- **Notifications** (optional) — for the morning and evening
  coaching prompts, which you opt into in Settings. No
  notifications are sent for re-engagement (e.g., "your block
  ended" or "your limit reset").

You can revoke either permission at any time in iOS Settings.

## Data retention and deletion

- Chat messages older than 90 days are automatically pruned from
  your device.
- Memory items are capped at 30 unpinned entries (oldest dropped
  first); session summaries are capped at 10.
- You can wipe all chat history at any time from Settings →
  "Wipe local Pip chat history."
- Uninstalling the app removes all on-device data.

## Changes to this policy

If we change this policy, the updated text will be published at
this URL with a new effective date. Material changes affecting
how data is handled will also be mentioned in the next app
update's release notes.

## Contact

For questions about this policy, contact: **hoards-escapee00@icloud.com**
