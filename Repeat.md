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
- To stop the runnable
```java
handler.removeCallbacks(counterRun);
```


