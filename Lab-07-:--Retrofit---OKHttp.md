# Android Network Library
ตัว Lib มีหลายอันให้เลือกใช้ แต่ Retrofit + OKHttp ออกแบบมาเพื่อการทำ RESTFul APi โดยเฉพาะ

# JSON
* JSON Array
* JSON Object
* JSON Array + Object


# Connect API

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
    Call<UserProfile> getProfile(@Query("user") String userName);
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
                .addConverterFactory(GsonConverterFactory.create())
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

หลังจากนั้นให้ทำการเรียกฟังก์ชันที่สร้างไว้ข้างตนมาใช้งาน โดยในที่นี้จะเรียกผ่าน Method ``` onCreate() ```
``` java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        getUserProfile("android");
    }
```



การดึงรูปเป็นเรื่องที่หมูมากๆ โดยเพิ่ม Library

## RecyclerView
ประกอบด้วย
- RecyclerView เป็นหลัก
- ItemView เป็นวิวย่อยที่แสดงแต่ละอัน
- Adapter เป็นตัวจัดการวิว

เปิดไฟล์ Build.gradle (App)
- เพิ่ม Dependencies
```
compile 'com.android.support:recyclerview-v7:26.1.0'
```

