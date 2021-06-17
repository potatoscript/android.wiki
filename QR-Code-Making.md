1. insert library `implementation 'com.journeyapps:zxing-android-embedded:3.4.0'`

2. Create the qr code
```java
//Get input value from edit text        
            String sText = qrcode.getText().toString().trim();
            //Initialize multi format writer        
            MultiFormatWriter writer = new MultiFormatWriter();
            try {
                //Initialize bit matrix
                BitMatrix matrix = writer.encode(sText, BarcodeFormat.QR_CODE,350,350);          
                //Initialize barcode encoder            
                BarcodeEncoder encoder = new BarcodeEncoder();
                //Initialize bitmap            
                Bitmap bitmap = encoder.createBitmap(matrix);
                //Set bitmap on image view
                imageView.setImageBitmap(bitmap);
                //Initialize input manager
                InputMethodManager manager = 
                        (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
                //Hide soft keyboard            
                manager.hideSoftInputFromWindow(qrcode.getApplicationWindowToken(),0);
            } catch (WriterException e) {
                e.printStackTrace();
            }
```