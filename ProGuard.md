If you are using ProGuard, we suggest disabling shrinking and obfuscation of ADAL classes so that our development team may assist you should issues arise. Additionally, portions of our unit and automation test code rely heavily on reflection and may not execute predictably across different versions of ProGuard.

To disable obfuscation of ADAL classes:
```gradle
-keep class com.microsoft.aad.adal.** {
  *;
}
-keep class com.microsoft.identity.common.** {
  *;
}
```