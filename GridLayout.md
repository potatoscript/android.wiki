### home

|||
|---|---|
| ■ [Create board of ImageView](#ImageView-Board)||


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









