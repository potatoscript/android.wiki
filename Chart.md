## **Android Chart Tutorial (MPAndroidChart)**

This tutorial demonstrates how to create and customize a pie chart using the MPAndroidChart library. We'll cover:
1. Setting up the MPAndroidChart library.
2. Creating a simple PieChart.
3. Customizing the chart for a more professional look.

---

### **Step 1: Set Up MPAndroidChart Library**

#### **1.1 Add Repositories**
Update your project-level `build.gradle` file to include the JitPack repository.

```gradle
allprojects {
    repositories {
        google()
        mavenCentral() // JitPack is now part of MavenCentral
        maven { url 'https://jitpack.io' }
    }
}
```

#### **1.2 Add Dependency**
Add the MPAndroidChart dependency in your app-level `build.gradle` file.

```gradle
dependencies {
    implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0'
}
```

---

### **Step 2: Add the PieChart to Your Layout**

In your XML layout file (e.g., `activity_main.xml`), define the `PieChart` view.

```xml
<com.github.mikephil.charting.charts.PieChart
    android:id="@+id/piechart"
    android:layout_width="match_parent"
    android:layout_height="300dp"
    android:layout_margin="16dp"
    app:layout_constraintTop_toBottomOf="@+id/reload" />
```

---

### **Step 3: Add Data to the Chart**

In your `MainActivity.java`, follow these steps:

#### **3.1 Initialize the Data**
Define arrays for the data values and labels (e.g., rainfall and month names).

```java
float[] rainfall = {98.8f, 123.8f, 161.6f, 24.2f, 52f, 58.2f, 35.4f, 13.8f, 78.4f, 203.4f, 240.2f, 159.7f};
String[] monthNames = {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};
```

#### **3.2 Setup the PieChart**
Create a method to configure the `PieChart`.

```java
private void setupPieChart() {
    // Step 1: Create entries for the PieChart
    List<PieEntry> pieEntries = new ArrayList<>();
    for (int i = 0; i < rainfall.length; i++) {
        pieEntries.add(new PieEntry(rainfall[i], monthNames[i]));
    }

    // Step 2: Create the DataSet and customize it
    PieDataSet dataSet = new PieDataSet(pieEntries, "Monthly Rainfall");
    dataSet.setColors(ColorTemplate.COLORFUL_COLORS); // Use predefined color templates
    dataSet.setSliceSpace(3f); // Space between slices
    dataSet.setValueTextColor(Color.WHITE); // Value text color
    dataSet.setValueTextSize(12f); // Value text size

    // Step 3: Create the PieData object
    PieData data = new PieData(dataSet);
    data.setValueFormatter(new PercentFormatter()); // Show values as percentages

    // Step 4: Configure the PieChart
    PieChart chart = findViewById(R.id.piechart);
    chart.setData(data);
    chart.setUsePercentValues(true); // Show percentages
    chart.setDrawHoleEnabled(true); // Enable hole in the center
    chart.setHoleRadius(40f); // Set hole radius
    chart.setTransparentCircleRadius(45f); // Set transparent circle radius
    chart.setCenterText("Rainfall Data"); // Set center text
    chart.setCenterTextSize(16f); // Set center text size
    chart.setEntryLabelColor(Color.BLACK); // Set label color
    chart.setEntryLabelTextSize(12f); // Set label text size
    chart.animateY(1000); // Animate chart vertically
    chart.invalidate(); // Refresh chart
}
```

---

### **Step 4: Call the Chart Setup Method**

In your `onCreate` method, call the `setupPieChart()` function.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    setupPieChart(); // Initialize and display the PieChart
}
```

---

### **Step 5: Customize the PieChart (Optional)**

To make the chart more professional, consider the following customizations:

1. **Legend Customization**:
   Add a legend to explain the chart data.

   ```java
   Legend legend = chart.getLegend();
   legend.setVerticalAlignment(Legend.LegendVerticalAlignment.TOP);
   legend.setHorizontalAlignment(Legend.LegendHorizontalAlignment.RIGHT);
   legend.setOrientation(Legend.LegendOrientation.VERTICAL);
   legend.setTextColor(Color.BLACK);
   legend.setTextSize(12f);
   legend.setDrawInside(false);
   ```

2. **Chart Description**:
   Add a description to provide context about the chart.

   ```java
   chart.getDescription().setEnabled(true);
   chart.getDescription().setText("Monthly Rainfall (in mm)");
   chart.getDescription().setTextSize(12f);
   ```

3. **Slice Highlighting**:
   Highlight selected slices for better interactivity.

   ```java
   chart.setHighlightPerTapEnabled(true);
   ```

4. **Interactivity**:
   Enable touch gestures for the chart.

   ```java
   chart.setTouchEnabled(true);
   chart.setDragDecelerationFrictionCoef(0.95f);
   ```

---

### **Final MainActivity.java**
Here’s the complete `MainActivity.java` with all the configurations:

```java
package com.example.myapp;

import androidx.appcompat.app.AppCompatActivity;
import android.graphics.Color;
import android.os.Bundle;

import com.github.mikephil.charting.charts.PieChart;
import com.github.mikephil.charting.components.Legend;
import com.github.mikephil.charting.data.PieData;
import com.github.mikephil.charting.data.PieDataSet;
import com.github.mikephil.charting.data.PieEntry;
import com.github.mikephil.charting.formatter.PercentFormatter;
import com.github.mikephil.charting.utils.ColorTemplate;

import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity {

    float[] rainfall = {98.8f, 123.8f, 161.6f, 24.2f, 52f, 58.2f, 35.4f, 13.8f, 78.4f, 203.4f, 240.2f, 159.7f};
    String[] monthNames = {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        setupPieChart();
    }

    private void setupPieChart() {
        List<PieEntry> pieEntries = new ArrayList<>();
        for (int i = 0; i < rainfall.length; i++) {
            pieEntries.add(new PieEntry(rainfall[i], monthNames[i]));
        }

        PieDataSet dataSet = new PieDataSet(pieEntries, "Monthly Rainfall");
        dataSet.setColors(ColorTemplate.COLORFUL_COLORS);
        dataSet.setSliceSpace(3f);
        dataSet.setValueTextColor(Color.WHITE);
        dataSet.setValueTextSize(12f);

        PieData data = new PieData(dataSet);
        data.setValueFormatter(new PercentFormatter());

        PieChart chart = findViewById(R.id.piechart);
        chart.setData(data);
        chart.setUsePercentValues(true);
        chart.setDrawHoleEnabled(true);
        chart.setHoleRadius(40f);
        chart.setTransparentCircleRadius(45f);
        chart.setCenterText("Rainfall Data");
        chart.setCenterTextSize(16f);
        chart.setEntryLabelColor(Color.BLACK);
        chart.setEntryLabelTextSize(12f);
        chart.animateY(1000);
        chart.invalidate();

        Legend legend = chart.getLegend();
        legend.setVerticalAlignment(Legend.LegendVerticalAlignment.TOP);
        legend.setHorizontalAlignment(Legend.LegendHorizontalAlignment.RIGHT);
        legend.setOrientation(Legend.LegendOrientation.VERTICAL);
        legend.setTextColor(Color.BLACK);
        legend.setTextSize(12f);
        legend.setDrawInside(false);

        chart.getDescription().setEnabled(true);
        chart.getDescription().setText("Monthly Rainfall (in mm)");
        chart.getDescription().setTextSize(12f);
    }
}
```

---

### **Conclusion**
This tutorial provides a comprehensive approach to creating and customizing a PieChart in Android using MPAndroidChart. By following these steps, you can create visually appealing and interactive charts for your app. For more advanced use cases, explore other chart types such as LineChart or BarChart from the MPAndroidChart library.