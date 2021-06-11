1. Set `focusableInTouchMode=true` in parent layout to let the main layout get focus by default
```xml
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFFFF"
    android:orientation="vertical"
    android:focusableInTouchMode="true"
    tools:context="com.potato.mysqlproject.MainActivity">
```