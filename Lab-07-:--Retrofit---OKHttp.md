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

ในส่วนของการ Set ชื่อ/รูปภาพ ของแยกเป็นอีก Method นึง (Code เผา id ของ TextView ก็จะลวกๆหน่อย)
``` java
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

