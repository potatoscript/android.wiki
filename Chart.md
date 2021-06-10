1. Setup library
- build.gradle(app)
```xml
allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' }
      }
}
```
- build.gradle(module)
```xml
dependencies {
    implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0'
}
```
2. Demo - PieChart
```xml
   <com.github.mikephil.charting.charts.PieChart
        android:id="@+id/piechart"
        android:layout_width="match_parent"
        android:layout_height="300dp"
        app:layout_constraintTop_toBottomOf="@+id/reload" />
```
```java

    float rainfall[] ={98.8f,123.8f,161.6f,24.2f,52f,58.2f,35.4f,13.8f,78.4f,203.4f,240.2f,159.7f};
    String monthNames[]={"Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"};

    private void setupPieChart(){
        List<PieEntry> pieEntries = new ArrayList<>();
        for(int i=0;i<rainfall.length;i++){
            pieEntries.add(new PieEntry(rainfall[i],monthNames[i]));
        }

        PieDataSet dataSet = new PieDataSet(pieEntries, "Rinfail for van");
        dataSet.setColors(ColorTemplate.COLORFUL_COLORS);
        PieData data = new PieData(dataSet);

        // Get the chart;
        PieChart chart = (PieChart) findViewById(R.id.piechart);
        chart.setData(data);
        chart.animateY(1000);
        chart.invalidate();
    }

```








