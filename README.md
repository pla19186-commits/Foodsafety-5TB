# Food Safety Challenge – 5 TB

เกมควิซกิจกรรม Food Safety Day (TB1–TB5) ไฟล์เดียว เปิดได้บนมือถือและแท็บเล็ต ไม่ต้องติดตั้งอะไร

## วิธีอัปขึ้น GitHub Pages
1. สร้าง repository ใหม่บน GitHub (เช่นชื่อ `food-safety-game`)
2. กด **Add file → Upload files** แล้วลาก `index.html`, `config.js` และ `README.md` ขึ้นไป กด **Commit changes**
3. ไปที่ **Settings → Pages**
4. ตรง **Build and deployment** เลือก Source = **Deploy from a branch**, Branch = **main**, โฟลเดอร์ **/ (root)** แล้วกด **Save**
5. รอ 1–2 นาที ลิงก์จะเป็น `https://<ชื่อผู้ใช้>.github.io/food-safety-game/`

## ข้อควรรู้
- ถ้ายังไม่ตั้งค่า Firebase (ด้านล่าง) ตารางคะแนนจะ **เก็บในเครื่องของแต่ละคน** ไม่รวมข้ามโทรศัพท์
- ต้องต่ออินเทอร์เน็ตตอนโหลดครั้งแรก เพื่อดึงฟอนต์ Sarabun จาก Google Fonts (ถ้าโหลดไม่ได้จะใช้ฟอนต์ของเครื่องแทน)
- รูปทั้งหมดฝังอยู่ในไฟล์ `index.html` แล้ว (ประมาณ 300 KB) ไม่ต้องอัปโหลดรูปแยก

## ทำตารางคะแนนกลาง ให้หลายโทรศัพท์เห็นอันดับเดียวกัน (Firebase ฟรี)
1. เข้า https://console.firebase.google.com ล็อกอินด้วยบัญชี Google แล้วกด **Create a project** (ปิด Google Analytics ได้)
2. เมนูซ้าย **Build → Realtime Database → Create Database** เลือกที่ตั้ง **Singapore (asia-southeast1)** แล้วเลือก **Start in locked mode**
3. ไปแท็บ **Rules** ลบของเดิม วางโค้ดนี้ แล้วกด **Publish**

```
{
  "rules": {
    "scores": {
      ".read": true,
      "$id": {
        ".write": "!data.exists()",
        ".validate": "newData.hasChildren(['name','total','time','at']) && newData.child('name').isString() && newData.child('name').val().length <= 20 && newData.child('total').isNumber() && newData.child('total').val() <= 1000 && newData.child('time').isNumber()"
      }
    }
  }
}
```
กฎนี้ให้ทุกคนอ่านตารางได้ และเพิ่มคะแนนใหม่ได้อย่างเดียว (แก้หรือลบของคนอื่นไม่ได้)

4. กลับแท็บ **Data** คัดลอกลิงก์ด้านบน หน้าตาประมาณ `https://ชื่อโปรเจกต์-default-rtdb.asia-southeast1.firebasedatabase.app`
5. เปิดไฟล์ `config.js` บน GitHub (กดไอคอนดินสอ) วางลิงก์ระหว่างเครื่องหมายคำพูดในบรรทัด `dbUrl: ''` กด **Commit changes**
6. รอ 1–2 นาที เปิดลิงก์เกมใหม่ ทดสอบด้วยโทรศัพท์ 2 เครื่อง

หมายเหตุ: ใครก็เพิ่มคะแนนปลอมได้ถ้ารู้ลิงก์ฐานข้อมูล (ไม่มีระบบกันโกง) ล้างตารางได้ที่แท็บ Data ของ Firebase โดยลบโหนด `scores`

## ถ้าเปิดแล้วหน้าจอว่างเปล่า
- ลองกด Ctrl+Shift+R (หรือล้างแคชเบราว์เซอร์) แล้วเปิดใหม่
- ตรวจว่าอัปครบทั้ง 3 ไฟล์ และชื่อไฟล์ตัวพิมพ์เล็กทั้งหมด (`index.html`, `config.js`)
- ถ้าเกมโหลดไม่สำเร็จ หน้าจอจะแสดงกรอบสีแดงบอกข้อผิดพลาด ให้ถ่ายภาพส่งต่อ
