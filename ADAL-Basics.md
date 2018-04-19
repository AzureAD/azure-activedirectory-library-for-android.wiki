## Get started

### 1. Get the project

In the build.gradle,

```gradle 
dependencies {
    // ...
    compile('com.microsoft.aad:adal:1.14.0') {
        exclude group: 'com.android.support'
    }
}
```
### 2. Update the Android Manifest

In AndroidManifest.XML, 

```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
### 3. Initialize ADAL by creating an AuthenticationContext

```java
 mAuthContext = new AuthenticationContext(MainActivity.this, AUTHORITY_URL,
                    false);
```
### 4. Add an onActivityResult

```java
 @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        mAuthContext.onActivityResult(requestCode, resultCode, data);
    }
```

## Get tokens

ADAL will manage all the token refresh and caching. To get the token you can call either of the methods below 
* `acquireToken` - Will invoke an UI prompt if needed to acquire tokens. 
* `acquireTokenSilentSync` - Acquires token from the cache without an UI prompt synchronously.
* `acquireTokenSilentASync` - Acquires token from the cache without an UI prompt asynchronously.

At first you define a `AuthenticationCallback<AuthenticationResult>` like below

```java
 private AuthenticationCallback<AuthenticationResult> getAuthCallback() {
        return new AuthenticationCallback<AuthenticationResult>() {
            @Override
            public void onSuccess(AuthenticationResult authenticationResult) {
                if(authenticationResult==null || TextUtils.isEmpty(authenticationResult.getAccessToken())
                        || authenticationResult.getStatus()!= AuthenticationResult.AuthenticationStatus.Succeeded){
                    Log.e(TAG, "Authentication Result is invalid");
                    return;
                }
                Log.d(TAG, "Successfully authenticated");
                Log.d(TAG, "ID Token: " + authenticationResult.getIdToken());
            }

            @Override
            public void onError(Exception exception) {
                if (exception instanceof AuthenticationException) {
                    ADALError  error = ((AuthenticationException)exception).getCode();
                    if(error==ADALError.AUTH_FAILED_CANCELLED){
                        Log.d(TAG, "The user cancelled the authorization request");
                        return;
                    }
                }
                Log.e(TAG, "Authentication failed: " + exception.toString());

            }
        };
    }
```
Then pass this callback as an argument and acquire token like below:
```java
mAuthContext.acquireToken(MainActivity.this, RESOURCE_ID, CLIENT_ID, REDIRECT_URI,  PromptBehavior.Auto, getAuthCallback());

// Explanation of the parameters
// * RESOURCE_ID is required and is the resource you are trying to access.
// * CLIENT_ID is required and comes from the AzureAD Portal.
// * REDIRECT_URI is optional, you can setup redirectUri as your packagename. 
// * PromptBehavior helps to ask for credentials to skip cache and cookie. Default: PromptBehavior.Auto
// * AuthenticationCallback will be called after authorization code is exchanged for a token.
```
To get a token without prompt from cache you can call `acquireTokenSilentSync` or `acquireTokenSilentASync` like below:
```java
mAuthContext.acquireTokenSilentSync(RESOURCE_ID, CLIENT_ID, userId);
```
or
```java
mAuthContext.acquireTokenSilentAsync(RESOURCE_ID, CLIENT_ID, userId, getAuthCallback());
```
**Note**: The `userId` is required in `acquireTokenSilent(...)` requests. The `userId` is returned from `acquireToken` calls.

