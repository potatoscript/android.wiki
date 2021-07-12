- Public your Android App on Play Store
1. Built -> Generate Signed Bundle/APK -> key store path create new<br>
   - you need to save and keep the keystore file secure for you to update your apps in the play store in future<br>
   - c\Users\yourname\GoogleDrive\Android KeyStore\MyAndroidKeyStore  <br>
   - your apk will be generated in the `C:\Users\yourname\AndroidStudioProjects\AliAdventureProject\app\release`

2. Every time you update your app you need to update your `versionCode` in Build.gradle.xml
```xml
defaultConfig {
        applicationId "com.potato.mysqlproject"
        minSdkVersion 21
        targetSdkVersion 29
        versionCode 3
        versionName "1.1"
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }
```