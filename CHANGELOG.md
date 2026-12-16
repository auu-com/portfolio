# CHANGELOG

> **ทุกการแก้ไขต้องเพิ่มรายการที่นี่ (ใหม่สุดอยู่บน)** ก่อน commit สุดท้ายของงาน
> รูปแบบ:
> ```
> ## YYYY-MM-DD · T-xxx · <ชื่องาน>
> - ผู้ทำ: <agent/คน>
> - Section ที่แตะ: <#id, ไฟล์>
> - เปลี่ยน: <สิ่งที่เปลี่ยน เป็นข้อๆ>
> - หมายเหตุ: <สิ่งที่ agent ถัดไปควรรู้ (ถ้ามี)>
> ```

## 2026-12-16 · T-014 · ตั้งค่า deploy ด้วย GitHub Pages
- ผู้ทำ: Claude
- Section ที่แตะ: `README.md`, `TASKS.md`, `.nojekyll`
- เปลี่ยน: เพิ่ม `.nojekyll`, ระบุใน README ว่า repo นี้คือแหล่งหลักของเว็บ + วิธี deploy และ URL เว็บจริง
- หมายเหตุ: เปิด Pages ต้องทำใน Settings ของ repo โดยเจ้าของ (repo ต้องเป็น Public ถ้าใช้ GitHub Free)

## 2026-12-16 · T-000 · ตั้ง GitHub repo
- ผู้ทำ: Claude
- Section ที่แตะ: `README.md`, `TASKS.md`, `CHANGELOG.md`, `AGENTS.md`, `CLAUDE.md`, `docs/spec.md`
- เปลี่ยน: นำเว็บ v9 (`index.html` + `assets/`) เข้า repo, เพิ่ม README พร้อมกติกา agent, กระดานงาน และ changelog, คัดลอกสเปกไปไว้ที่ `docs/spec.md`
- หมายเหตุ: ไฟล์สำรอง v1–v8 ไม่ได้นำเข้า repo (ประวัติด้านล่างเป็นบันทึกย้อนหลัง)

---

## ประวัติก่อนมี repo (สรุปย้อนหลัง)

### 2026-12-16 · v9
- ตัวละคร 3D ใน Hero ทำใหม่จากรูปเจ้าของ 4 รูป: ผม two-block สีน้ำตาลเข้ม หน้าม้าปัดข้าง, ต่างหูห่วงเงินข้างเดียว, ชุดครุยดำ hood สีเงินขอบม่วง, เสื้อขาว, เนคไทม่วง (ไม่ใส่แว่น)

### 2026-12-16 · v8
- เปลี่ยนวัตถุ 3D ใน Hero เป็นตัวละครการ์ตูนของเจ้าของ (toon shading) โบกมือเมื่อคลิก
- เพิ่ม section Story ต่อจาก marquee: manifesto คำสว่างทีละคำ + 4 บท Think/Create/Measure/Grow ตรึงจอพร้อมอนุภาคแปลงร่าง
- หัวข้อทุก section ค่อยๆ ขึ้นทีละคำ (สไตล์ lusion.co)

### 2026-12-16 · v7
- Tools: โลโก้แอปจริงเป็น inline SVG แบบ bento, magnetic + สีแบรนด์ตอน hover, Magnific ใช้โลโก้ Freepik

### 2026-12-16 · v6
- ปรับให้อ่านง่ายก่อน: ส่วนเนื้อหาพื้นสว่าง, แถบมืดเฉพาะ Hero/Playground/Contact
- เอาออกตามคำขอ: Creative mode, ตัวเลข output + กราฟ, career path, TMD 2024, before/after, testimonials, ฟอร์มติดต่อ, LINE/resume ใน contact
- เพิ่มโลโก้แบรนด์จริง, แท็บหมวดโปรเจกต์ (รวม SEO & AEO และ Social traffic growth), workflow map แบบกระชับ

### 2026-12-15 – 2026-12-16 · v1–v5
- Mockup ชุดแรกจากสเปก (positioning, 11 sections, EN/TH, ปุ่มลด animation)
