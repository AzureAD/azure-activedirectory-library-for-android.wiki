## Getting started

### Get the project

In the build.gradle,

```gradle 
repositories {
    mavenCentral()
    flatDir {
        dirs 'libs'
    }
    maven {
        url "YourLocalMavenRepoPath\\.m2\\repository"
    }
}
dependencies {
    compile ('compile('com.microsoft.aad:adal:1.14.0')') {
        exclude group: 'com.android.support'

}
```
### Update the Android Manifest

In AndroidManifest.XML, 

```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        <activity
            android:name="com.example.testadal.app.MainActivity"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity
            android:name="com.microsoft.adal.AuthenticationActivity"
            android:label="login_hello_app" >
        </activity>
    </application>
```
### Initialize ADAL by creating an AuthenticationContext

```java
 mAuthContext = new AuthenticationContext(MainActivity.this, AUTHORITY_URL,
                    false);
```
### Implement onActivityResult inside your Activity to receive the response from login prompt

```java
 @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        mAuthContext.onActivityResult(requestCode, resultCode, data);
    }
```

### Get tokens

ADAL will manage all the token refresh and caching, simply call `acquireTokenSilent` or `acquireToken` when you need to call an API. 

```java
mAuthContext.acquireToken(MainActivity.this, RESOURCE_ID,
                    CLIENT_ID, REDIRECT_URL, "",
                    new AuthenticationCallback<AuthenticationResult>() {

                        @Override
                        public void onError(Exception exc) {
                            Toast.makeText(getApplicationContext(),
                                    TAG + "getToken Error:" + exc.getMessage(), Toast.LENGTH_SHORT)
                                    .show();
                        }

                        @Override
                        public void onSuccess(AuthenticationResult result) {
                            Toast.makeText(getApplicationContext(),
                                    TAG + "Token info:" + result.getAccessToken(), Toast.LENGTH_SHORT)
                                    .show();
                        }
                    }
            );
```
