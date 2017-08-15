ไฟล์ , Folder ที่ห้าม Push ขึ้น Git เป็นอันขาด
1. Folder .idea
2. File : .DS_Store (mac)
3. Build
โดยที่เราสามารถป้องกันไฟล์เหล่านี้ได้ โดยการกรอกชื่อไฟล์ที่ไม่ต้องการ Push ขึ้น Git ไว้ใน .gitignore


***

## Basic Git Command
```
git clone URL     // Clone Repo จาก Github มาไว้ที่ Local
git status        // เช็คสถานะใน repository ว่าใน Local 
git add .         // เพิ่มทุกไฟล์ที่มีการแก้ไข/เปลี่ยนแปลง
git commit -m "Your Message" // เป็นการสร้าง Snapshot เพื่อบันทึกการเปลี่ยนแปลงต่างๆ
git push origin master // Push ไฟล์ขึ้น Server
```


***
PS: Git Command >> https://devahoy.com/posts/git-cheat-sheet/ <br>
Introduction to Git >> https://devahoy.com/posts/introduction-to-git-and-github/




