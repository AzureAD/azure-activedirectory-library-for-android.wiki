Some users have reported issues loading `ADAL 1.13.+` artifacts in Android Studio 3 when running Java 8.

These issues may manifest in the form of broken builds or instances of `SecurityException`being thrown when ADAL classes are bootstrapped into the classloader.

Until such time as a new artifact is produced which is fully Android Studio 3 & Java 8 compatible, please build the project from source and link to the dependency from your `build.gradle`

Some users have reported success working around this issue by loading the source directly from GitHub using `JitPack`**

`implementation('com.github.AzureAD:azure-activedirectory-library-for-android:v1.13.2')`

Additionally, users of this library may compile this library locally and produce an output `.apk` and include it in their project's `/libs` directory

For debug builds:
```
$ ./gradlew clean assembleDebug
```

For release builds:
```
$ ./gradlew clean assembleRelease
```

>** Please note: Microsoft is not affiliated with JitPack.io and consequently cannot guarantee its performance, privacy, or licensing implications. Users of JitPack are subject to JitPack's Terms of Service, Licensing Agreement[s], and any other legally binding agreements which may be entailed in its use.