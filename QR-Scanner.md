1. The version of minSdkVersion must greater than 19 in build.gradle(Module)<br>
   `minSdkVersion 20`
2. insert the library in build.gradle(Module) <br>
   `implementation 'com.github.bumptech.glide:glide:3.6.1'`
3. MainActivity.java <br>
```c#
public class MainActivity extends AppCompatActivity {

    public static final int REQUEST_CODE_CAMERA = 100;

    public CodeScanner codeScanner;

    CodeScannerView scannerView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        scannerView = findViewById(R.id.scanner_view);

        codeScanner();
        codeScanner.startPreview();

    }
```   
```c#
private void codeScanner() {

        codeScanner = new CodeScanner(this, scannerView);

        codeScanner.setCamera(CodeScanner.CAMERA_BACK);
        codeScanner.setFormats(CodeScanner.ALL_FORMATS);
        codeScanner.setAutoFocusMode(AutoFocusMode.SAFE);
        codeScanner.setScanMode(ScanMode.CONTINUOUS);
        codeScanner.setAutoFocusEnabled(true);
        codeScanner.setFlashEnabled(false);

        codeScanner.setDecodeCallback(new DecodeCallback() {
            @Override
            public void onDecoded(@NonNull Result result) {

                //use runnable we can get the data and asign it to the textview
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {

                            if (result.getText().contains("http")) {
                                goToUrl(result.getText());
                            } else {
                                reset();
                                UsernameEt.setText(result.getText());
                            }


                    }
                });


            }
        });

        codeScanner.setErrorCallback(new ErrorCallback() {
            @Override
            public void onError(@NonNull Exception error) {
                Log.e("Main", "Camera initialization error:" + error.getMessage());
            }
        });

        //if you did not set the scanmode to continuous
        scannerView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                codeScanner.startPreview();
            }
        });

    }
```