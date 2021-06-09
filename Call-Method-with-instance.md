1. MainActivity.java
```c#
public class MainActivity extends AppCompatActivity {
    private static MainActivity instance;
    public static MainActivity getInstance(){
        return instance;
    }

   protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        instance = this;
   }

   public void myMethod(){
   
   }

}
```
2. OtherClass.java
```c#
public Class OtherClass(){
   // call the method
   MainActivity.getInstance().myMethod();
}
```

