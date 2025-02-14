# 🥔 **Auto-Detect App Version Updates in Android – Potato Edition** 🥔

Welcome to the professional **Potato Dev Academy** tutorial. Today, we’re mashing together an automatic version detection system for your Android app. Think of this as ensuring your potato app always serves the freshest fries (latest features) to users!

---

## **🥔 What We’ll Create**
We’ll build a system where your app:

1. Checks the current app version installed on the device.
2. Compares it with the latest version available on a remote server.
3. Prompts the user to update the app if a new version is available.

---

## **🥔 Ingredients (Prerequisites)**

Make sure you have the following spuds in your sack:

- Android Studio 🛠️
- Firebase Realtime Database or your preferred server (for storing version info).
- Basic knowledge of JSON and HTTP requests 🥔.

---

## **🥔 Step-by-Step Tutorial**

### **1. Add Permissions**

To make the app capable of detecting updates and linking to the Play Store, add these permissions to your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

### **2. Store the Latest Version Information**

Upload the latest app version information on a remote server or Firebase.  
For example, using Firebase Realtime Database, add:

**Firebase Structure:**
```json
{
  "latestVersion": "2.0"
}
```

Alternatively, you can use a JSON file hosted on your server:

**Sample JSON:**
```json
{
  "latestVersion": "2.0",
  "updateMessage": "A new version of your Potato App is available! 🍟 Update now for better performance."
}
```

---

### **3. Create UI for the Update Prompt**

In your app, create a simple layout for displaying the update notification.

**update_prompt.xml**
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/updateMessage"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Update Available!"
        android:textSize="18sp"
        android:textStyle="bold"
        android:paddingBottom="8dp" />

    <Button
        android:id="@+id/updateButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Update Now"
        android:backgroundTint="#FFCA28"
        android:padding="8dp" />
</LinearLayout>
```

---

### **4. Write the Logic to Detect the Version**

In your app, write code to fetch the latest version from Firebase (or your server) and compare it with the current app version.

#### **MainActivity.java**
```java
import android.content.Intent;
import android.content.pm.PackageInfo;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;

import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;

public class MainActivity extends AppCompatActivity {

    private String currentVersion;
    private String latestVersion;
    private String updateMessage;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Fetch the current app version
        getCurrentAppVersion();

        // Check for updates
        checkForUpdates();
    }

    private void getCurrentAppVersion() {
        try {
            PackageInfo packageInfo = getPackageManager().getPackageInfo(getPackageName(), 0);
            currentVersion = packageInfo.versionName;
        } catch (PackageManager.NameNotFoundException e) {
            e.printStackTrace();
            currentVersion = "Unknown";
        }
    }

    private void checkForUpdates() {
        DatabaseReference databaseReference = FirebaseDatabase.getInstance().getReference("latestVersion");

        databaseReference.addValueEventListener(new com.google.firebase.database.ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                if (snapshot.exists()) {
                    latestVersion = snapshot.child("latestVersion").getValue(String.class);
                    updateMessage = snapshot.child("updateMessage").getValue(String.class);

                    if (isUpdateAvailable()) {
                        showUpdateDialog();
                    }
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                Toast.makeText(MainActivity.this, "Failed to fetch update info", Toast.LENGTH_SHORT).show();
            }
        });
    }

    private boolean isUpdateAvailable() {
        return latestVersion != null && !currentVersion.equals(latestVersion);
    }

    private void showUpdateDialog() {
        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setTitle("Update Available! 🍟");
        builder.setMessage(updateMessage);

        builder.setPositiveButton("Update Now", (dialog, which) -> {
            // Redirect to Play Store or app link
            Intent intent = new Intent(Intent.ACTION_VIEW);
            intent.setData(Uri.parse("https://play.google.com/store/apps/details?id=" + getPackageName()));
            startActivity(intent);
        });

        builder.setNegativeButton("Not Now", (dialog, which) -> dialog.dismiss());
        builder.show();
    }
}
```

---

### **5. Test the App**

1. **Set up Firebase:**
   - Add Firebase to your project and set up Realtime Database.
   - Add the structure mentioned above.

2. **Run the App:**
   - If the `latestVersion` in Firebase is different from the current app version (`versionName` in `build.gradle`), the update dialog will be displayed.

---

## **🥔 Tips for Potato Perfection**

1. **Use Version Code:** Instead of `versionName`, you can compare `versionCode` for more robust version management.
2. **Release Notes:** Display a changelog or update message to users.
3. **Force Updates:** Add an option to force users to update for critical updates by removing the "Not Now" button.

---

## **🌟 Final Output**

When the app detects a new version, users will see an update prompt like this:  

📢 **"A new version of your Potato App is available! Update now for a better experience!"**

Clicking the **Update Now** button redirects them to the Play Store. 🥳

---

## **🥔 Next Steps**

- Add this system to your **Potato App** for seamless updates.  
- Consider integrating advanced features like force updates or changelogs.  

Happy coding, and may your app always serve the freshest spuds! 🥔🍟


```java
//Creates instance of the manager
        AppUpdateManager appUpdateManager = AppUpdateManagerFactory.create(getApplicationContext());
        //Returns an intent object that you use to check for an update
        Task<AppUpdateInfo> appUpdateInfoTask = appUpdateManager.getAppUpdateInfo();
        // Checks that the platform will allow the specified type of update
        appUpdateInfoTask.addOnSuccessListener(new OnSuccessListener<AppUpdateInfo>() {
            @Override
            public void onSuccess(AppUpdateInfo result) {
                if (result.updateAvailability() == UpdateAvailability.UPDATE_AVAILABLE &&
                        result.isUpdateTypeAllowed(AppUpdateType.IMMEDIATE)) {
                    try {
                        appUpdateManager.startUpdateFlowForResult(result, AppUpdateType.IMMEDIATE,
                                MainActivity.this, REQUEST_CODE_UPDATE);
                    } catch (IntentSender.SendIntentException e) {
                        e.printStackTrace();
                    }
                }
            }
        });
```