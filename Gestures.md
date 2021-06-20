- Android provides special types of touch screen events such as pinch , double tap, scrolls , long presses and flinch.<br> 
  These are all known as gestures. <br>
  Android provides GestureDetector class to receive motion events and tell us that these events correspond to gestures or not.

- reference link `https://developer.android.com/training/gestures/detector.html`

1. Detecting the Gestures by setting up the Touch Event
```java
   public class OnSwipListener implements View.OnTouchListener {
       
   }
```
2. And Implement the onTouch Method // it is the gateway to the other gesture interface
```java
    @Override
    public boolean onTouch(View v, MotionEvent event) {

        return gestureDetector.onTouchEvent(event);
    }
```
3. Set the Listener to the view that going to listen to
```java
   protected void onCreate(Bundle savedInstanceState){
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

      imageView.setOnTuchListener(this);

   }
```
4. Implement the gesture listener
```java
   public class OnSwipListener implements View.OnTouchListener, GestureDetector.OnGestureListener {
      
       public boolean onTouch(View view, MotionEvent motionEvent){

           // you can use the view.getId to get the specify object for the touching methods
          if(view.getId() == R.id.image1){
               mGestureDetector.onTouchEvent(motionEvent);
               return true;
          }

          return true;//this one have to be true to let the gesture detect the onTouchListener
       }
       /* GestureDetector */
       public boolean onDown(MotionEvent motionEvent){ 
           Log.d("MainActivity","onDown called");
           return false;
       }
       public void onShowPress(MotionEvent motionEvent){ return false;}
       public boolean onSingleTapUp(MotionEvent motionEvent){return false;}
       public boolean onScroll(MotionEvent motionEvent, MotionEvent motionEvent1, float v, float v1){ return false;}
       public void onLongPress(MotionEvent motionEvent){}
       public boolean onFling(MotionEvent motionEvent, MotionEvent motionEvent1, float v, float v1){ return false;}


   }
```
5. In order to use the GestureDetector we need a GestureDetector object
```java
     private GestureDetector mGestureDetector;

     protected void onCreate(Bundle savedInstanceState){
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

      imageView.setOnTuchListener(this);
 
      mGestureDetector = new GestureDetector(this, this); // one for the context and one for the interface listener

   }
```
```java
    // this method will trigger when the imageView was been touched
    public boolean onTouch(View v, MotionEvent event) {

        return gestureDetector.onTouchEvent(event);
    }
```

- Motion Action
```java
public boolean onTouch(View view, MotionEvent motionEvent){

    String TAG = "MainActivity";     

    int action = motionEvent.getAction();
    switch(action){
       case (MotionEvent.ACTION_DOWN) : 
          Log.d(TAG, "Ation was DOWN");
          return true;
       case (MotionEvent.ACTION_MOVE):
          Log.d(TAG, "onTouch: (x,y): ("+ motionEvent.getX() +" , "+ motionEvent.getY() +")");
          return true;
       case (MotionEvent.ACTION_UP):
          Log.d(TAG, "Ation was UP");
          return true;
       case (MotionEvent.ACTION_CANCEL):
          Log.d(TAG, "Ation was CANCEL");
          return true;
       case (MotionEvent.ACTION_OUTSIDE):
          Log.d(TAG, "Movement occurred outside bounds of current screen element");
          return true;
       default :  
          return super.onTouchEvent(motionEvent);
    }
}  
```

- OnDragListener
```java
public class MainActivity extends AppCompatActivity implements
       View.OnTouchListener,
       GestureDetector.OnGestureListener,
       View.OnDragListener{


      public void onLongPress(MotionEvent motionEvent){
          Log.d(TAG, "onLongPress called");
       
          // set the onDrag method in the onLongPress method that way the onLongPress method would not trigger until you held your finger on the screen for more than 500milisecond
          // and we need something to drag so we create a basic drag shadow
          View.DragShadowBuilder builder = new View.DragShadowBuilder(mImageView1);
          mImageView1.startDrag( data: null, builder, mvLocalState: null, flags: 0);
          // and finally set the onDragListener to the shadow
          builder.getView().setOnDragListener(this);
      }

      public boolean onDrag(View view, DragEvent dragEvent){
          switch(dragEvent.getAction()){
              case DragEvent.ACTION_DRAG_STARTED:
                  Log.d(TAG, "onDrag: drag started.");
                  return true;
              case DragEvent.ACTION_DRAG_ENTERED:
                  Log.d(TAG, "onDrag: drag entered");
                  return true;
              case DragEvent.ACTION_DRAG_LOCATION:
                  Log.d(TAG, "onDrag: current point: ("+ dragEvent.getX() + ","+ dragEvent.getY() +" )" );
                  return true;
              case DragEvent.ACTION_DRAG_EXITED:
                  Log.d(TAG, "onDrag: exited");
                  return true;
              case DragEvent.ACTION_DROP:
                  Log.d(TAG, "onDrag: dropped");
                  return true;
              case DragEvent.ACTION_DRAG_ENDED:
                  Log.d(TAG, "onDrag: ended.");
                  return true;

               // An unknown action type was received.
               default:
                  Log.d(TAG, "Unknown action type received by OnStartDragListener.");
                  break;
          };
      }
}

```
- OnDoubleTapListener `GestureDetector.OnDoubleTapListener`
```java
public class MainActivity extends AppCompatActivity implements
           View.OnTouchListener,
           GestureDetector.OnGestureListenner,
           View.OnDragListener,
           GestureDetector.OnDoubleTapListener{

           private static final String TAG = "MainActivity";


           public boolean onSingleTapConfirmed(MotionEvent motionEvent){
               return false;
           }
           public boolean onDoubleTap(MotionEvent motionEvent){
               return false;
           }
           // onDoubleTapEvent was triggered when something happen in between the first tap and the second tap
           public boolean onDoubleTapEvent(MotionEvent motionEvent){
               return false;
           }

}
```









