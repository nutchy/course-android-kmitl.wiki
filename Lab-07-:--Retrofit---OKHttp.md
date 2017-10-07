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

