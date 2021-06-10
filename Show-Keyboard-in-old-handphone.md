```java
   IPEt.setOnClickListener(new View.OnClickListener(){
      @Override
      public void onClick(View v) {
         displayKeyboard(IPEt);
      }
   });
```
```java
    private void displayKeyboard(TextView txt){
        InputMethodManager imm = (InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
        imm.showSoftInput(txt,0);
        // imm.toggleSoftInputFromWindow(txt.getApplicationWindowToken(),InputMethodManager.SHOW_FORCED,0);
    }
```