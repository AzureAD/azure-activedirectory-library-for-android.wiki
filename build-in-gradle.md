# Gradle

Adding ADAL to your gradle project is quite simple. Add, the following line to your `Build.gradle` file: 

```
dependencies {
    compile ('compile('com.microsoft.aad:adal:1.14.0')') {
        exclude group: 'com.android.support'

}
```