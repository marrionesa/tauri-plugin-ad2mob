
Problem

On Android, `mapConsentStatus` maps raw `1 -> required` and `2 -> notRequired`.
The Android UMP SDK numbers them the other way around
(UNKNOWN=0, NOT_REQUIRED=1, REQUIRED=2, OBTAINED=3). The iOS numbering
(required=1, notRequired=2) was used on Android.

## Effect

A user outside the EEA/UK/Switzerland gets `NOT_REQUIRED` from the SDK, which the plugin reports as
`"required"`. Every ad request then rejects with `CONSENT_REQUIRED` and no consent form is shown
(there is none for that region), so no ads are ever served outside regulated regions.

## Reproduction

Real Android device, region without GDPR (Mexico), test App ID or real App ID, `isTesting: true`:
`getConsentStatus()` returned `"required"`, `showBanner()` rejected with `CONSENT_REQUIRED`.

## Fix

Swap cases 1 and 2 in `mapConsentStatus` and fix the doc comments. iOS mapper untouched.

## Verification

After the change: `consent-changed {"status":"notRequired"}` and the test banner is displayed.
Tested on a physical Android device (Tauri 2). Not tested on iOS or in the EEA.
