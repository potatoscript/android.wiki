```java
Runnable repeatChecker = new Runnable() {
        @Override
        public void run() {
            try{
                checkRowForThree();
            }finally {
                final Handler handler = new Handler();
                handler.postDelayed(repeatChecker,interval);
            }
        }
    };

    void startRepeat(){
        repeatChecker.run();
    }
```