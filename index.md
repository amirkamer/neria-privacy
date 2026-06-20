# Privacy Policy — Neria Release

**Last updated:** 2026-04-29

This privacy policy describes how the *Neria Release* Android app
(`com.neria.release`, "שחרורון נריה") handles your data. The app exists for
parents of *אולפנת בני עקיבא נריה* to submit early-release requests on the
school's existing form at https://rishum.app/neria/e.

The app is published by **Amir Kamer** (`amirka@checkpoint.com`).

## What data the app handles

| Data | Where it's stored | Where it's sent |
|---|---|---|
| Parent national ID | On your device only, encrypted with Google Tink AEAD | The school's release form at `rishum.app/neria/e` when you submit a request |
| Child national ID | On your device only, encrypted with Google Tink AEAD | Same as above |
| Child name | On your device only, encrypted with Google Tink AEAD | Same as above |
| Release date, time, reason | On your device only, in volatile memory until submission | Same as above |
| OTP SMS code | Read once via Google's SMS User Consent dialog when you tap *Allow*. Never stored. | Submitted back to the school's form for verification |

The app does **not**:

- Send your data to any third party other than the school's release-form endpoint.
- Use advertising, analytics, tracking, or crash-reporting SDKs.
- Read your contacts, location, photos, or any other SMS messages.
- Store the OTP — the code is read in-memory and discarded after submission.
- Sync anything to the cloud.

## Permissions the app requests

| Permission | Why |
|---|---|
| `INTERNET` | The app loads the school's release form in a hidden WebView. |
| `POST_NOTIFICATIONS` (Android 13+) | A local notification confirms the release was approved. Optional — you can deny it and the app still works. |

The app does **not** request `RECEIVE_SMS`. OTPs are delivered via Google Play
Services' [SMS User Consent API](https://developers.google.com/identity/sms-retriever/user-consent/overview):
when you submit a release request, the app asks Google to listen for the next OTP
SMS. When it arrives, Android shows a system dialog with the SMS contents and an
*Allow* / *Deny* button. The app only sees the SMS if you tap *Allow*, and only
that one SMS — no other messages.

## On-device encryption

Your stored parent ID, child ID, and child name are encrypted at rest using
[Google Tink AEAD](https://developers.google.com/tink) with a master key bound to
your device's hardware-backed Android Keystore. The plaintext only exists in memory
while a request is being submitted.

## Data retention

- Encrypted settings (parent ID, child ID, child name): stored on your device until
  you uninstall the app or clear its data from Android Settings.
- OTPs: never persisted — read once, used once, discarded.
- Release requests: not retained by the app after submission. The submission itself
  goes directly to the school's form, which has its own retention policy.

## Children

This app is intended to be used by **parents** to submit forms about their children.
The child's name and ID are entered by the parent into form fields the school
operates. The app does not collect data directly from children.

## Changes to this policy

If this policy changes materially, the app's release notes on Google Play will note
the change.

## Contact

For questions or data-deletion requests, contact `amirka@checkpoint.com`.
Uninstalling the app from your device permanently deletes all stored data.
