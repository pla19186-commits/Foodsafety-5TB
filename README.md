# Food Safety Challenge – 5 TB

เกมควิซกิจกรรม Food Safety Day (TB1–TB5) ไฟล์เดียว เปิดได้บนมือถือและแท็บเล็ต ไม่ต้องติดตั้งอะไร

## วิธีอัปขึ้น GitHub Pages
1. สร้าง repository ใหม่บน GitHub (เช่นชื่อ `food-safety-game`)
2. กด **Add file → Upload files** แล้วลาก `index.html` กับ `README.md` ขึ้นไป กด **Commit changes**
3. ไปที่ **Settings → Pages**
4. ตรง **Build and deployment** เลือก Source = **Deploy from a branch**, Branch = **main**, โฟลเดอร์ **/ (root)** แล้วกด **Save**
5. รอ 1–2 นาที ลิงก์จะเป็น `https://<ชื่อผู้ใช้>.github.io/food-safety-game/`

## ข้อควรรู้
- ตารางคะแนนบน GitHub Pages **เก็บในเครื่องของแต่ละคน** (localStorage) ไม่ได้รวมข้ามโทรศัพท์
  เหมาะกับการใช้แท็บเล็ต/โทรศัพท์เครื่องเดียวสลับกันเล่น
- ถ้าอยากให้ตารางรวมหลายเครื่องแบบเรียลไทม์ ต้องต่อบริการฐานข้อมูลเพิ่ม (เช่น Firebase หรือ Supabase)
- ต้องต่ออินเทอร์เน็ตตอนโหลดครั้งแรก เพื่อดึงฟอนต์ Sarabun จาก Google Fonts (ถ้าโหลดไม่ได้จะใช้ฟอนต์ของเครื่องแทน)
- รูปทั้งหมดฝังอยู่ในไฟล์ `index.html` แล้ว (ประมาณ 300 KB) ไม่ต้องอัปโหลดรูปแยก
