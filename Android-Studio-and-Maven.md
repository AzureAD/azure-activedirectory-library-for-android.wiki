Adal.Android is released to Maven repo. You can use it in Android Studio project.

## Steps:

1-Latest Android SDKs are not in the maven repo, so you need to setup them in your local maven repo. Please follow the guidelines here: https://github.com/mosabua/maven-android-sdk-deployer

2-Update build.gradle file in your project:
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
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile ('com.microsoftopentechnologies:adal:0.6-alpha')
}
```
3-Update manifest file:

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
4- Create AuthenticationContext:

```java
 mAuthContext = new AuthenticationContext(MainActivity.this, AUTHORITY_URL,
                    false);
```
5- Implement onActivityResult inside your Activity to receive the response from login prompt
```java
 @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        mAuthContext.onActivityResult(requestCode, resultCode, data);
    }
```

6- You only need to call acquireToken which will handle caching and refreshtoken for you.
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
