```java
   final Handler handler = new Handler();
   handler.postDelayed(new Runnable() {
       @Override
       public void run() {
          Glide.with(MainActivity.this).load("http://"+MainActivity.this.getTitle()+"/game/dice-0.jpg").into(imageView);
       }
   },3000);
```

```java
   Runnable repeatChecker = new Runnable() {
        @Override
        public void run() {
            try{
                checkRowForThree();
            }finally {
                handler.postDelayed(repeatChecker,interval);
            }
        }
    };

    void startRepeat(){
        repeatChecker.run();
    }
```