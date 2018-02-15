In certain scenarios, ADAL may generate a `BROKER_AUTHENTICATOR_NOT_RESPONDING` error.  This is rooted in a failure for the application to communicate with the broker application (Microsoft Authenticator or Company Portal) due to OEM limiting inter-app communication.  

If you experience this issue, please raise a [Github issue](https://github.com/AzureAD/azure-activedirectory-library-for-android/issues) describing the conditions that led to the error, device, Android version, and any logs.  Below we have outline temporary workarounds for certain OEMs, and will continue to update this wiki. 

## Symptom

The bound service is responsible for doing interactive and silent auth for ADAL in brokered scenario. If this communication between ADAL and brokers fails, ADAL will return `BROKER_AUTHENTICATOR_NOT_RESPONDING` back to the app. In silent authentication scenarios, this results in a failure to get a token. In interactive authentication scenarios, this will result in the returning an error even before the user sees a prompt.

## Impacted Devices

Huawei devices have been found to be susceptible to this issue. The Huawei  teams has allow-listed Microsoft broker apps, which should resolve the issue for these devices. 

If the allow-list does not resolve the issue your experience the issue on a new OEM, please open a [Github issue](https://github.com/AzureAD/azure-activedirectory-library-for-android/issues) with the conditions that led to the error, device, Android version, and any logs. 

## Workarounds 

For most users, simply uninstalling and reinstalling the Microsoft Authenticator and Intune Company Portal application on the device.  

Certain OEMs allow end users to limit the operating system's ability to launch secondary apps. For example, Huawei allows end users to limit `AUTO-START` in apps.  Verify the Microsoft Authenticator or Intune Company Portal are not marked as `Blocked` or `Deny`. 

**Vivo:** End users experiencing issues with Vivo devices may find updating certain settings resolves this issue. Specifically, go into `Settings`>`More Settings`>`Permission Management`> Select the `Permission` tab > `Autostart` > `Startup` > Enable for Intune Company Portal or Microsoft Authenticator. 

## Next Steps

There is a [bug filed on Android](https://developer.android.com/studio/debug/bug-report.html#bugreportdevice) which is tracking the issue and are in communication with Google to investigate. We're also working closely with Microsoft apps to identify root causes and workarounds for other OEMs.  

We understand that this issue is impacting consumers. We are actively pursue device manufacturers that we have reported issues with until we have a reliable solution for this problem. We are also prototyping alternatives to the bind service that will function correctly on all devices.

Until there is a resolution, please continue to file [Github issues](https://github.com/AzureAD/azure-activedirectory-library-for-android/issues) describing the issue.  Also consider reporting any repro or customer problems to the [Android bug tracking system](https://developer.android.com/studio/debug/bug-report.html#bugreportdevice), add an update [the Google bug](https://issuetracker.google.com/issues/70349237).  
