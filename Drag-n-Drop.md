### home

|||
|---|---|
| 1. [Install library](#Install-library)||
| 2. [Create Interface OnStartDragListener](#Create-Interface-OnStartDragListener)|`OnStartDragListener`|
| 3. [Create Interface ItemTouchHelperAdapter](#Create-Interface-ItemTouchHelperAdapter)|`ItemTouchHelperAdapter`|
| 4. [Create Interface ItemTouchHelperViewHolder](#Create-Interface-ItemTouchHelperViewHolder)|`ItemTouchHelperViewHolder`|
| 5. [ItemTouchHelperCallback](#ItemTouchHelperCallback)|`ItemTouchHelperCallback`|
| 6. [Create a Layout called Layout_item](#Layout_item)||
| 7. [Create RecyclerAdapter](#RecyclerAdapter)||
| 8. [Create a Recyclerview in main_layout](#Recyclerview-in-main_layout)||
| 9. [Assign data into the Recyclerview in MainActivity](#MainActivity)||

[home](#home)
### Install-library
```xml
    implementation 'com.google.android.material:material:1.3.0'
    implementation 'com.jakewharton:butterknife:10.1.0'
    annotationProcessor 'com.jakewharton:butterknife-compiler:10.1.0'
```

[home](#home)
### Create-Interface-OnStartDragListener
```java
import androidx.recyclerview.widget.RecyclerView;

public interface OnStartDragListener {
    void onStartDrag(RecyclerView.ViewHolder viewHolder);
}
```

[home](#home)
### Create-Interface-ItemTouchHelperAdapter
```java
public interface ItemTouchHelperAdapter {
    boolean onItemMove(int fromPosition, int toPosition);
    void onItemDismiss(int position);
}
```

[home](#home)
### Create-Interface-ItemTouchHelperViewHolder
```java 
public interface ItemTouchHelperViewHolder {
    void onItemSelected();
    void onItemClear();
}
```

[home](#home)
### ItemTouchHelperCallback
```java
 class ItemTouchHelperCallback extends ItemTouchHelper.Callback {
    public static final float ALPHA_FULL = 1.0f;
    private final ItemTouchHelperAdapter adapter;

    public ItemTouchHelperCallback(ItemTouchHelperAdapter adapter) {
        this.adapter = adapter;
    }

    //Ctrl + O

    @Override
    public boolean isLongPressDragEnabled() {
        return true;
    }

    @Override
    public boolean isItemViewSwipeEnabled() {
        return true;
    }

    @Override
    public int getMovementFlags(@NonNull RecyclerView recyclerView, @NonNull RecyclerView.ViewHolder viewHolder) {
        if(recyclerView.getLayoutManager() instanceof GridLayoutManager)
        {
            final int draFlags = ItemTouchHelper.UP | ItemTouchHelper.DOWN | ItemTouchHelper.LEFT | ItemTouchHelper.RIGHT;
            final int swipeFlags = 0;
            return makeMovementFlags(draFlags,swipeFlags);
        }
        else
        {
            final int draFlags = ItemTouchHelper.UP | ItemTouchHelper.DOWN;
            final int swipeFlags = ItemTouchHelper.START | ItemTouchHelper.END;
            return makeMovementFlags(draFlags,swipeFlags);
        }
    }

    @Override
    public boolean onMove(@NonNull RecyclerView recyclerView, @NonNull RecyclerView.ViewHolder viewHolder, @NonNull RecyclerView.ViewHolder target) {
        if(viewHolder.getItemViewType()!=target.getItemViewType())
            return false;
        adapter.onItemMove(viewHolder.getAdapterPosition(),target.getAdapterPosition());
        return true;
    }

    @Override
    public void onSwiped(@NonNull RecyclerView.ViewHolder viewHolder, int direction) {
        adapter.onItemDismiss(viewHolder.getAdapterPosition());
    }

    @Override
    public void clearView(@NonNull RecyclerView recyclerView, @NonNull RecyclerView.ViewHolder viewHolder) {
        super.clearView(recyclerView, viewHolder);

        viewHolder.itemView.setAlpha(ALPHA_FULL);
        if(viewHolder instanceof ItemTouchHelperViewHolder)
        {
            ItemTouchHelperViewHolder itemTouchHelperViewHolder = (ItemTouchHelperViewHolder) viewHolder;
            itemTouchHelperViewHolder.onItemClear();
        }
    }
    @Override
    public void onChildDrawOver(@NonNull Canvas c, @NonNull RecyclerView recyclerView, RecyclerView.ViewHolder viewHolder, float dX, float dY, int actionState, boolean isCurrentlyActive) {
        if(actionState==ItemTouchHelper.ACTION_STATE_SWIPE)
        {
            final float alpha = ALPHA_FULL-Math.abs(dX)/(float)viewHolder.itemView.getWidth();
            viewHolder.itemView.setAlpha(alpha);
            viewHolder.itemView.setTranslationX(dX);
        }
        else
        {
            super.onChildDrawOver(c, recyclerView, viewHolder, dX, dY, actionState, isCurrentlyActive);
        }

    }
}
```

[home](#home)
### Layout_item
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:card_view="http://schemas.android.com/apk/res-auto"
    android:id="@+id/item"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginBottom="16dp"
    card_view:cardCornerRadius="8dp"
    card_view:cardUseCompatPadding="true">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:id="@+id/txt_number"
            android:text="1"
            android:textSize="50sp"
            android:textStyle="bold"
            android:layout_centerHorizontal="true"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:gravity="center"
            android:padding="10dp"/>

        <TextView
            android:id="@+id/txt_title"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentBottom="true"
            android:layout_below="@+id/txt_number"
            android:background="#1976D2"
            android:gravity="center_horizontal"
            android:paddingBottom="8dp"
            android:text="@string/app_name"
            android:textColor="#ffffff"
            android:textSize="13sp" />

    </RelativeLayout>
</androidx.cardview.widget.CardView>
```

[home](#home)
### RecyclerAdapter
```java
public class RecyclerAdapter extends RecyclerView.Adapter<RecyclerAdapter.MyViewHodler>
implements ItemTouchHelperAdapter{

    Context context;
    List<String> stringList;
    OnStartDragListener listener;

    public RecyclerAdapter(Context context, List<String> stringList, OnStartDragListener listener) {
        this.context = context;
        this.stringList = stringList;
        this.listener = listener;
    }

    @NonNull
    @Override
    public MyViewHodler onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        return new MyViewHodler(LayoutInflater.from(context).inflate(R.layout.layout_item,parent,false));

    }

    @SuppressLint("ClickableViewAccessibility")
    @Override
    public void onBindViewHolder(@NonNull MyViewHodler holder, int position) {
        holder.txt_number.setText(new StringBuilder().append(position+1));
        holder.txt_title.setText(stringList.get(position));
        holder.item.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent motionEvent) {
                final int action = motionEvent.getAction();
                if(action==MotionEvent.ACTION_DOWN)
                    listener.onStartDrag(holder);
                return false;
            }
        });
    }

    @Override
    public int getItemCount() {
        return stringList.size();
    }

    @Override
    public boolean onItemMove(int fromPosition, int toPosition) {
        Collections.swap(stringList,fromPosition,toPosition);
        notifyItemMoved(fromPosition,toPosition);
        return true;
    }

    @Override
    public void onItemDismiss(int position) {
        stringList.remove(position);
        notifyItemRemoved(position);
    }

    public class MyViewHodler extends RecyclerView.ViewHolder {
        @BindView(R.id.txt_title)
        TextView txt_title;
        @BindView(R.id.txt_number)
        TextView txt_number;
        @BindView(R.id.item)
        CardView item;

        Unbinder unbinder;
        public MyViewHodler(@NonNull View itemView) {
            super(itemView);
            unbinder = ButterKnife.bind(this,itemView);

        }
    }
}

```

[home](#home)
### Recyclerview-in-main_layout
```xml
<androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginStart="8dp"
        android:layout_marginEnd="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/ListView"
        app:layout_constraintTop_toTopOf="@+id/imageView" />

```

[home](#home)
### MainActivity
```java
    @BindView(R.id.recycler_view)
    RecyclerView recyclerView;
    ItemTouchHelper itemTouchHelper;
```
- call the init and generateItem
```java
   protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        ///drag and drop
        init();
        generateItem();
   }
```
```java
    private void init(){
        ButterKnife.bind(this);

        recyclerView.setHasFixedSize(true);
        GridLayoutManager layoutManager = new GridLayoutManager(this,2);
        recyclerView.setLayoutManager(layoutManager);
    }
```
```java
    private void generateItem(){
        List<String>data=new ArrayList<>();
        data.addAll(Arrays.asList(
               "one","two","three","four","five","six","seven","eight","nine","ten",
               "eleven","twelve","thirteen","fourteen","fifteen"
        ));

        //set adapter
        RecyclerAdapter adapter = new RecyclerAdapter(this, data, viewHolder -> {
           itemTouchHelper.startDrag(viewHolder);
        });

        recyclerView.setAdapter(adapter);
        ItemTouchHelper.Callback callback = new ItemTouchHelperCallback(adapter);
        itemTouchHelper = new ItemTouchHelper(callback);
        itemTouchHelper.attachToRecyclerView(recyclerView);

    }
```








