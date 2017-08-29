การทำงานของ Android 
ณ ขณะหนึ่งจะทำงานแบบ Single Thread (Main Thread) บางคนก็เรียกว่า UI Thread 
สมมติดึงข้อมูลจาก FACEBOOK ถ้า FACEBOOK ล่มมันก็จะรออยู่อย่างงั้น

Even Driven - เหตุการณ์ของผู้ใช้งาน มันจะเข้าคิวไว้ แล้ว Main Thread จะค่อยๆดึงมารันคิว

ในเชิงปฏิบัติ Layout ไม่ควรเกินสามชั้น
Android ใช้ MVC

สิ่งที่ต้องรู้ก่อนคือ 
Model คือส่วนของ Data ข้อมูลเหล่านี้ถูกแสดงในรูปของ Model ทำหน้าที่เก็บข้อมูล (หรือไปดึงข้อมูลแล้วมาเก็บไว้)
View คือการเอาข้อมูลจาก Model มาแสดงผล แต่ไม่มีหน้าที่ว่าจะแสดงเมื่อไหร่ 
เข้าใจง่ายๆ คอมพิวเตอร์คือ View มันจะเปิดเครื่องได้ก็ต้องเกิด Event 
Controller สั่งใน View ทำงานต่างๆ ตามที่ Action ได้สั่งให้ทำ
แต่โชคไม่ดี การทำงาน เราเอาทุกอย่างอยู่ใน FIle เดียวกัน 

View ทุกตัว extends android.view โดยที่โครงสร้างของ View คือ  tree

UIAutomator Viewer คือเครื่องมือที่ใช้เช็คว่าแอปพลิเคชันที่เราเปิดอยู่นั้นประกอบด้วยอะไรบ้าง (Inspect Element ดีๆนี่เอง)
วิธีการใช้งาน
1. เข้า cd เข้าไปยัง /Users/nutchy/Library/Android/sdk/tools/bin
2. ./uiautomatorviewer
3. จะมี GUI ขึ้นมา
4. ต่อ Device แล้วเปิดแอป
5. กด Snapshot ที่ GUI

เครื่องมือ Layout Inspector (Tools > Android > Layout Inspector ) 

ต่อเรื่อง  Main Thread อย่างที่บอกว่ามันเป้น SIngle Thread มันทำงานเรียงๆกันไป มันจะเกิดการรอ เลยเกิด Background Thread 
กล่าวคือ หากอะไรที่ต้องมีการดึงข้อมูลหรือรออะไรนานๆ มันจะส่ง Request จาก Main แล้วไปคำนวณที่ Back ทำเสร็จค่อยส่งกลับมา Main
ระหว่างนั้น Main ก็จะรันคิวอื่นไปเรื่อยๆ


Widget คือสิ่งที่แสดงให้ผู้ใช้เห็น
Container View คือกลุ่มของพวก Layout ต่างๆ

Resource String เก็บไว้โฟลเดอร์ Value 

เดี๋ยวมาเขียนต่อ....