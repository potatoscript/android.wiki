### home

|||
|---|---|
| ■ [OnClick](#OnClick)|OnClick Handling|



[home](#home)
### OnClick
```xml
<Button
        android:id="@+id/btn_roll"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="Roll"
        android:textColor="#000000"
        app:backgroundTint="#F6FF98"
        app:iconTint="#070707"
        android:onClick="onRoll"
        app:layout_constraintStart_toEndOf="@+id/param2"
        app:layout_constraintTop_toBottomOf="@+id/imageView" />
```
1. Method A
```java
Button btn_roll = (Button)findViewById(R.id.btn_roll);
btn_roll.setOnClickListener(new OnClickListener(){
  public void onClick(View v){
     // Todo something here
  }
});
```
2. Method B  -  must use public
```java
  public void onRoll(View v){
    // do something here and remember the method must be public
  }
```






