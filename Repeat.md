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