## Android Network Library
ตัว Lib มีหลายอันให้เลือกใช้ แต่ Retrofit + OKHttp ออกแบบมาเพื่อการทำ RESTFul APi โดยเฉพาะ

***

# Homework Link
[Medium](https://blog.nutchy.me/lazyinstagram-89373c1ea614)


Link สำหรับคนที่ไม่ค่อยเข้าใจเรื่อง Recycler 
- [RecyclerView สิ่งใหม่ที่กูเกิ้ลหวังว่าจะทำให้แอพฯแอนดรอยด์ดีขึ้น](https://nuuneoi.com/blog/blog.php?read_id=758)
- [ว่าด้วยเรื่อง Recycler View กับการใช้งานจริงในแบบฉบับเจ้าของบล็อก ตอนที่ 1](http://www.akexorcist.com/2016/10/recycler-view-in-action-part-1.html)

## JSON
* JSON Array
* JSON Object
* JSON Array + Object


## Connect API

1. Add this code to AndroidManifest.xml
``` xml
<uses-permission android:name="android.permission.INTERNET"/>
```


2. Add this code to build.gradle (Module:App)
``` xml
compile 'com.squareup.retrofit2:retrofit:2.3.0'
compile 'com.google.code.gson:gson:2.8.1'
compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
compile 'com.squareup.retrofit2:converter-gson:2.3.0'
```

3. Connect api with Retrofit
- 3.1 สร้าง Interface API ไว้กำหนดว่าเราจะไปเชื่อมต่อ API อย่างไร
``` java
public interface LazyInstagramApi {
    // Host
    String BASE_URL = "https://us-central1-retrofit-course.cloudfunctions.net";

    @GET("/getProfile") // Call API via HTTP GET
    Call<String> getProfile(@Query("user") String userName);
}
```
- 3.2 สร้าง Method ใน MainActivity สำหรับสร้างการเชื่อมต่อ
``` java
private void getUserProfile(String userName){
        OkHttpClient client = new OkHttpClient.Builder().build();
        Retrofit retrofit = new Retrofit
                .Builder()
                .baseUrl(LazyInstagramApi.BASE_URL)
                .client(client)
                .addConverterFactory(ScalarsConverterFactory.create())
                .build();

        // Connect Api if success >> onResponse , else >> onFailure
        LazyInstagramApi lazyInstagramApi = retrofit.create(LazyInstagramApi.class);
        Call<String> call = lazyInstagramApi.getProfile(userName);
        call.enqueue(new Callback<String>() {
            @Override
            public void onResponse(Call<String> call, Response<String> response) {
                if (response.isSuccessful()) {
                    String result = response.body();
                    TextView textName = (TextView) findViewById(R.id.textUser);
                    textName.setText(result);
                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {

            }
        });
    }

```

- 3.3 เรียกฟังก์ชันที่สร้างไว้ข้างตนมาใช้งาน โดยในที่นี้จะเรียกผ่าน Method ``` onCreate() ```
``` java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        getUserProfile("android");
    }
```
การเขียนแอปแอนดรอยด์ปัจจุบันใช้ Object-Oriented Concept กล่าวคือมีการสร้าง Model ทิ้งไวเพื่อเอาไว้สร้าง Object แล้วเรียก Attribute มาใช้งาน ณ ตอนนี้เราเรียก API แบบ JSON การที่จะ Mapping สิ่งที่ได้จากเรียก API มายัง Model ที่สร้างไว้นั้นไม่ใช่เรื่องยาก เพราะ Retrofit ทำให้เลยตอนเราสร้าง Retrofit แล้วเรียกใช้ Method ``` addConverterFactory(GsonConverterFactory.create()) ```

### ข้อสำคัญที่ควรทราบ
เนื่องจาก Key ที่ได้ใน JSON ต้องนำมา Mapping เข้ากับ Model ที่สร้างไว้ ฉะนั้น! เราจึงต้องประกาศชื่อและประเภทของ Attribute ให้ตรงตามค่าที่ได้ใน JSON


- สร้าง Model UserProfile เพื่อใช้เก็บข้อมูลต่างๆของ User
``` java
public class UserProfile {
    private String user;
    private String bio;
    private String urlProfile;
    private int follower;
    private int following;
    private boolean isFollow;
    private int post;

    // Generate Setter/Getter ด้วยนะ
}

```
- แก้ Return type ที่ได้ใน Interface และ MainActivity
``` java
public interface LazyInstagramApi {
    // Host
    String BASE_URL = "https://us-central1-retrofit-course.cloudfunctions.net";

    @GET("/getProfile") // Call API via HTTP GET
//    Call<String> getProfile(@Query("user") String userName);
    Call<UserProfile> getProfile(@Query("user") String userName);
}
```
``` java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        getUserProfile("android");

        PostAdapter postAdapter = new PostAdapter(this);
        RecyclerView recyclerView = (RecyclerView) findViewById(R.id.list);
        recyclerView.setLayoutManager(new GridLayoutManager(this, 3));
        recyclerView.setAdapter(postAdapter);
    }

    private void getUserProfile(String userName){
        OkHttpClient client = new OkHttpClient.Builder().build();
        Retrofit retrofit = new Retrofit
                .Builder()
                .baseUrl(LazyInstagramApi.BASE_URL)
                .client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        // Connect Api if success >> onResponse , else >> onFailure
        LazyInstagramApi lazyInstagramApi = retrofit.create(LazyInstagramApi.class);
        Call<UserProfile> call = lazyInstagramApi.getProfile(userName);
        call.enqueue(new Callback<UserProfile>() {
            @Override
            public void onResponse(Call<UserProfile> call, Response<UserProfile> response) {
                if (response.isSuccessful()){
                    // response 200
                    UserProfile userProfile = response.body();
                    display(userProfile);
                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {

            }
        });
    }
    private void display(UserProfile userProfile){
        TextView textUser = (TextView) findViewById(R.id.textView);
        textUser.setText("@"+userProfile.getUser());
        TextView textPost = (TextView)  findViewById(R.id.textView2);
        textPost.setText("Post\n"+userProfile.getPost());
        TextView textFollower =  (TextView) findViewById(R.id.textView3);
        textFollower.setText("Follower\n"+userProfile.getFollower());
        TextView textFollwing = (TextView)  findViewById(R.id.textView4);
        textFollwing.setText("Following\n"+userProfile.getFollowing());
        TextView textBio = (TextView)  findViewById(R.id.textView8);
        textBio.setText(userProfile.getBio());
    }

}
```



- ปัจจุบันสามารถโหลดได้โดยตรงจากทาง Google โดยการเพิ่มโค๊ดนี้ลงใน build.gradle (Project)
```
allprojects {
     repositories {
     jcenter()
     mavenCentral()
     maven { url 'https://maven.google.com' }
}
```
## Glide 
- Glide เป็น Library ที่ช่วยให้การดึงรูปสามารถทำได้ง่ายขึ้นกว่าเมื่อก่อนมาก
- เพิ่มโค๊ดนี้ลงใน build.gradle (App) >> dependencies { .. }
```
dependencies {
    ...
    compile 'com.github.bumptech.glide:glide:4.1.1' // Manage everythings about Picture
    annotationProcessor 'com.github.bumptech.glide:compiler:4.1.1'
    ...
}
```
- สร้าง Method ใน MainActivity เพื่อเรียกรูปภาพมาแสดง
``` java
private void displayImages(UserProfile userProfile){
        ImageView imageView = (ImageView) findViewById(R.id.imageView);
        Glide.with(MainActivity.this)
                .load(userProfile.getUrlProfile())
                .into(imageView);
    }
```
- เรียกใช้ Method ใน ```onResponse()```
``` java
private void getUserProfile(String userName){
        ...
        ...
        // Connect Api if success >> onResponse , else >> onFailure
        LazyInstagramApi lazyInstagramApi = retrofit.create(LazyInstagramApi.class);
        Call<UserProfile> call = lazyInstagramApi.getProfile(userName);
        call.enqueue(new Callback<UserProfile>() {
            @Override
            public void onResponse(Call<UserProfile> call, Response<UserProfile> response) {
                if (response.isSuccessful()){
                    // response 200
                    UserProfile userProfile = response.body();
                    display(userProfile);
                    displayImages(userProfile);

                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {

            }
        });
    }
```


## RecyclerView
ประกอบด้วย
- RecyclerView เป็นหลัก
- ItemView เป็นวิวย่อยที่แสดงแต่ละอัน
- Adapter เป็นตัวจัดการวิว

***

- เพิ่ม Dependencies Build.gradle (App)
```
compile 'com.android.support:recyclerview-v7:26.1.0'
```
- เพิ่มส่วนของ RecyclerView ที่จะใช้แสดงในไฟล์ activity_main.xml
``` xml
<android.support.v7.widget.RecyclerView
     android:id="@+id/list"
     android:layout_width="match_parent"
     android:layout_height="0dp"
     android:layout_marginTop="8dp"
     android:layout_weight="1" /> 
```
- สร้าง PostAdapter สำหรับดึงข้อมูลมายัดลง ItemView แต่ละอัน
```java
class Holder extends RecyclerView.ViewHolder{
    public ImageView image;
    // สร้างโครงไว้รอเอา Image มาใส่
    public Holder(View itemView) {
        super(itemView);
        image = (ImageView) itemView.findViewById(R.id.imageView);
    }
}


public class PostAdapter extends RecyclerView.Adapter<Holder> {
    String[] data = {
            "http://api.learn2crack.com/android/images/donut.png",
            "http://api.learn2crack.com/android/images/eclair.png",
            "http://api.learn2crack.com/android/images/ginger.png",
            "http://api.learn2crack.com/android/images/froyo.png"
    };

    private Context context;

    // ส่ง Context มาจาก MainActivity.java
    public PostAdapter(Context context) {
        this.context = context;
    }

    // เอา itemView ใส่ลง Holder (ยังไม่ได้โหลดรูปลงนะ)
    @Override
    public Holder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater inflater = LayoutInflater.from(parent.getContext());
        View itemView = inflater.inflate(R.layout.item, null, false);
        Holder holder = new Holder(itemView);
        return holder;
    }

    // เอารูปลง Holder
    @Override
    public void onBindViewHolder(Holder holder, int position) {
        ImageView image = holder.image;
        Glide.with(context).load(data[position]).into(image);
    }

    // บอกว่ามี Items ทั้งหมดกี่อัน
    @Override
    public int getItemCount() {
        return data.length;
    }
}
```
- MainActivity.java
``` java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        getUserProfile("android");

        PostAdapter postAdapter = new PostAdapter(this);
        RecyclerView recyclerView = (RecyclerView) findViewById(R.id.list);
        recyclerView.setLayoutManager(new GridLayoutManager(this, 3));
        recyclerView.setAdapter(postAdapter);
    }
```
- item.xml
``` xml
<ImageView
        android:id="@+id/imageView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_margin="1dp"
        android:background="#eff0f1"
        android:scaleType="centerCrop" />
```