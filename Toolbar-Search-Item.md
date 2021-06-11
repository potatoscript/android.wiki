1. Create a search item in the menu with `app:actionViewClass="androidx.appcompat.widget.SearchView"`
```xml   
   <item
        android:id="@+id/action_search"
        android:title="Search"
        app:showAsAction="always"
        android:icon="@android:drawable/ic_menu_search"
        app:actionViewClass="androidx.appcompat.widget.SearchView" />
```
- if you want to use your own icon on the search button -> use `collapseActionView` at the icon
```xml
   <item
        android:id="@+id/action_search"
        android:title="Search"
        app:showAsAction="always"
        android:icon="@android:drawable/ic_menu_search|withText|collapseActionView"
        app:actionViewClass="androidx.appcompat.widget.SearchView" />
``` 


2. search item text change listener
```java
public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater inflater = getMenuInflater();
        inflater.inflate(R.menu.menu_itemlist, menu);

        MenuItem menuItem = menu.findItem(R.id.action_search);
        SearchView searchView = (SearchView) menuItem.getActionView();
        searchView.setQueryHint("Search Item");

        searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
            @Override
            public boolean onQueryTextSubmit(String query) {
                return false;
            }

            @Override
            public boolean onQueryTextChange(String newText) {
                Cursor cursor = sqLiteHelper.getData("SELECT * FROM " +
                        Constants.TABLE_NAME + " WHERE " + Constants.C_REMARK + " LIKE '%" + newText + "%' ");
                list.clear();
                barcodeArray.clear();
                getListData(cursor);

                return true;
            }
        });

        return super.onCreateOptionsMenu(menu);
    }

```






