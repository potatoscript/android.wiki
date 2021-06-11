1. set permission in the AndroidManifest.xml
```xml
<uses-permission android:name="android.permission.CAMERA" />
```

2. Request for Camera Permission
```java

public static final int REQUEST_CODE_PERMISSION = 10;
public static final int REQUEST_CODE_CAMERA = 100;
ImageView imageView;
```
```java
imageView = findViewById(R.id.imageView);
```

```java
if(ContextCompat.checkSelfPermission(context:MainActivity.this, Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED){
   ActivityCompat.requestPermissions(activity:MainActivity.this, 
            new String[]{ Manifest.permission.CAMERA}, requestCode:100);
}
```
```java
btCamera.setOnClickListener(new View.OnClickListener(){
   @Override
   public void onClick(View view){
      //open Camera
      Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
      startActivityForResult(intent, requestCode:100);
   }
});
```
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data){

    if (requestCode == REQUEST_CODE_CAMERA ) {
        //Get Capture Image
        Bitmap captureImage =(Bitmap) data.getExtras().get("data");
        //Set Capture Image to ImageView
        imageView.setImageBitmap(captureImage);
    }
}
```








