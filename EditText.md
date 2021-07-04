### home
|||
|---|---|
| ■ [If conditional](#If-conditional)||
| ■ [Set Focus to false](#Set-Focus)|Stop EditText from gaining focus at startup|
| ■ [Thousand Separator](#Thousand-Separator)|Display number in Textview with thousand separator and decimal format|

[home](#home)
### If-conditional
```java
if(param2.getText().toString().equals("3")){
}
```

[home](#home)
### Set-Focus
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
- if the above not working do the following
```java
InputMethodManager imm = (InputMethodManager)getSystemService(Context.INPUT_METHOD_SERVICE);
imm.hideSoftInputFromWindow(editTextField.getWindowToken(), 0);
```
or<br>
- set activity property in manifest file as below in the application tag
```java
android:windowSoftInputMode="stateHidden"
```

[home](#home)
### Thousand-Separator
```java
   DecimalFormat decim = new DecimalFormat("#,###.##"); 
   tv.setText(decim.format(someFloat));
```


