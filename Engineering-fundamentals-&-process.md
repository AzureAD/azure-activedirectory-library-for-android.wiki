## Overview
ADAL SDKs follow semantic versioning and  major/minor releases are published twice per year. These releases go through the following phases and rough timelines. A feature could be included in a release or not dependent on the complexity and integration of the feature.
- Planning: 2 weeks
- Development: 14 weeks
- Integration testing and sign-off:         
- Ring 0: 3 weeks         
- Ring 1 & 2: 3 weeks 
- Developer documentation: 2 week 
- Communication: 0.5 week
- Public Distribution: 0.5 week

ADAL SDK maintenance patches are typically released once per month (unless urgent fixes are required ASAP), these include live site issues and security fixes for the currently supported released versions. 

![Release Cadence](https://github.com/aashiman/Scratch/blob/master/DevExSDKReleaseCadence.jpg?raw=true)

## Planning
If you want to look at our current backlog and/or determine when a particular feature is planned to be released, you can look at our current roadmap [here](https://github.com/AzureAD/azure-activedirectory-library-for-android/wiki/Mobile-Roadmap)

If you would like to make a feature request, please submit your request via GitHub issue.

## Development
Current feature release being worked based on calendar dates is available here.

## Integration Testing
ADAL release process follows the Ring cadence and goes through the below internal rings before the SDK is made publically available to the broader community:

### 1st Ring
ADAL engineering team builds the Outlook mobile and OneDrive apps with the latest SDK and validates the apps launch with an in place replacement of the latest SDKs. This is in addition to our internal testing of the SDKs: via regular automation and manual test passes, using the topologies and accounts as below:   
- Test using accounts in our labs
- Test using actual customer accounts where available
- Build partner app with latest SDK and smoke test.  

### 2nd Ring – EMS regression sign-off
Intune Company Portal and MSAuthenticator teams sign-off on the new version of the SDK

### 3rd  Ring  - MS dogfood and/or end-user flighting
At least one of the below is done and the in-flight duration is dependent on the risk involved with the changes in the SDK release:
- MSFT employee dogfood For example, MS Authenticator and Company Portal apps are released to the iOS and Android app stores via TestFlight and beta releases.
- Outlook and OneDrive take the latest SDK and put it into their MSFT dogfood program. This gives us broader confidence that we’re not releasing a regression to a customer.
- Actual customer beta testing: we work with affected customers to test flight any fixes. As customer configurations can be complex, the best test is the customer environment.

## Release & Communication
DevEx team releases the SDK to partners once internal ring sign-off is achieved.
