It has been bought to our attention that ADAL is regularly failing to communicate with its bound service running in the broker on certain devices. A similar problem was diagnosed and fixed earlier this year with OnePlus devices and at that time the problem was believed to be limited to those devices.

## Symptom

A bound service is responsible for doing interactive and silent auth for ADAL in brokered scenario. If this communication between ADAL and brokers fails, ADAL will return BROKER_AUTHENTICATOR_NOT_RESPONDING back to the app. In silent authentication scenario this would just result in failure to get a token. In interactive authentication scenarios where the app is trying to launch a webview, this will result in the acquireToken call returning an error even before the user sees a prompt.

## Current State

Recently, we have been investigating this issue on some Huawei Chinese region devices where this call always fails. This was found to be a problem with a custom setting in these devices. We are working closely with the Huawei team and have asked them to whitelist Company Portal and Authenticator from this custom policy. These changes should be in effect soon.

Similar problems have been reported on other device models. We are working on narrowing down all device models this problem exists on and a generic solution to ensure best end user experience.

We have filed a bug on Google (https://developer.android.com/studio/debug/bug-report.html#bugreportdevice ) to track this with them.

## Next Steps

We understand that this issue is impacting consumers and also affecting store ratings for our apps. We plan to actively pursue all our device manufacturers and Google to get a reliable solution for this problem. Till then, if you have a repro or have a customer who has a repro ask them to file bugreport(https://developer.android.com/studio/debug/bug-report.html#bugreportdevice) and update the Google bug here(https://issuetracker.google.com/issues/70349237)
