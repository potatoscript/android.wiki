1. create a folder and putting your music file into it
   `res`->`raw`->`mySound.m4a`

2. Play the sound
```java
MediaPlayer rollingdice;

public void onRoll(View v){
    rollingdice = MediaPlayer.create(getApplicationContext(),R.raw.dicerolling);
    rollingdice.start();
}
```
3. Stop the sound
```java
   rollingdice.release();
```


