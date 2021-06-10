1. Create a menu layout -> New Layout Resource File -> Root element: androidx.appcompat.widget.Toolbar
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">


    <item
        android:id="@+id/action_save"
        android:title="Save Data"
        android:icon="@drawable/ic_save"
        android:iconTint="@color/pink_100"
        app:showAsAction="always" />

    <item
        android:id="@+id/action_camera"
        android:enabled="true"
        android:icon="@drawable/ic_camera"
        android:iconTint="@color/teal_200"
        android:title="Camera"
        android:visible="true"
        app:showAsAction="always" />

    <item
        android:id="@+id/action_data"
        android:title="Load Data"
        android:icon="@drawable/ic_searchdata"
        app:showAsAction="always" />

    <item
        android:id="@+id/action_qrcode"
        android:icon="@drawable/ic_qrcode"
        android:title="Create QR code"
        app:showAsAction="always" />

    <item
        android:id="@+id/action_reload"
        android:title="Refresh all field"
        android:icon="@drawable/ic_reload"
        app:showAsAction="always" />

    <item
        android:id="@+id/action_help"
        android:icon="@drawable/ic_help"
        android:title="Help"
        app:showAsAction="always" />


</menu>
```
2. use `onCreateOptionsMenu` to include the toolbar into the activity
   - the system will call this method by itself
```java
    public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater inflater = getMenuInflater();
        inflater.inflate(R.menu.menu_main, menu);

        return super.onCreateOptionsMenu(menu);
    }
```
3. and use the `onOptionsItemSelected` to perform the action for the item clicked
```java
 public boolean onOptionsItemSelected(@NonNull MenuItem item) {

        int id = item.getItemId();

        if (id == R.id.action_camera) {

            if(txt_barcode.length()>0){
                try {
                String fileName = txt_barcode.getText().toString();
                File storageDirectory = getExternalFilesDir(Environment.DIRECTORY_DCIM);

                    File imageFile = File.createTempFile(fileName,".jpg",storageDirectory);
                    currentPhotoPath = imageFile.getAbsolutePath();//to get the bitmap

                    Uri imageUri = FileProvider.getUriForFile(MainActivity.this,
                            "com.potato.barcodescanner.fileprovider", imageFile);

                    Intent camera = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);

                    camera.putExtra(MediaStore.EXTRA_OUTPUT, imageUri);

                    if(camera.resolveActivity(getPackageManager())!=null){
                        startActivityForResult(camera, REQUEST_CODE_CAMERA);
                    }else{
                        Toast.makeText(MainActivity.this, "There is no app that support this action",Toast.LENGTH_SHORT).show();
                    }
                } catch (Exception e) {
                    Toast.makeText(MainActivity.this,e.getMessage(),Toast.LENGTH_LONG).show();
                }
            }else{
                Toast.makeText(this,"Please scan something first",Toast.LENGTH_SHORT).show();
            }

        }
        if (id == R.id.action_save) {
            if(txt_barcode.length()>0){
                String barcode = txt_barcode.getText().toString();
                if (barcode == "") barcode = "-";
                String name = txt_remark.getText().toString();
                if (name == "") name = "-";

                try {
                    if(TAKECAMERA!=2){
                            File file = new File(MainActivity.dir, txt_barcode.getText() + ".jpg");
                            outputStream = new FileOutputStream(file);
                            imageViewBitmap.compress(Bitmap.CompressFormat.JPEG, 50, outputStream);
                            outputStream.flush();
                            outputStream.close();
                    }

                    sqLiteHelper.insertData(name,barcode,imageViewToByte(imageView2));

                    Toast.makeText(getApplicationContext(), "Added Successfully", Toast.LENGTH_SHORT).show();
                    reset();
                } catch (Exception e) {
                    if (e.toString().contains("graphics")) {
                        Toast.makeText(getApplicationContext(), "Please take a photo", Toast.LENGTH_SHORT).show();
                    } else {
                        Toast.makeText(getApplicationContext(), e.toString(), Toast.LENGTH_LONG).show();
                    }
                }
            }else{
                Toast.makeText(this,"Please scan something first",Toast.LENGTH_SHORT).show();
            }

        }
        if (id == R.id.action_data) {
            Intent intent = new Intent(MainActivity.this, ItemListActivity.class);
            //startActivity(intent)
            startActivityForResult(intent, LAUNCH_BOOKLIST_ACTIVITY);//because want to send back data later
        }
        if (id == R.id.action_qrcode) {
            Intent intent = new Intent(MainActivity.this, QRcodeActivity.class);
            startActivity(intent);
        }
        if (id == R.id.action_help) {
            //goToUrl("https://play.google.com/store/apps/details?id=com.potato.barcodescanner");
            Intent intent = new Intent(MainActivity.this, HelpActivity.class);
            startActivity(intent);
        }

        return super.onOptionsItemSelected(item);
    }
```







