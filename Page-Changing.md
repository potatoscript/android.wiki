1. Create a new Layout with constrain layout

2. Set the root element to **androidx.constraintLayout.widget.ConstraintLayout**

3. Create a layout
   ▶layout▶my_page1.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFFFF">


</androidx.constraintlayout.widget.ConstraintLayout>
```

4. Create an Activity Class
   ▶java▶projectName▶MyPage1.java
```java
import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
public class MyPage1Activity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.my_page1);
  }
}
```

5. Add activity to manifest
   Click on the class name (MyPage1) and press [win]+[Alt]+[Enter]
   and select manifest activity.
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="com.potato.barcodescanner">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.BarcodeScanner"
        tools:replace="android:theme"
        android:requestLegacyExternalStorage="true"
        android:name=".ApplicationClass">
        <activity
            android:name=".MainActivity"
            android:windowSoftInputMode="stateAlwaysVisible"
            android:label="@string/app_name">
            <intent-filter android:label="@string/app_name">
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity
            android:name=".MyPage1Activity"
            android:label="My Page1"
            android:parentActivityName=".MainActivity" />
    </application>
</manifest>
``` 