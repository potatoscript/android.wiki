# 📸 Professional Android Camera Integration Tutorial in Java

In this tutorial, we will create an Android application that captures an image using the device's camera and displays it in an `ImageView`.

---

### **1. Set Up Permissions**
First, we need to request the required permissions in the `AndroidManifest.xml` file to access the device's camera.

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

**Why Include Storage Permissions?**
- Starting from Android 10 (API level 29), apps need `WRITE_EXTERNAL_STORAGE` to save photos. If you're using scoped storage, you may avoid these permissions and use `MediaStore`.

---

### **2. Create the Layout**
Create a simple layout with a Button to open the camera and an ImageView to display the captured image.

**activity_main.xml**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <Button
        android:id="@+id/btCamera"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Open Camera" />

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="300dp"
        android:layout_height="300dp"
        android:layout_marginTop="16dp"
        android:scaleType="centerCrop"
        android:background="#CCCCCC" />

</LinearLayout>
```

---

### **3. Initialize Variables in `MainActivity.java`**
Create variables for the `Button` and `ImageView`, and define request codes for permission and camera.

```java
public class MainActivity extends AppCompatActivity {

    private static final int REQUEST_CODE_PERMISSION = 10;
    private static final int REQUEST_CODE_CAMERA = 100;

    private Button btCamera;
    private ImageView imageView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        btCamera = findViewById(R.id.btCamera);
        imageView = findViewById(R.id.imageView);

        // Check Camera Permission
        checkPermission();

        // Handle Button Click
        btCamera.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                openCamera();
            }
        });
    }
```

---

### **4. Request for Permissions**
Add a method to request the camera permission if it's not already granted.

```java
private void checkPermission() {
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
            != PackageManager.PERMISSION_GRANTED) {
        ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.CAMERA}, REQUEST_CODE_PERMISSION);
    }
}
```

---

### **5. Open Camera**
When the `Button` is clicked, the camera will open using an `Intent`. The captured image will be returned via the `onActivityResult` callback.

```java
private void openCamera() {
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    if (intent.resolveActivity(getPackageManager()) != null) {
        startActivityForResult(intent, REQUEST_CODE_CAMERA);
    } else {
        Toast.makeText(this, "No Camera App Found", Toast.LENGTH_SHORT).show();
    }
}
```

---

### **6. Handle the Captured Image**
Once the image is captured, we retrieve it in the `onActivityResult` method.

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    if (requestCode == REQUEST_CODE_CAMERA && resultCode == RESULT_OK) {
        if (data != null && data.getExtras() != null) {
            Bitmap capturedImage = (Bitmap) data.getExtras().get("data");
            imageView.setImageBitmap(capturedImage);
        } else {
            Toast.makeText(this, "No Image Captured", Toast.LENGTH_SHORT).show();
        }
    }
}
```

---

### **7. Handle Permission Results**
Ensure the app handles permission denial gracefully.

```java
@Override
public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults);

    if (requestCode == REQUEST_CODE_PERMISSION) {
        if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            Toast.makeText(this, "Camera Permission Granted", Toast.LENGTH_SHORT).show();
        } else {
            Toast.makeText(this, "Camera Permission Denied", Toast.LENGTH_SHORT).show();
        }
    }
}
```

---

### **8. Complete Code**
Here's the final `MainActivity.java` file:

```java
package com.example.cameratutorial;

import android.Manifest;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.graphics.Bitmap;
import android.os.Bundle;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {

    private static final int REQUEST_CODE_PERMISSION = 10;
    private static final int REQUEST_CODE_CAMERA = 100;

    private Button btCamera;
    private ImageView imageView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        btCamera = findViewById(R.id.btCamera);
        imageView = findViewById(R.id.imageView);

        // Check Camera Permission
        checkPermission();

        // Handle Button Click
        btCamera.setOnClickListener(view -> openCamera());
    }

    private void checkPermission() {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
                != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.CAMERA}, REQUEST_CODE_PERMISSION);
        }
    }

    private void openCamera() {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        if (intent.resolveActivity(getPackageManager()) != null) {
            startActivityForResult(intent, REQUEST_CODE_CAMERA);
        } else {
            Toast.makeText(this, "No Camera App Found", Toast.LENGTH_SHORT).show();
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        if (requestCode == REQUEST_CODE_CAMERA && resultCode == RESULT_OK) {
            if (data != null && data.getExtras() != null) {
                Bitmap capturedImage = (Bitmap) data.getExtras().get("data");
                imageView.setImageBitmap(capturedImage);
            } else {
                Toast.makeText(this, "No Image Captured", Toast.LENGTH_SHORT).show();
            }
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);

        if (requestCode == REQUEST_CODE_PERMISSION) {
            if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                Toast.makeText(this, "Camera Permission Granted", Toast.LENGTH_SHORT).show();
            } else {
                Toast.makeText(this, "Camera Permission Denied", Toast.LENGTH_SHORT).show();
            }
        }
    }
}
```

---

### **9. Run the App**
1. Build and run the app on a physical device (emulators often don’t support camera features).
2. Grant the necessary permissions when prompted.
3. Tap the "Open Camera" button to capture an image and display it in the `ImageView`.

---

### **Best Practices**
- Handle runtime permissions carefully (required for Android 6.0+).
- Save the captured image to storage if needed (use `MediaStore` APIs).
- Test the app on different Android versions and devices to ensure compatibility.
