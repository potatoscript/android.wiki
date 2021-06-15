### home
|||
|---|---|
| ■ [Get Image from Internet](#Get-Internet-image)|'https://github.com/bumptech/glide'|
| ■ [Get Image from drawable](#Get-drawable-image)|'setImageResource'|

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

 









