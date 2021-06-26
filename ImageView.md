### home
|||
|---|---|
| ■ [Access resource with dynamic name](#Dynamic-Name)||
| ■ [Get Image from Internet](#Get-Internet-image)|'https://github.com/bumptech/glide'|
| ■ [Get Image from drawable](#Get-drawable-image)|'setImageResource'|
| ■ [Get Image Resource](#Get-Image-Resource)|How to get Image Resource|
| ■ [gif image in ImageView from drawable](#gif-image)|Adding gif image in an imageView from Resource|

- set Background
```java
Bitmap bitmap = BitmapFactory.decodeResource(context.getResources(), R.drawable.image1);
LinearLayout.setBackgroundDrawable(new BitmapDrawable(bitmap));
```

[home](#home)
### Dynamic-Name
`int id = getResources().getIdentifier(imageName, type, package);`<br>
This will get you the ID of the resource you are looking for. <br>
With it you can then access the resource from the R class.
```java
   final int dice1 = new Random().nextInt(7-1)+1;
   final int dice2 = new Random().nextInt(7-1)+1;
   String d = String.valueOf(dice1)+String.valueOf(dice2);
  int id = getResources().getIdentifier("dice"+d,"drawable",getPackageName());
  imageView.setImageResource(id);
```
- you also can specify the image directory by <br> 
`int id = getResources().getIdentifier('com.my.app:drawable/myImage','drawable',getPackageName())`

[home](#home)
### Get-Internet-image
1. install the library from 'https://github.com/bumptech/glide'
  - set `mavenCentral()` in bundle.gradle(Project)
```xml
    repositories {
        google()
        jcenter()
        mavenCentral()

    }
```
  - set `mavenCentral()` in bundle.gradle(App)
```xml
    implementation 'com.github.bumptech.glide:glide:4.10.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.10.0'
```
2. Load the image into our imageView
```java
   ImageView imageView;
   imageView = findViewById(R.id.imageView);
   Glide.with(this).load("http://your-ipv4-address/game/dice.gif").into(imageView);
```

Other Approach but not working for me <br>
```java
   Bitmap bitmap = getImageBitmap("http://192.168.123.37/game/dice.gif");
   imageView.setImageBitmap(bitmap);
```
```java
    private Bitmap getImageBitmap(String url){
        Bitmap bm = null;
        try{
            URL aURL=new URL(url);
            URLConnection conn = aURL.openConnection();
            conn.connect();
            InputStream is = conn.getInputStream();
            BufferedInputStream bis = new BufferedInputStream(is);
            bm = BitmapFactory.decodeStream(bis);
            bis.close();
            is.close();
        }catch(IOException e){

        }
        return bm;
    }

```

Note: setImgeUri only work for local Uri not URL to an image on the network


[home](#home)
### Get-drawable-image
```java
   imageView.setImageResource(R.drawable.dice0);
```

[home](#home)
### Get-Image-Resource
```java
imageButton.setImageResource(R.drawable.your_resource);
imageButton.setTag(R.drawable.your_resource);

Integer resource = (Integer) imageButton.getTag();

if(resource == R.drawable.your_resource){
    // do something
}else {
}
```

[home](#home)
### gif-image
1. add the library
```xml
   implementation 'pl.droidsonroids.gif:android-gif-drawable:1.2.17'
```
2. in the layout change the imageView to `pl.droidsonroids.gif.GifImageView`
```xml
<pl.droidsonroids.gif.GifImageView
        android:id="@+id/imageView"
        android:layout_width="0dp"
        android:layout_height="150dp"
        android:visibility="visible"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/scanner_view"
        app:layout_constraintTop_toTopOf="parent"
        tools:visibility="visible" />
```
3. add the gif file (dice.gif) to your imageView 
```java
   ImageView imageView;
   imageView = findViewById(R.id.imageView);
   imageView.setImageResource(R.drawable.dice);
```

















