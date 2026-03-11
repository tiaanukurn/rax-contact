# RAX - ระบบค้นหาข้อมูลติดต่อเจ้าหน้าที่
**บริษัทแร็กซ์ อินเตอร์ไดนอสติค จำกัด**

---

## 📁 ไฟล์ในโฟลเดอร์นี้
| ไฟล์ | คำอธิบาย |
|------|----------|
| `index.html` | ตัวแอปหลัก |
| `manifest.json` | ข้อมูล PWA (ชื่อแอป, icon) |
| `sw.js` | Service Worker (ใช้ offline ได้) |
| `icon-192.png` | Icon แอป (192x192) |
| `icon-512.png` | Icon แอป (512x512) |

---

## 🚀 วิธีนำขึ้น GitHub Pages (ฟรี 100%)

### ขั้นตอน:
1. ไปที่ **https://github.com** → Sign up / Login
2. กด **"New repository"** → ตั้งชื่อ เช่น `rax-app`
3. เลือก **Public** → กด **Create repository**
4. กด **"uploading an existing file"**
5. ลากไฟล์ทั้ง 5 ไฟล์นี้ขึ้นไป → กด **Commit changes**
6. ไปที่ **Settings** → **Pages**
7. Source: เลือก **main branch** → กด **Save**
8. รอ ~1 นาที แอปจะออนไลน์ที่:
   ```
   https://[username].github.io/rax-app/
   ```

---

## 📱 วิธีติดตั้งบนมือถือ (หลังขึ้น GitHub Pages แล้ว)

**iPhone (Safari):**
1. เปิดลิงก์ในแอป Safari
2. กดปุ่ม Share (กล่องมีลูกศรขึ้น)
3. เลือก **"Add to Home Screen"**

**Android (Chrome):**
1. เปิดลิงก์ในแอป Chrome
2. กดเมนู 3 จุด (⋮)
3. เลือก **"Add to Home screen"** หรือ **"Install app"**

---

## 🔐 รหัสผ่าน Admin
รหัสผ่านเริ่มต้น: **`rax2024`**
(แก้ได้ในไฟล์ `index.html` บรรทัด `var PASS="rax2024"`)
