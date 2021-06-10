### Home

* [Create a helper class called SQLHelper.java](#SQLHelper.java)
* [Implement the SQLHelper.java](#MainActivity.java)
* [Check the database with SQLiteStudio](#SQLiteStudio)

[home](#Home)
## SQLHelper.java
```java
public class SQLiteHelper extends SQLiteOpenHelper {

    public SQLiteHelper(@Nullable Context context) {
        super(context, Constants.DB_NAME, null, Constants.DB_VERSION);
    }

    //this is called the first time a database is accessed. There should be code in here to create a new database
    @Override
    public void onCreate(SQLiteDatabase db) {
        //create table on the db
        db.execSQL(Constants.CREATE_TABLE);
    }

    // this is called if the database version number changes. It prevents previous users apps from breaking when you change the database
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        //upgrade database (if there is any structure change the db version)
        db.execSQL("DROP TABLE IF EXISTS " + Constants.TABLE_NAME);
        //after drop the old table recreate it again
        onCreate(db);
    }

    public void queryData(String sql) {
        SQLiteDatabase database = getWritableDatabase();
        database.execSQL(sql);
    }

    //insert data into database
    //public void insertData(String name, String barcode, byte[] image, Double number) {
    public void insertData(String ip) {
        SQLiteDatabase database = getWritableDatabase();

        String select = "SELECT " + Constants.C_IP + " FROM " + Constants.TABLE_NAME ;
        Cursor cursor = getData(select);
        int gotdata = 0;
        while (cursor.moveToNext()) {
            gotdata = 1;
        }
        if (gotdata == 0) {
            String sql = "INSERT INTO " + Constants.TABLE_NAME + " VALUES (NULL, ?)";
            SQLiteStatement statement = database.compileStatement(sql);
            statement.clearBindings();

            statement.bindString(1, ip);

            statement.executeInsert();

            statement.close();
        } else {

            String update = "UPDATE " + Constants.TABLE_NAME +
                    " SET " + Constants.C_IP+ " = ?  ";
            SQLiteStatement statement = database.compileStatement(update);
            statement.bindString(1, ip);
            statement.executeUpdateDelete();
            statement.close();
        }

        database.close();
    }

    public void importData(String ip) {
        SQLiteDatabase database = getWritableDatabase();
        String sql = "INSERT INTO " + Constants.TABLE_NAME + " VALUES (NULL, ?)";
        SQLiteStatement statement = database.compileStatement(sql);
        statement.clearBindings();

        statement.bindString(1, ip);

        statement.executeInsert();

        statement.close();

        database.close();
    }

    //delete data into database
    public void deleteData(String ip) {
        SQLiteDatabase database = getWritableDatabase();
        String sql = "DELETE FROM " + Constants.TABLE_NAME + " WHERE " + Constants.C_IP + " = '" + ip + "'";

        SQLiteStatement statement = database.compileStatement(sql);

        statement.executeUpdateDelete();

        statement.close();
        database.close();
    }

    public Cursor getData(String sql) {
        SQLiteDatabase database = getReadableDatabase();
        return database.rawQuery(sql, null);
    }
}
```

[home](#Home)
## MainActivity.java
```java
public class MainActivity extends AppCompatActivity {
    
    public static SQLiteHelper sqLiteHelper = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        // read database data
        try{
            sqLiteHelper = new SQLiteHelper(this);
            Cursor cursor = sqLiteHelper.getData("SELECT " + Constants.C_IP + " FROM " + Constants.TABLE_NAME);
            while (cursor.moveToNext()) {
                String name = cursor.getString(0);
                IPEt.setText(name);
            }
        } catch (Exception e) {
            //Toast.makeText(MainActivity.this, e.toString(), Toast.LENGTH_SHORT).show();
            IPEt.setText(getLocalAddress());
        }

    }

    // add data into database
    public void Add(View view) {
        //create the database
        sqLiteHelper = new SQLiteHelper(this);
        sqLiteHelper.insertData(IPEt.getText().toString());
        Toast.makeText(getApplicationContext(), "Added Successfully", Toast.LENGTH_SHORT).show();
    }


}
```

[home](#Home)
## SQLiteStudio
1. Download SQLiteStudio
2. Copy the database from the device to the SQLiteStudio
   - View -> Tool Windows -> Device File Explorer -> data -> data -> 
     com.potato.myprojectname -> databases -> mydb.db
   - copy the `mydb.db` to the SQLiteStudio
    




