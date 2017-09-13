Intent เป็นเหมือนมาตรฐานในการพัฒนา ใช้สำหรับการสื่อสารระหว่าง Activity (Explicit Intent) รวมไปถึง การเรียกระหว่างแอป (Implicit Intent)

เรียกใช้โดยการ เรียก Intent Model แล้วเริ่มโดย  Method >>> startActivity(intent);
หากต้องการกลับไป Activity ก่อนหน้า ให้เรียกใช้ method >>> finish();

การส่งข้อมูลระหว่าง Activity เรียกว่า Extra
โดยที่ Extra จะส่งในรูปแบบของ Key:Value

การส่งไปส่งมาคล้ายๆการ Set Atrribute ในการเขียน Java Servlet-JSP เลย

Parcelable
1 implements Parcelable
2 Override Mathod
3 setter/getter cons
ไวสุดคือ แทรกปลักอิน Parcelable เวลา CMD+N  มันจะ generate ให้ทันที