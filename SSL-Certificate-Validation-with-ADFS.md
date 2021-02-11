# Issue with improperly configured ADFS cert chain impacting Android  
## Context  
When you try to authenticate by using the Azure Active Directory Authentication Library (ADAL) for Android or Microsoft Authentication Library for Android (MSAL), Federation sign-in may fail. Specifically, the application triggers an `AuthenticationException` error when it tries to display the login page. In Google Chrome, the STS login page might be called out as unsafe. This issue occurs only on Android devices, for any application that uses ADAL for Android to connect to a Federation server.   

## Sample Error Message
```
E BasicWebViewClient: ERROR_FAILED_SSL_HANDSHAKE:2017-09-29 14:22:24-<GUID>-Received ssl error ver:1.12.0 
Error info:Code:-11 primary error: 3
Certificate: Issued to: CN=*.<sometext>.<some text.com>,OU=<some text>,O=<some text>,C=FR;
Issued by: CN=Symantec Class 3 Secure Server CA - G4,OU=Symantec Trust Network,O=Symantec Corporation,C=US;
```

## Diagnosing Certificate Issues with ADFS Federated Logins
1. Get the URL for the ADFS instance
    * Format is typically a domain with a path ending in `/adfs/ls`
    * Example: `https://sts.contoso.com/adfs/ls`
2. Run a Qualsys SSL Server Test
    * [External Link: Qualsys SSL Test](https://www.ssllabs.com/ssltest/analyze.html)
3. Review the report
    * Did the domain receive a failing grade for any reason?
    * Is the cert chain incomplete?
    * Are there 'Extra Download' certificates?

![A screenshot of an SSL report with certificate chain issues.](https://raw.githubusercontent.com/AzureAD/azure-activedirectory-library-for-android/dev/assets/img/chain_issues.jpg)
![A screenshot of an SSL report.](https://raw.githubusercontent.com/AzureAD/azure-activedirectory-library-for-android/dev/assets/img/extra_download.jpg)

## Mitigating / Resolving SSL Issues with ADFS
- Typically, this issue must be resolved by an IT admin for the affected tenant or domain.
- End-users facing this issue are advised to reach out to their IT admin, providing the relevant Qualsys SSL report to assist in troubleshooting
- If contacting Microsoft, include the same information as appropriate
- For more information, see [MS Docs](https://docs.microsoft.com/en-us/troubleshoot/azure/active-directory/adal-authenticate-android-devices-fail)

## Potential Causes (Continued)
A number of potential SSL issues are captured by `Code:-11 primary error: 3`; the below list outlines common issues.
- Intermediate "Extra Download" Certificates
    * Android does not support downloading additional certificates from the `authorityInformationAccess` field of the certificate. This is true across all Android versions and devices, and for the Chrome browser. Any server authentication certificate that's marked for extra download based on the `authorityInformationAccess` field will trigger this error if the entire certificate chain is not passed from Active Directory Federation Services (AD FS).
- Network Firewalls, Proxies, Packet Filtering Appliances
    * In order to maintain a secure channel while authenticating users, ADAL validates the certificate chain of the [STS](https://en.wikipedia.org/wiki/Security_token_service). If the the chain cannot be validated or is determined to be invalid, authentication is not performed and neither tokens nor credentials are sent over the insecure channel.
    * Proxies such as Charles, Fiddler, and others may be configured to intercept and sniff "secure channel" traffic; this is often accomplished by injecting intermediate certificates into the trust-chain. These certificates are untrusted by default and will not be accepted as a valid link in the trust chain unless installed into the Android device's certificate store**. Consult your IT administrator/personnel as necessary to resolve SSL issues related to proxy configuration or to request the necessary certificate for your device.

>** Note: The exact mechanism for validating certificate trust chains varies across devices, manufacturers, and OS versions. Some users have reported issues when debugging using proxies such as Fiddler; if you have specific questions or feedback on this point, please [file an issue.](https://github.com/AzureAD/azure-activedirectory-library-for-android/issues/new).

## Mitigation
- [Intermediate "Extra Download" Certficates](https://support.microsoft.com/en-us/help/3203929/using-adal-to-authenticate-from-android-devices-fails-if-additional-ce)