# ระบบจัดทำคู่มือการปฏิบัติงาน ด้านอาคารสถานที่ (FM SOP System)

เว็บแอปพลิเคชันสำหรับจัดทำ จัดเก็บ ตรวจสอบ และพิมพ์คู่มือการปฏิบัติงาน (Standard Operating Procedure: SOP) ด้านอาคารสถานที่ รองรับโดเมน **`manual.wiangboard.run.place`**

## ความสามารถหลัก
- **คลังคู่มือ & ตัวกรองอัจฉริยะ**: ค้นหาตามรหัสเอกสาร ชื่อเรื่อง ผู้รับผิดชอบ ขั้นตอน หมวดหมู่ (7 หมวด) และสถานะ พร้อมคู่มือตัวอย่างมาตรฐาน 5 ฉบับ
- **ตัวแก้ไข 6 หมวดครบตามโครงสร้าง SOP**:
  1. ข้อมูลควบคุมเอกสาร สายการอนุมัติ วัตถุประสงค์ ขอบเขต และคำนิยาม
  2. อุปกรณ์ PPE เครื่องมือ คำเตือนความปลอดภัย และ **รูปภาพ/แผนผังประกอบทั่วไป**
  3. ขั้นตอนการปฏิบัติงาน (สลับลำดับ/คัดลอก/ลบ) **รูปภาพประกอบแต่ละขั้นตอน** และ **ผังกระบวนการทำงานอัตโนมัติ (SVG Flowchart)**
  4. แบบฟอร์มตรวจสอบหน้างาน (Inspection Checklist)
  5. ตัวชี้วัดผลการดำเนินงาน (KPIs) และเอกสารอ้างอิง/กฎหมาย
  6. ประวัติการแก้ไขเอกสาร (`Bump Rev`)
- **การแทรกรูปภาพ**: รองรับโลโก้หน่วยงานบนหัวกระดาษ A4 รูปภาพประกอบทั่วไป และรูปภาพรายขั้นตอน (อัปโหลดไฟล์ ลากวาง หรือวาง URL) ย่อขนาดอัตโนมัติ และคลิกขยายดูด้วย Lightbox
- **มุมมองพิมพ์ A4 & ส่งออกไฟล์**: พิมพ์/บันทึก PDF ขนาด A4, ส่งออก Markdown (`.md`), Word (`.doc`), และสำรอง/นำเข้า JSON
- **โหมดสว่าง / มืด**: ปรับธีมได้จากปุ่มพระจันทร์/พระอาทิตย์มุมขวาบน และบันทึกข้อมูลอัตโนมัติในเบราว์เซอร์ (`localStorage`)

## การตั้งค่า DNS เพื่อผูกโดเมน `manual.wiangboard.run.place`

### วิธีที่ 1: GitHub Pages (แนะนำ — เปิดใช้งานใน Repo นี้ไว้แล้ว)
ไปที่ผู้ให้บริการ DNS ของโดเมน `wiangboard.run.place` แล้วเพิ่ม Record:

| Type | Name / Host | Value / Target | TTL |
| :--- | :--- | :--- | :--- |
| `CNAME` | `manual` | `adisak1994.github.io` | Auto |

หลังจาก DNS อัปเดตแล้ว ให้ไปที่ **Settings → Pages** ของ Repo นี้:
1. ตรวจสอบว่า **Custom domain** คือ `manual.wiangboard.run.place`
2. รอจนระบบตรวจสอบ DNS ผ่าน แล้วติ๊กถูก **Enforce HTTPS**

### วิธีที่ 2: Vercel หรือ Cloudflare Pages
- เชื่อมต่อ Repo `adisak1994/facility-sop-manual`
- Framework Preset: `Other` (Static HTML) / Build Command: เว้นว่าง / Output Directory: `.`
- เพิ่ม Custom Domain เป็น `manual.wiangboard.run.place` และตั้ง DNS ตามค่าที่แพลตฟอร์มแสดง

## โครงสร้างไฟล์
- `index.html` — ตัวเว็บแอปพลิเคชันทั้งหมด (Single-file HTML/CSS/JS)
- `CNAME` — กำหนด Custom Domain `manual.wiangboard.run.place`
- `.github/workflows/pages.yml` — GitHub Actions สำหรับ Deploy ขึ้น GitHub Pages อัตโนมัติ
