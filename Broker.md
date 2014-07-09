## Overview
Broker helps to use SSO cookie for work place joined user. After device joined and obtained certificate from device enrollment, account will be created inside the AccountManager. Apps using ADAL will have option to use Broker user or skip it. Persistent SSO cookie will be created inside the AccountManager for this account. Apps chose to use Broker user will use SSO cookie to get token. Apps need to register special redirectUri at portal in order to validate the app for broker. 

## How to Install
Broker part will be available through AccountManager. It will be delivered with another app. Details will be added here.

## How to Use
Update AndroidManifest.xml file in your project to specify permissions for AccountManager.
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.MANAGE_ACCOUNTS" />
<uses-permission android:name="android.permission.USE_CREDENTIALS" />
```

Update Broker packagename and signature(it will be provided here).
```java
AuthenticationSettings.INSTANCE.setBrokerSignature(BROKER_SIGNATURE);
AuthenticationSettings.INSTANCE.setBrokerPackageName(BROKER_PACKAGE_NAME);
```

Get redirectUri for your app. You need to set for debug and release key. You can use powershell script brokerRedirectPrint.ps1 to print your broker redirectUri. You can also use getRedirectUriForBroker method in AuthenticationContext to print the uri. It will be related to your packagename. Signing keys are related to your android key store files.

Your app can skip the broker with:
```java
AuthenticationSettings.INSTANCE.setSkipBroker(true);
```

Your app can get the current account name as:
```java
AuthenticationContext  mContext = new AuthenticationContext (...);
mContext.getBrokerUser();
```


