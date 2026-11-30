# ⚡ BALLGAME — Multiplayer Party Games (TV + Phone)

แพลตฟอร์มเกมปาร์ตี้บนเว็บเบราว์เซอร์ที่เปลี่ยนหน้าจอใหญ่ (สมาร์ททีวี / คอมพิวเตอร์) ให้เป็นหน้าจอเกม และใช้สมาร์ทโฟนของผู้เล่นทุกคนเป็นจอยบังคับผ่าน QR Code หรือรหัสห้อง

## 📁 โครงสร้างไฟล์
- `index.html` — ไฟล์หลักของเว็บไซต์ (รวมหน้าล็อบบี้ 100 เกม, หน้าจอ TV Host, จอยมือถือ และระบบซิงก์ข้อมูล)
- `README.md` — คู่มือการติดตั้งและเปิดใช้งานบน GitHub Pages

## 🚀 วิธีนำขึ้น GitHub Pages (เล่นออนไลน์ฟรี)
1. สร้าง Repository ใหม่บน GitHub (ตั้งเป็น **Public**)
2. อัปโหลดไฟล์ `index.html` และ `README.md` เข้าไปใน Repository
3. ไปที่แท็บ **Settings** > เมนูด้านซ้ายเลือก **Pages**
4. ในหัวข้อ **Build and deployment** เลือก Source เป็น **Deploy from a branch** และเลือก Branch `main` / โฟลเดอร์ `/ (root)` แล้วกด **Save**
5. รอประมาณ 1–2 นาที GitHub จะแสดงลิงก์เว็บไซต์ของคุณ (เช่น `https://username.github.io/ballgame/`)

## 🔗 วิธีตั้งค่าให้มือถือสแกนเล่นข้ามเครื่องจริง
1. ไปที่ [Firebase Console](https://console.firebase.google.com/) และสร้างโปรเจกต์ใหม่
2. เข้าเมนู **Build > Realtime Database** กดสร้างฐานข้อมูลโดยเลือกโหมด **Start in test mode**
3. กดรูปเฟือง **Project Settings > Your apps** เลือกไอคอนเว็บ (`</>`) ลงทะเบียนแอปและคัดลอกค่า `firebaseConfig`
4. เปิดเว็บไซต์ BALLGAME ของคุณ กดปุ่ม **⚙️ ตั้งค่าออนไลน์** มุมขวาบน วางค่า `firebaseConfig` แล้วกดบันทึก
