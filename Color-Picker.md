## Android Color Picker Tutorial

This guide will walk you through implementing a color picker feature in your Android application. Users will be able to select colors from an image and retrieve their RGB and HEX values.

---

#### 1. Add the Color Picker Image to Your Drawable Folder
Download or prepare a color picker image (e.g., a gradient or spectrum image). Place it in your `res/drawable` folder and name it `color_picker.png`.

---

#### 2. Create the Layout for the Color Picker

Here’s an improved and accessible layout for the color picker:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:gravity="center"
    android:background="@color/white">

    <!-- Color Picker Image -->
    <ImageView
        android:id="@+id/colorPicker"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        android:contentDescription="@string/color_picker_description"
        android:src="@drawable/color_picker"
        android:scaleType="fitCenter" />

    <!-- RGB and HEX Display -->
    <TextView
        android:id="@+id/displayValues"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="RGB: \nHEX: "
        android:textSize="16sp"
        android:textColor="@color/black"
        android:gravity="center" />

    <!-- Preview Selected Color -->
    <View
        android:id="@+id/displayColor"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:layout_marginVertical="16dp"
        android:background="@color/gray" />

    <!-- OK Button -->
    <Button
        android:id="@+id/btnSendColor"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/ok"
        android:layout_gravity="center"
        android:padding="12dp"
        android:textSize="16sp" />
</LinearLayout>
```

- **Accessibility:** Use `contentDescription` for the ImageView.
- **Scalability:** `match_parent` and padding make the layout flexible for different screen sizes.
- **Styling:** Ensure colors and text are readable and consistent.

---

#### 3. Add String Resources for Better Localization
Add these to `res/values/strings.xml`:

```xml
<string name="color_picker_description">Color Picker Image</string>
<string name="ok">OK</string>
```

---

#### 4. Create the Color Picker Activity

Here's the enhanced `ColorPickerActivity` class:

```java
package com.example.colorpicker;

import android.annotation.SuppressLint;
import android.app.Activity;
import android.content.Intent;
import android.graphics.Bitmap;
import android.graphics.Color;
import android.os.Bundle;
import android.view.MotionEvent;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class ColorPickerActivity extends AppCompatActivity {

    private ImageView colorPicker;
    private TextView displayValues;
    private View displayColor;
    private Button btnSendColor;

    private Bitmap bitmap;
    private int r, g, b;

    @SuppressLint("ClickableViewAccessibility")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_color_picker);

        // Initialize views
        colorPicker = findViewById(R.id.colorPicker);
        displayValues = findViewById(R.id.displayValues);
        displayColor = findViewById(R.id.displayColor);
        btnSendColor = findViewById(R.id.btnSendColor);

        // Enable drawing cache for the ImageView
        colorPicker.setDrawingCacheEnabled(true);
        colorPicker.buildDrawingCache(true);

        // Handle touch events on the color picker
        colorPicker.setOnTouchListener((v, event) -> {
            if (event.getAction() == MotionEvent.ACTION_DOWN || event.getAction() == MotionEvent.ACTION_MOVE) {
                try {
                    // Get the pixel color at the touch location
                    bitmap = colorPicker.getDrawingCache();
                    int pixel = bitmap.getPixel((int) event.getX(), (int) event.getY());

                    // Extract RGB values
                    r = Color.red(pixel);
                    g = Color.green(pixel);
                    b = Color.blue(pixel);

                    // Generate HEX color
                    String hex = String.format("#%02X%02X%02X", r, g, b);

                    // Update UI
                    displayColor.setBackgroundColor(Color.rgb(r, g, b));
                    displayValues.setText(String.format("RGB: %d, %d, %d\nHEX: %s", r, g, b, hex));
                } catch (Exception e) {
                    Toast.makeText(ColorPickerActivity.this, "Error: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                }
            }
            return true;
        });

        // Handle OK button click
        btnSendColor.setOnClickListener(v -> {
            Intent resultIntent = new Intent();
            resultIntent.putExtra("color_r", r);
            resultIntent.putExtra("color_g", g);
            resultIntent.putExtra("color_b", b);
            setResult(Activity.RESULT_OK, resultIntent);
            finish();
        });
    }
}
```

---

#### 5. Add Result Handling in the Calling Activity

To retrieve the selected color, handle the result in the calling activity:

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    if (requestCode == COLOR_PICKER_REQUEST && resultCode == Activity.RESULT_OK && data != null) {
        int r = data.getIntExtra("color_r", 0);
        int g = data.getIntExtra("color_g", 0);
        int b = data.getIntExtra("color_b", 0);

        String hex = String.format("#%02X%02X%02X", r, g, b);
        Toast.makeText(this, "Selected Color: " + hex, Toast.LENGTH_SHORT).show();
    }
}
```

---

#### 6. Permissions and Notes
- No additional permissions are required since the color picker image is static.
- Ensure the image has a high resolution to improve color accuracy.

---

### Key Improvements:
1. **Readability:** Code is modular and comments are added for clarity.
2. **Localization:** Added string resources for better localization.
3. **Scalability:** Layout adjusts to various screen sizes and orientations.
4. **Error Handling:** Improved exception handling for touch events.


5. Copy paste the following image into the drawable

![alt text](https://github.com/potatoscript/android/blob/main/images/colorpicker.png?raw=true "Color Picker")

6. Create a Layout for the color picker
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <ImageView
        android:id="@+id/colorPicker"
        android:layout_width="400dp"
        android:layout_height="350dp"
        android:src="@drawable/colorpicker"/>

    <Button
        android:id="@+id/btnSendColor"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:background="@drawable/whitebutton"
        android:text="OK"
        android:textColor="#0C0C0C"
        android:textSize="18sp"
        app:backgroundTint="@color/white"
        app:backgroundTintMode="multiply" />
    <TextView
        android:id="@+id/displayValues"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:textSize="24sp"
        android:text="RGB: \nHEX:"/>

    <View
        android:id="@+id/displayColor"
        android:layout_width="match_parent"
        android:layout_height="200dp"/>

</LinearLayout>
```
3. Create Color Picker Activity
```java
package com.potato.barcodescanner;

import android.annotation.SuppressLint;
import android.app.Activity;
import android.content.Intent;
import android.graphics.Bitmap;
import android.graphics.Color;
import android.os.Bundle;
import android.view.MotionEvent;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

public class ColorPickerActivity extends AppCompatActivity {

    ImageView colorPicker;
    TextView displayValues;
    View displayColor;
    Button btnSendColor;
    int r,g,b;

    Bitmap bitmap;

    @SuppressLint("ClickableViewAccessibility")
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_colorpicker);

        colorPicker =findViewById(R.id.colorPicker);
        displayColor =findViewById(R.id.displayColor);
        displayValues =  findViewById(R.id.displayValues);
        btnSendColor = findViewById(R.id.btnSendColor);

        colorPicker.setDrawingCacheEnabled(true);
        colorPicker.buildDrawingCache(true);

        colorPicker.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                try{
                    if(event.getAction()==MotionEvent.ACTION_DOWN ||
                            event.getAction()==MotionEvent.ACTION_MOVE){
                        bitmap = colorPicker.getDrawingCache();
                        int pixel = bitmap.getPixel((int)event.getX(), (int)event.getY());
                        r= Color.red(pixel);
                        g = Color.green(pixel);
                        b = Color.blue(pixel);

                        String hex = "#"+ Integer.toHexString(pixel);
                        displayColor.setBackgroundColor(Color.rgb(r,g,b));
                        String s ="RGB: "+r+", "+g+", "+b+" \nHEX: "+ hex;
                        displayValues.setText(s);

                    }
                }catch (Exception e){
                    Toast.makeText(getApplicationContext(),e.getMessage(),Toast.LENGTH_SHORT).show();
                }

                return true;
            }
        });

        btnSendColor.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent();
                String sr =r+"";
                String sg =g+"";
                String sb =b+"";

                intent.putExtra("colorr", sr);
                intent.putExtra("colorg", sg);
                intent.putExtra("colorb", sb);
                setResult(Activity.RESULT_OK, intent);
                finish();
            }
        });

    }
}

```