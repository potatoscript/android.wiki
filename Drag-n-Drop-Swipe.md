1. Create Drop Object (GridLayout)
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFFFF"
    android:orientation="vertical"
    android:focusableInTouchMode="true"
    tools:context="com.potato.mysqlproject.MainActivity">

    <GridLayout
        android:id="@+id/board"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/param1" />


</androidx.constraintlayout.widget.ConstraintLayout>

```
2. Create the Drag item (imageView)
```java
int[] dices = {
            R.raw.dice01,
            R.raw.dice02,
            R.raw.dice03,
            R.raw.dice04,
            R.raw.dice05,
            R.raw.dice06
    };

public ArrayList<ImageView> dice = new ArrayList<>();

public void createBoard(){
        Score = 0;
        score.setText("0");
        dice.clear();
        for(int i=0;i<noOfBlocks*noOfBlocks;i++){
            ImageView image = new ImageView(this);
            image.setId(i);
            image.setLayoutParams(new
                    ViewGroup.LayoutParams(widthOfBlock,widthOfBlock));
            image.setMaxHeight(widthOfBlock);
            image.setMaxWidth(widthOfBlock);
            int randomCandy = (int)Math.floor(Math.random()*dices.length);
            image.setImageResource(dices[randomCandy]);
            image.setTag(dices[randomCandy]);
            dice.add(image);
            gridLayout.addView(image);
        }
}
```
3. Create OnDragListener Class and assign it to the Drop object `R.id.board`
```java
public class OnDragListener implements View.OnDragListener {

    public GestureDetector gestureDetector;
    private  Context context2;

    float x,y;
    @Override
    public boolean onDrag(View v, DragEvent event) {
        int action = event.getAction();
        View view = (View)event.getLocalState(); // this is the imageVIew Item that you dragging
        ViewGroup owner = (ViewGroup)view.getParent();

        switch (action){
            case DragEvent.ACTION_DRAG_STARTED:
                x=view.getX();
                y=view.getY();
                //Toast.makeText(context2, String.valueOf(x),Toast.LENGTH_SHORT).show();
                break;
            case DragEvent.ACTION_DRAG_ENTERED:

                break;
            case DragEvent.ACTION_DRAG_EXITED:
                break;
            case DragEvent.ACTION_DROP:

                view.setVisibility(View.VISIBLE);

                float yDiff = event.getY()-y;
                float xDiff = event.getX()-x;
                if(Math.abs(xDiff) > Math.abs(yDiff)){
                    if(Math.abs(xDiff) > 100 ){
                        if(xDiff>0){
                            Toast.makeText(context2, "go right",Toast.LENGTH_SHORT).show();
                        }
                        else {
                            //Toast.makeText(context2, "go left",Toast.LENGTH_SHORT).show();
                            int diceToBeDrag = view.getId();
                            int diceToBeReplace = diceToBeDrag-1;
                            onSwipeLeft(diceToBeDrag,diceToBeReplace);
                        }

                    }
                }
                else if(Math.abs(yDiff) > 100 ) {
                    if(yDiff>0){
                        Toast.makeText(context2, "go down",Toast.LENGTH_SHORT).show();
                    }
                    else{
                        Toast.makeText(context2, "go up",Toast.LENGTH_SHORT).show();
                    }


                }

                break;
            case DragEvent.ACTION_DRAG_ENDED:
                break;
        }

        return true;
    }

    public OnDragListener(Context context){
        context2 = context;

    }

    void onSwipeLeft(int i,int i2)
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
- in the MainActivity.java
```java
      findViewById(R.id.board).setOnDragListener(new OnDragListener(MainActivity.this){
            /////******yueeessssssssssssssss i can drop and change the order now hahahahaha
            @Override
            void onSwipeLeft(int i, int i2) {
                super.onSwipeLeft(i, i2);
                diceToBeDrag = i;
                diceToBeReplace = i2;
                diceInterChange();
            }
      });
```
4. Create OnSwipListener Class and assign it to the imageView object 
- OnSwipListener.java
```java
package com.potato.mysqlproject;

import android.content.ClipData;
import android.content.Context;
import android.util.Log;
import android.view.DragEvent;
import android.view.GestureDetector;
import android.view.MotionEvent;
import android.view.View;
import android.widget.Toast;

public class OnSwipListener implements View.OnTouchListener{
    public GestureDetector gestureDetector;

    Context context2;

    int X = 0;
    int Y = 0;

    float x,y;

    @Override
    public boolean onTouch(View v, MotionEvent motionEvent) {

        final int SWIPE_THRESOLD =100;
        final int SWIPE_VLOCITY_THRESOLD = 100;

        ClipData data = ClipData.newPlainText("","");
        View.DragShadowBuilder shadowBuilder = new View.DragShadowBuilder(v);

        if(motionEvent.getAction()==MotionEvent.ACTION_DOWN){

            //v.startDragAndDrop(data,shadowBuilder,(View)motionEvent.getLocalState(), View.)
            v.startDrag(data,shadowBuilder,v,0);
            v.setVisibility(View.INVISIBLE);

            x = v.getX();
            y = v.getY();
            //Constants m = new Constants();
            //m.diceToBeDrag = v.getId();


        }
        else if(motionEvent.getAction()==MotionEvent.ACTION_MOVE){

        }

        else{

        }



        return gestureDetector.onTouchEvent(motionEvent);
    }
    public OnSwipListener(Context context){
        context2 = context;
        gestureDetector = new GestureDetector(context, new GestureListener());
    }



    private final class GestureListener extends GestureDetector.SimpleOnGestureListener
    {
        public static final int SWIPE_THRESOLD =100;
        public static final int SWIPE_VLOCITY_THRESOLD = 100;



/*
        @Override
        public void onLongPress(MotionEvent e) {
            super.onLongPress(e);
            onLongP(e);
        }
*/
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

}

```
- MainActivity.java
```java
   for(ImageView imageView : dice){
       imageView.setOnTouchListener(new OnSwipListener(MainActivity.this){

       });
   }
```




