### home

|||
|---|---|
| ■ [Create board of ImageView](#ImageView-Board)||
| ■ [ImageView OnSwipeListener](#ImageView-OnSwipeListener)||
| ■ [Interchange ImageView](#Interchange-ImageView)||

[home](#home)
### ImageView-Board
1. create the object
```xml
 <GridLayout
        android:id="@+id/board"
        android:layout_width="match_parent"
        android:layout_height="300dp"/>
```
2. set the constant
```java
int widthOfBlock, noOfBlocks = 8, widthOfScreen;

    int[] dices = {
            R.raw.dice00,
            R.raw.dice01,
            R.raw.dice00,
            R.raw.dice02,
            R.raw.dice00,
            R.raw.dice03,
            R.raw.dice00,
            R.raw.dice04,
            R.raw.dice00,
            R.raw.dice05,
            R.raw.dice00,
            R.raw.dice06
    };
```
3. Create the board
```java
public void createBoard(){
        GridLayout gridLayout = findViewById(R.id.board);
        gridLayout.setRowCount(noOfBlocks);
        gridLayout.setColumnCount(noOfBlocks);
        //since we want square
        gridLayout.getLayoutParams().width=widthOfScreen;
        gridLayout.getLayoutParams().height = widthOfScreen;
        for(int i=0;i<noOfBlocks*noOfBlocks;i++){
            ImageView image = new ImageView(this);
            image.setId(i);
            image.setLayoutParams(new
                    ViewGroup.LayoutParams(widthOfBlock,widthOfBlock));
            image.setMaxHeight(widthOfBlock);
            image.setMaxWidth(widthOfBlock);
            int randomCandy = (int)Math.floor(Math.random()*dices.length);
            image.setImageResource(dices[randomCandy]);
            dice.add(image);
            gridLayout.addView(image);
        }

    }
```

[home](#home)
### ImageView-OnSwipeListener
1. Create a class called `OnSwipeListener`
```java
public class OnSwipeListener implements View.OnTouchListener {

    public GestureDetector gestureDetector;

    Context context2;

    ////this one important it will trigger the gestureDetector
    @Override
    public boolean onTouch(View v, MotionEvent event) {
        return gestureDetector.onTouchEvent(event);
    }

    public OnSwipeListener(Context context){
        context2 = context;
        gestureDetector = new GestureDetector(context, new GestureListener());
    }
    private final class GestureListener extends GestureDetector.SimpleOnGestureListener
    {
        public static final int SWIPE_THRESOLD =100;
        public static final int SWIPE_VLOCITY_THRESOLD = 100;

        @Override
        public boolean onDown(MotionEvent e) {
            return true;
        }

        @Override
        public boolean onFling(MotionEvent e1, MotionEvent e2, float velocityX, float velocityY) {
            boolean result = false;
            float yDiff = e2.getY()-e1.getY();
            float xDiff = e2.getX()-e1.getX();

            // goto left or right
            if(Math.abs(xDiff) > Math.abs(yDiff)){
                if(Math.abs(xDiff) > SWIPE_THRESOLD && Math.abs(velocityX)>SWIPE_VLOCITY_THRESOLD){
                    if(xDiff>0){
                        onSwipeRight();
                    }
                    else {
                        onSwipeLeft();
                    }
                    result = true;
                }
            }
            else if(Math.abs(yDiff) > SWIPE_THRESOLD && Math.abs(velocityY)>SWIPE_VLOCITY_THRESOLD) {
                if(yDiff>0){
                    onSwipeDown();
                }
                else{
                    onSwipeUp();
                }
                result = true;

            }

             return result;
        }
    }

    void onSwipeLeft()
    {

    }
    void onSwipeRight()
    {

    }
    void onSwipeUp()
    {

    }
    void onSwipeDown()
    {

    }

}
```
2. Create a ArrayList `ArrayList<ImageView> dice = new ArrayList<>();`<br>
3. Add the imageView in the board into the ArrayList `dice.add(image);` in the `createBoard()`
```java
public void createBoard(){
   // other code ...
   for(int i=0;i<noOfBlocks*noOfBlocks;i++){
       ImageView image = new ImageView(this);
       image.setId(i);
       image.setLayoutParams(new ViewGroup.LayoutParams(widthOfBlock,widthOfBlock));
       image.setMaxHeight(widthOfBlock);
       image.setMaxWidth(widthOfBlock);
       int randomCandy = (int)Math.floor(Math.random()*dices.length);
       image.setImageResource(dices[randomCandy]);
       dice.add(image);
       gridLayout.addView(image);
   }
}
```
4. Finally set the `setOnTouchListener` to each of the imageView inside the board <br>
   - you have to `@SuppressLint("ClickableViewAccessibility")`
```java
    for(ImageView imageView2 : dice){
            imageView2.setOnTouchListener(new OnSwipeListener(MainActivity.this){
                @Override
                void onSwipeLeft() {
                    super.onSwipeLeft();
                    Toast.makeText(MainActivity.this,"Left",Toast.LENGTH_SHORT).show();
                }

                @Override
                void onSwipeRight() {
                    super.onSwipeRight();
                    Toast.makeText(MainActivity.this,"Right",Toast.LENGTH_SHORT).show();
                }

                @Override
                void onSwipeUp() {
                    super.onSwipeUp();
                    Toast.makeText(MainActivity.this,"Up",Toast.LENGTH_SHORT).show();
                }

                @Override
                void onSwipeDown() {
                    super.onSwipeDown();
                    Toast.makeText(MainActivity.this,"Down",Toast.LENGTH_SHORT).show();
                }
            });
     }
```

[home](#home)
### Interchange-ImageView
```java
    int widthOfBlock, noOfBlocks = 8, widthOfScreen;
    int diceToBeDrag,diceToBeReplace,noDice;
```
- add setTag `image.setTag(dices[randomCandy])`
```java
    public void createBoard(){
       //.........
        image.setImageResource(dices[randomCandy]);
        image.setTag(dices[randomCandy]);
       //..........
    }
```
```java
     void onSwipeLeft() {
           super.onSwipeLeft();
           diceToBeDrag = imageView.getId();
           diceToBeReplace = diceToBeDrag-1;
           diceInterChange();
     }
```
```java
    private void diceInterChange(){
        int background = (int) dice.get(diceToBeReplace).getTag();
        int background2 = (int) dice.get(diceToBeDrag).getTag();
        dice.get(diceToBeDrag).setImageResource(background);
        dice.get(diceToBeReplace).setImageResource(background2);
        dice.get(diceToBeDrag).setTag(background);
        dice.get(diceToBeReplace).setTag(background2);
    }

```







