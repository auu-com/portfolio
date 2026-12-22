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

## 2026-12-22 · v33 · T-065 · ย้าย Expertise ไปลำดับที่ 8 ในสารบัญ
- ผู้ทำ: Claude
- Section ที่แตะ: #expertise, เลขหัวข้อของ #brands #work #playground #tools, `TOCS`, เมนูบน, README.md, docs/spec.md, TASKS.md
- เปลี่ยน: ย้าย #expertise จากลำดับ 04 ไป 08 ในสารบัญ (หลัง Tools ก่อน Education) หัวข้ออื่นเลื่อนขึ้น เลขบนหน้าเป็น Brands 02, Projects 03, Playground 04, Tools 05, Expertise 06 และเมนูบนสลับเป็น About, Work, Expertise, Contact
- ตรวจ Chromium 1280px EN/TH และ 375px TH: ลิงก์สารบัญไปถูกหัวข้อ ไม่มี JS error ไม่มี scroll แนวนอน (Three.js จาก CDN โหลดไม่ได้ใน sandbox)

## 2026-12-19 · T-064 · อัปเดตลิงก์ GitHub Pages
- ผู้ทำ: dot · [PR #54](https://github.com/auu-com/portfolio/pull/54)
- Section ที่แตะ: README.md, docs/spec.md, TASKS.md, CHANGELOG.md
- เปลี่ยน: อัปเดตลิงก์เว็บจริงทั้ง 4 จุดใน README และสเปกให้เป็น https://auu-com.github.io/portfolio/ โดยไม่แก้หน้าเว็บ

## 2026-12-19 · v32 · T-063 · Graphic design posters
- Codex เพิ่มการ์ดคริสต์มาส ฝ้าซับเสียง ลอยกระทง และสินค้าขายดีใน #playground พร้อมชื่อแบรนด์และ alt EN/TH ใน index.html, assets/playground/poster-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md
- ตรวจ Chrome 1440px EN และ 375px TH reduced motion ทั้ง 3D และ Grid เปิดภาพเดี่ยวครบ 4 ชิ้น คงสัดส่วน 4:5 และ 1:1 ไม่มี console error
- Lighthouse ผ่าน HTTP ในเครื่อง 3 รอบ Performance มือถือ 77/76/90 มัธยฐาน 77 ไม่โหลดโปสเตอร์ตอนเปิดหน้า วัดแยกจากการทดสอบใช้งานซ้ำ 88/91/96 มัธยฐาน 91 เดสก์ท็อป 99/99/99 ผ่านเป้า 85

## 2026-12-19 · v31 · T-062 · แสดง 7 โปรเจคแรกพร้อมปุ่มดูทั้งหมด
- ผู้ทำ: Claude
- Section ที่แตะ: #work (`showProjects()`, `PJ_MAX`, `pjAll`, `#pjMore`, CSS `.pjm`, ข้อความ `pj_all`/`pj_less` ใน T.en/T.th), README.md, docs/spec.md, TASKS.md
- เปลี่ยน: รายการ case studies แสดงแค่ 7 รายการแรกของหมวดที่เลือก ที่เหลือซ่อนไว้ ปุ่ม "View all projects / ดูโปรเจคทั้งหมด" พร้อมจำนวนอยู่ใต้รายการ กดแล้วแสดงทั้งหมดและปุ่มเปลี่ยนเป็น "Show fewer projects / แสดงน้อยลง" (กดแล้วย่อกลับและเลื่อนกลับหัว section) ปุ่มซ่อนเองเมื่อหมวดมีไม่เกิน 7 รายการ สลับแท็บแล้วกลับเป็นแบบย่อ
- ตรวจ Chromium 1280px และ 375px EN/TH ไม่มี console error (นอกจาก CDN ที่ sandbox บล็อก) ไม่มี scroll แนวนอน
- หมายเหตุ: ปรับจำนวนได้ที่ `PJ_MAX` ใน index.html

## 2026-12-19 · v30 · T-061 · Harmony Rocket to the Star 2025
- Codex เพิ่มเคส EN/TH ใน #work ถัดจากปี 2026 ใน index.html พร้อม assets/rocket25-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md
- การ์ดและโปสเตอร์ ตาราง LINE Broadcast บิลบอร์ดเพิ่มเพื่อน ฟุตเทจ ภาพนิ่ง วิดีโอ และงานสตาฟ รอข้อมูลผลลัพธ์และบทเรียน
- ตรวจ Chrome 1440px EN และ 375px TH reduced motion ภาพย่อ แกลเลอรี 5 ภาพ ลิงก์โปสเตอร์ขนาดเต็ม คีย์บอร์ดและสัมผัส ผ่าน ไม่มี console error
- Lighthouse ผ่าน HTTP ในเครื่อง 3 รอบ Performance มือถือ 90/86/88 มัธยฐาน 88 เดสก์ท็อป 97/99/100 มัธยฐาน 99 ผ่านเป้า 85

## 2026-12-19 · v29 · T-060 · เพิ่มไอคอน ElevenLabs และ MiniMax
- ผู้ทำ: Claude
- Section ที่แตะ: #tools (`TOOLS`, `LOGO` ใน index.html), docs/spec.md, TASKS.md
- เปลี่ยน: หมวด AI เพิ่ม ElevenLabs (โลโก้สองแท่ง สีแบรนด์ #000000) และ MiniMax (โลโก้คลื่นเสียง สีแบรนด์ #E73562) เป็น inline SVG จาก Simple Icons ตามรูปที่เจ้าของส่งมา หมวด AI มี 9 เครื่องมือ
- ตรวจ Chromium 1280px และ 375px ไม่มี console error ไม่มี scroll แนวนอน hover เปลี่ยนสีแบรนด์ได้

## 2026-12-19 · v28 · T-059 · Harmony Movie Night #5
- Codex เพิ่มเคส EN/TH ใน #work ระหว่าง #6 และ #4 ใน index.html พร้อม assets/movie5-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md
- วิดีโอแนะนำ 10 บริษัท การ์ดและบรอดแคสต์เฉพาะผู้ได้รับเชิญ ORIGAMI AI และไทม์ไลน์ 9 ก.ค. ถึง 5 ส.ค. รอข้อมูลผลลัพธ์และบทเรียน
- ตรวจ Chrome 1440px EN และ 375px TH reduced motion ภาพย่อ แกลเลอรี 5 ภาพ ลิงก์โปสเตอร์ขนาดเต็ม คีย์บอร์ดและสัมผัส ผ่าน ไม่มี console error
- Lighthouse ผ่าน HTTP ในเครื่อง 3 รอบ Performance มือถือ 88/95/84 มัธยฐาน 88 เดสก์ท็อป 99/99/100 มัธยฐาน 99 ผ่านเป้า 85

## 2026-12-19 · v27 · T-058 · Harmony Movie Night #4
- Codex เพิ่มเคส EN/TH ใน #work ถัดจาก #6 ใน index.html พร้อม assets/movie4-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md
- อธิบายงานดูแล LINE สื่อหน้างาน โปสเตอร์บูธ โปรโมตผ่าน Facebook และเตรียมโพสต์หลังงาน รอข้อมูลผลลัพธ์และบทเรียน
- ตรวจ Chrome 1440px EN และ 375px TH reduced motion ภาพย่อ แกลเลอรี 4 ภาพ และการเลื่อนด้วยคีย์บอร์ดและสัมผัส ผ่าน ไม่มี console error
- Lighthouse ผ่าน HTTP ในเครื่อง 3 รอบ Performance มือถือ 81/90/95 มัธยฐาน 90 เดสก์ท็อป 99/100/99 มัธยฐาน 99 ผ่านเป้า 85

## 2026-12-19 · v26 · T-057 · Harmony & Friends WAGC Golf 2026
- Codex เพิ่มเคส Event marketing ใน #work ของ index.html พร้อม assets/wagc-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md · [PR #47](https://github.com/auu-com/portfolio/pull/47)
- เล่าการสื่อสารก่อนแข่ง วันงาน และหลังงานทั้ง EN/TH รอข้อมูลผลลัพธ์และบทเรียน ใช้ Pic-455 เป็นปก ตามด้วย 952, 1766 และ 2224
- ตรวจตัวกรอง การโหลดภาพและแกลเลอรีบน Chrome 1440 และ 375px รวมโหมดลดการเคลื่อนไหว ไม่มี console error ค่ากลาง Lighthouse Performance บน localhost ใน Chrome headless 3 รอบ Mobile 87 Desktop 100

## 2026-12-19 · v25 · T-005 · Harmony Movie Night #6
- Codex แก้ #work ใน index.html เพิ่ม assets/movie-night-*.webp และอัปเดต README.md, docs/spec.md, TASKS.md · [PR #46](https://github.com/auu-com/portfolio/pull/46)
- เพิ่มรายละเอียดงาน CRM สื่อออนไลน์และออฟไลน์ การแจ้งข้อมูลผ่าน LINE OA และการช่วยงานในวันจริงทั้ง EN/TH รอข้อมูลผลลัพธ์และบทเรียน
- แสดงภาพย่อ DSC08301 ในรายการและพรีวิว เมื่อเปิดแกลเลอรีเริ่มที่ DSC08301 ตามด้วยภาพ 48, 159, 169 และ 186
- ทดสอบ Chrome 1440 และ 375px รวมโหมดลดการเคลื่อนไหว ไม่มี console error ค่ากลาง Lighthouse Performance บน localhost ใน Chrome headless 3 รอบ Mobile 93 Desktop 99

## 2026-12-19 · v24 · T-056 · ปก Social Media Traffic Growth
- Codex ปรับ #work ใน index.html, assets/social-traffic*.webp, README.md, docs/spec.md และ TASKS.md · [PR #45](https://github.com/auu-com/portfolio/pull/45) เปลี่ยนเลขงานจาก T-055 ที่ซ้ำกับ PR #44
- ใช้ภาพ 3D หกแพลตฟอร์ม ภาพย่อ 20 KB ในรายการและพรีวิว เปิดรายละเอียดจึงโหลดปกเต็ม 73 KB
- ตรวจ Chrome บน localhost EN/TH 1440 และ 375px ไม่มี console error ค่ากลาง Lighthouse Performance 3 รอบก่อนรวม PR #44 บน Chrome headless Mobile 93 Desktop 100

## 2026-12-19 · T-055 · ทำให้ Results & impact เด่นขึ้น
- ผู้ทำ: Claude
- Section ที่แตะ: #work (CSS `.cs div.res`, `caseHTML()`), docs/spec.md, TASKS.md
- เปลี่ยน: หัวข้อ 08 Results & impact ใน case study ทุกชิ้นที่มีข้อมูล เป็นกล่องไล่สีส้มอ่อน แถบส้มซ้าย ตัวอักษร 17px และตัวเลขเป็นตัวหนาสี #C24600 อัตโนมัติ ตามที่เจ้าของขอให้ผลลัพธ์เด่นกว่าส่วนอื่น
- หมายเหตุ: ตัวเลขในวงเล็บ (แหล่งที่มา/วันที่) ไม่ถูกทำตัวหนา ถ้ายังไม่มีข้อมูล (Awaiting details) จะแสดงแบบแถวปกติ

## 2026-12-19 · T-054 · เอาป้ายสถานะโปรเจกต์ออก
- ผู้ทำ: Claude
- Section ที่แตะ: #work (รายการโปรเจกต์ + panel case study), README.md, docs/spec.md, TASKS.md
- เปลี่ยน: ไม่แสดงป้าย Completed / In progress / Proposed / Status to confirm ด้านขวาของแต่ละแถว และที่หัว panel แล้ว ตามที่เจ้าของสั่ง ตัด column `auto` ออกจาก grid ของ `.pj button`
- หมายเหตุ: ค่า `p.s`, `ST`, `st()` และ CSS `.st` ยังอยู่ในโค้ด ถ้าเจ้าของอยากได้คืนให้ใส่ `${st(p.s)}` กลับที่เดิม

## 2026-12-19 · T-004 · ผลลัพธ์จริงของ Social Media Traffic Growth
- ผู้ทำ: Claude
- Section ที่แตะ: #work (`PJ.social`), docs/spec.md, TASKS.md
- เปลี่ยน: ใส่ข้อมูลจากเจ้าของ ดูแลโซเชียล 13+ ช่องทางจาก 3 บริษัทในเครือ เน้น Facebook Trandar, ก่อนเข้ามา ~3,000–4,000 วิว/เดือน หลังจัดระบบการลงคอนเทนต์ ~11,000–13,000 วิว/เดือน และตัวเลขจากภาพ Facebook Content overview ที่เจ้าของส่งมา (184.3K วิว, organic 170.1K, 1 ม.ค. – 18 ธ.ค. 2569) แก้ทั้ง EN/TH

## 2026-12-18 · T-053 · เพิ่ม Instagram ในเครื่องมือ Marketing
- ผู้ทำ: Claude
- Section ที่แตะ: #tools (`TOOLS`, `LOGO`), docs/spec.md, TASKS.md
- เปลี่ยน: เพิ่มโลโก้ Instagram (inline SVG จาก simple-icons, สีแบรนด์ #FF0069 ตอนชี้เมาส์) ต่อจาก TikTok ในกลุ่ม Marketing ตามที่เจ้าของสั่ง

## 2026-12-18 · T-052 · เอาหมวด Social media content ออกจาก Playground
- ผู้ทำ: Claude
- Section ที่แตะ: #playground (`CATS`, การ์ดตัวอย่าง), README.md, docs/spec.md, TASKS.md
- เปลี่ยน: เอาหมวด Social media content และการ์ดตัวอย่าง 2 ใบออกตามที่เจ้าของสั่ง เหลือ All works, Graphic design, Video production ตอนนี้ Playground ไม่มีการ์ดตัวอย่างแล้ว
- หมายเหตุ: `WG` ไม่ได้ใช้สร้างการ์ดตัวอย่างแล้ว เก็บไว้เผื่อใช้ภายหลัง

## 2026-12-18 · T-051 · เอาหมวด Playground ที่ไม่ใช้ออก
- ผู้ทำ: Claude
- Section ที่แตะ: #playground (`CATS`, ตัวอย่างการ์ด, ปุ่ม `#cats`), README.md, docs/spec.md, TASKS.md
- เปลี่ยน: เอาหมวด Photography, Motion graphics, AI creative, Experimental และการ์ดตัวอย่างของหมวดเหล่านี้ออกตามที่เจ้าของสั่ง เหลือ All works, Graphic design, Video production, Social media content
- หมายเหตุ: ใน `CATS` ตั้งเป็น `null` แทนการลบ เพื่อไม่ต้องเปลี่ยนเลข `WORKS[].c` ห้ามใส่หมวดเหล่านี้กลับ

## 2026-12-18 · v23 · T-050 · ปกตัวอักษร SEO&AEO
- Codex ปรับ #work ใน index.html, README.md, docs/spec.md และ TASKS.md · [PR #38](https://github.com/auu-com/portfolio/pull/38)
- ใช้ข้อความจริงบนพื้นดำและเส้นส้มในภาพย่อ พรีวิว และรายละเอียด โดยไม่โหลดไฟล์ภาพเพิ่ม ตรวจ Chrome 1440px และ 375px EN/TH รวมโหมดลดการเคลื่อนไหว ไม่พบ console error

## 2026-12-18 · v22 · T-049 · เพิ่มวิดีโอ Trandar 8 คลิป
- Codex ปรับ #playground ใน index.html, assets/playground, README.md, docs/spec.md และ TASKS.md · [PR #37](https://github.com/auu-com/portfolio/pull/37)
- เพิ่ม 6 คลิปแนวตั้งและ 2 คลิปแนวนอนพร้อมชื่อ EN/TH ลดขนาดรวมจาก 707.7 เป็น 105.7 MB ใช้ปก WebP รวม 118 KB ปิดเบอร์โทรท้าย HTW และประวัติการกันเสียงด้วยชื่อเว็บไซต์
- สร้างการ์ดใกล้หน้าจอ โหลด MP4 เมื่อเลือกเล่นเท่านั้น ทดสอบ Chrome 1440px และ 375px เล่นครบทั้ง 8 คลิป ปิดแล้วหยุด ไม่มี console error
- Lighthouse Performance บน localhost ใน Chrome headless ค่ามัธยฐาน 3 รอบ Mobile 69/100 Desktop 98/100 เป้าหมาย 85 เครื่องทดสอบมีคำเตือน CPU ช้าในโหมด Mobile

## 2026-12-18 · v21 · T-048 · ลดขนาดคลิปสนามยิงปืนพันระวัง
- Codex แทนที่ `assets/playground/phan-rawang.mp4` ใน Video production และอัปเดต README, spec และ TASKS · [PR #36](https://github.com/auu-com/portfolio/pull/36)
- เข้ารหัสจากต้นฉบับเป็น H.264/AAC แบบ Fast Start ลดจาก 38,286,495 เหลือ 20,405,871 ไบต์ คง 720p 30 fps ความยาว 1:32 และป้ายเว็บไซต์แทนเบอร์โทร
- ทดสอบ Chrome บน localhost ที่ 1440 และ 375px ทั้ง EN/TH รวมโหมดลดการเคลื่อนไหว โหลดเมื่อกดเล่น เลื่อนไปวินาทีที่ 87 ได้ หยุดเมื่อปิด ไม่พบข้อผิดพลาดใน console

## 2026-12-18 · T-003 · ผลลัพธ์จริงของ Trandar SEO & AEO
- ผู้ทำ: Claude
- Section ที่แตะ: #work (`PJ.seo`), docs/spec.md, TASKS.md
- เปลี่ยน: ใส่หัวข้อ 02 The challenge (ก่อนเริ่มงานมีการแสดงผลราว 50 ครั้งต่อวัน) และ 08 Results & impact ทั้ง EN/TH: การแสดงผลต่อวัน ~50 → ~3,000, คลิก 5.98K, การแสดงผล 162K, CTR เฉลี่ย 3.7%, อันดับเฉลี่ย 8.3 จาก Google Search Console 17 ธ.ค. 2568 – ธ.ค. 2569
- หมายเหตุ: ตัวเลขทั้งหมดมาจากเจ้าของ (ข้อความ + ภาพหน้าจอ Search Console) สถานะยังเป็น In progress เพราะงานยังดำเนินอยู่

## 2026-12-18 · v20 · T-047 · Crafted by Trandar
- Codex เพิ่มวิดีโอใน `#playground` ของ `index.html` พร้อม `assets/playground/crafted.mp4` และ `crafted.webp` อัปเดต README, spec และ TASKS · [PR #34](https://github.com/auu-com/portfolio/pull/34)
- คลิป 1300×720 H.264/AAC แบบ Fast Start ขนาด 6,021,029 ไบต์ ปก WebP 20,518 ไบต์ โหลด MP4 เมื่อกดเล่น จัดการ์ดวิดีโอสองใบให้เห็นพร้อมกันเมื่อกรองหมวด
- ทดสอบ Chrome บน localhost ที่ 320, 375 และ 1440px ทั้ง EN/TH รวมโหมดลดการเคลื่อนไหว ตรวจการเล่น เลื่อนเวลา ปิด และสลับคลิป ไม่พบ console error หรือคำขอ MP4 ก่อนกด
- Lighthouse Performance บน localhost มือถือ 70, 55, 70 มัธยฐาน 70 เดสก์ท็อป 73, 81, 92 มัธยฐาน 81 ต่ำกว่าเป้า 85 มีคำเตือน CPU ช้าในการจำลองมือถือ

## 2026-12-18 · T-046 · วงแหวน Playground พอดีกรอบ
- Claude เพิ่ม ringFit() ใน #playground: เมื่อมีผลงานมากขึ้น (18 ชิ้นหลัง T-044) รัศมีวงแหวนใหญ่ขึ้นจนการ์ดหน้าสุดล้นกรอบ ตอนนี้ perspective ปรับตามรัศมีและความสูงพื้นที่ การ์ดหน้าสุดขยายไม่เกิน ~1.35 เท่า และยกวงแหวนขึ้นชดเชยการเอียง -6° (เฉพาะจอ >600px)
- ทดสอบ 1338×683, 1440×860, 375px: การ์ดอยู่ในกรอบทั้งบนล่าง ไม่มี error ไม่มี scroll แนวนอน

## 2026-12-18 · T-045 · ปกและแกลเลอรี Harmony Rocket to the Star 2026
- Codex แก้ #work และหน้ารายละเอียดใน index.html เพิ่ม WebP ใน assets/ และอัปเดต README.md, docs/spec.md, TASKS.md
- ใช้ภาพทางเข้า Phothalai Bangkok เป็นภาพย่อ ภาพเมื่อชี้เมาส์ และภาพแรกในแกลเลอรี ตามด้วยจุดลงทะเบียน บูธกิจกรรม และงานเลี้ยง พร้อมคำบรรยายและ alt EN/TH โหลดภาพเต็มเมื่อเปิดโปรเจกต์
- ทดสอบ Chrome ที่ 1440×900, 1280×720 และ 375×812 ตรวจปุ่มก่อนหน้าและถัดไป ลูกศรคีย์บอร์ด ปัดบนจอสัมผัสจำลอง ลากด้วยเมาส์ เปิดซ้ำ สลับภาษาและโหมดลดการเคลื่อนไหว ไม่พบข้อผิดพลาดในคอนโซลหรือการเลื่อนแนวนอน

## 2026-12-18 · T-044 · แยกกราฟิก Trandar เป็นผลงานเดี่ยว 6 ชิ้น
- Codex แก้ #playground ใน index.html, assets/playground, README.md, docs/spec.md และ TASKS.md
- แยก 3 อัลบั้มคู่เป็น 6 การ์ดตามลำดับที่เจ้าของส่งมา มีชื่อและคำบรรยาย EN/TH ซ่อนตัวนับและแถบนำทางในภาพเดี่ยว คงอัลบั้มวัดกลางบางปลาม้า 4 ภาพ
- เพิ่มภาพย่อ WebP 3 ไฟล์ โหลดพื้นหลังเบลอเมื่อภาพย่อพร้อม ทดสอบ Chrome ที่ 375 และ 1440px ทั้ง 3D และ Grid สลับภาษาและลดการเคลื่อนไหว เปิดภาพเดี่ยวสลับกับอัลบั้มได้ ไม่พบ console error หรือหน้าเว็บล้นแนวนอน

## 2026-12-18 · T-043 · การ์ด Playground ขนาดเท่ากัน
- Claude ทำให้การ์ดทุกใบในวงแหวน 3D และ Grid เป็นกรอบ 4:5 ขนาดเดียวกัน (ยกเลิกความสูงตามภาพจาก T-042) ปกอัลบั้มใช้ object-fit:contain ภาพไม่ถูกตัด เติมพื้นด้วยภาพเดียวกันแบบเบลอผ่าน --bg ใน tileHTML
- ทดสอบ 1440 และ 375px: ทุกการ์ดในวงแหวน 200×250 ไม่มี error ไม่มี scroll แนวนอน สลับ TH และโหมดลดการเคลื่อนไหวได้

## 2026-12-18 · T-042 · ปกอัลบั้มเต็มกรอบ
- Codex ปรับ CSS ใน #playground และ docs/spec.md ให้กรอบปกปัจจุบันและปกใหม่สูงตามภาพในวงแหวนและ Grid โดยคงภาพเต็มเมื่อเปิดดู

## 2026-12-18 · T-041 · กราฟิกสินค้า Trandar
- Codex เพิ่ม 3 อัลบั้ม รวม 6 ภาพใน #playground พร้อมปก WebP และคำบรรยาย EN/TH ปรับ index.html, assets/playground, README.md, docs/spec.md และ TASKS.md
- ทดสอบ Chrome ที่ 375 และ 1440px ทั้งวงแหวนและตาราง สลับภาษาและโหมดลดการเคลื่อนไหว ตรวจว่าอัลบั้มวัดยังเริ่มภาพเดิม

## 2026-12-18 · T-040 · วิดีโอใน Playground พรีวิวเต็มกรอบ
- ผู้ทำ: Claude
- Section ที่แตะ: `#playground` (CSS `.film`)
- เปลี่ยน: การ์ดวิดีโอใช้ภาพปกเต็มกรอบ (object-fit:cover) มีชื่อแบรนด์/ความยาวด้านบนและปุ่มเล่น+ชื่อด้านล่างบนไล่เฉดดำ; หมวด Video production (การ์ดเดียว) แสดงเต็มกรอบ 16:9; กดแล้วเปิด `#filmView` ขนาดจริง 16:9 เหมือนเดิม

## 2026-12-18 · v19 · T-039 · ตัวละครพิกเซลวิ่งตามหัวข้อสารบัญ
- ผู้ทำ Codex · [PR #26](https://github.com/sirapong-dotcom/portfolio/pull/26)
- แก้ `#toc` และการรักษาตำแหน่งหัวข้อเมื่อสลับภาษาใน `index.html` อัปเดต `README.md`, `docs/spec.md` และ `TASKS.md`
- ใช้ไฟล์ตัวละครเดิมวิ่งตามหัวข้อที่อ่านแล้วหยุดบนขีดสีส้ม มือถือแสดงตัวละครที่ปุ่มเมื่อพับและที่หัวข้อเมื่อเปิด โหมดลดการเคลื่อนไหวข้ามท่าวิ่ง
- ทดสอบ Chrome บน localhost ที่ 1440×900, 1280×720, 1024×375, 375×812, 320×568 และ 812×375 ตรวจการเลื่อน ข้ามหัวข้อ สลับ EN/TH และลดการเคลื่อนไหว ไม่พบ console error หรือการเลื่อนแนวนอน
- ใช้ T-039 ต่อจากการจองเดิมใน `task/T-032-toc-walker` เนื่องจาก T-032 บน main เป็นงานโลโก้

## 2026-12-17 · T-038 · เพิ่ม YouTube, TikTok, LinkedIn, Website ในเครื่องมือ Marketing
- ผู้ทำ: Claude
- Section ที่แตะ: `#tools` (`TOOLS`, `LOGO`)
- เปลี่ยน: เพิ่ม 4 โลโก้ใน Marketing (path จาก simple-icons 8.15.0 สำหรับ YouTube/TikTok/LinkedIn และ MDI `web` สำหรับ Website) สีแบรนด์ #FF0000 / #000000 / #0A66C2 / #2563EB

## 2026-12-17 · T-037 · ชื่อภาษาไทยเมื่อเปลี่ยนเป็น TH
- ผู้ทำ: Claude
- Section ที่แตะ: `#hero` (`#name`), โลโก้ nav (`#logoN`), footer (`#footN`)
- เปลี่ยน: `setName()` เรียกใน `setLang()` สร้างตัวอักษรชื่อใหม่ (`SIRAPONG.` / `ศิรพงษ์.` แยกตาม grapheme) แล้วคำนวณเส้นทางตัวละครพิกเซลใหม่; `letters` เป็น `let`; `fitRoute()` ใช้ดัชนีตัวสุดท้ายตามจำนวนตัวอักษรแทนเลขตายตัว และวัดความสูงตัวอักษรด้วย "ร" เมื่อเป็นไทย; footer ไทยเป็น "ศิรพงษ์ วุฒิอรรถสาร"

## 2026-12-17 · v18 · T-036 · วิดีโอสนามยิงปืนพันระวัง
- ผู้ทำ Codex · [PR #23](https://github.com/sirapong-dotcom/portfolio/pull/23)
- แก้ `#playground` ใน `index.html`, เพิ่มปก WebP และ MP4 ใน `assets/playground/` และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- เพิ่มการ์ด Video production ใน 3D และ Grid กดเพื่อโหลดและเล่นคลิปผ่านตัวควบคุมของเบราว์เซอร์ หยุดเสียงและยกเลิกการโหลดเมื่อปิด
- ไฟล์เว็บ 1280×720 ความยาว 1:32 ขนาด 38,286,495 ไบต์ คงเสียงต้นฉบับ แทนเบอร์โทรบนการ์ดท้ายคลิปด้วยเว็บไซต์ Trandar
- ทดสอบ Chrome บน localhost ที่ 320, 375, 812 และ 1440 พิกเซล ทั้ง EN/TH ตรวจการเล่น เลื่อนเวลา ปิด เปิดใหม่ ลดการเคลื่อนไหว และแกลเลอรีเดิม ไม่พบ console error หรือการเลื่อนแนวนอน
- Lighthouse บน localhost โหมดละ 3 รอบ Performance มือถือ 91, 99, 99 มัธยฐาน 99 และเดสก์ท็อป 100, 99, 100 มัธยฐาน 100

## 2026-12-17 · v17 · T-009 · กราฟิกชุดวัดกลางบางปลาม้า
- ผู้ทำ Codex · [PR #22](https://github.com/sirapong-dotcom/portfolio/pull/22)
- แก้ `#playground` ใน `index.html`, เพิ่ม WebP ใน `assets/playground/` และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- แทนการ์ดตัวอย่างใน Graphic design ด้วยผลงาน Trandar ชุดเดียวทั้ง 3D และ Grid ใช้ภาพที่ 2 เป็นปก เปิดที่ภาพถัดไป เลือกดูทั้ง 4 ภาพได้ด้วยภาพย่อ ปุ่ม ลูกศรคีย์บอร์ด หรือปัดบนจอสัมผัส
- ทดสอบ Chrome บน localhost ที่ความกว้าง 320, 375, 812 และ 1440 พิกเซล ทั้ง EN/TH และโหมดลดการเคลื่อนไหว ไม่พบ console error หรือการเลื่อนแนวนอน โหลดภาพเต็มเมื่อเปิดแกลเลอรี
- Lighthouse บน localhost โหมดละ 3 รอบ Performance มือถือ 93, 86, 94 มัธยฐาน 93 และเดสก์ท็อป 100, 100, 99 มัธยฐาน 100

## 2026-12-17 · T-035 · เอาส่วน How I work ออก
- ผู้ทำ: Claude
- Section ที่แตะ: `#process` (ลบ), nav, `TOCS`, เลข section
- เปลี่ยน: ลบ workflow 7 ขั้น (`PR`, `PRT`, `setFlow`, CSS `.flow`/`.loop`/`.fdet`, key `n4`, `s6`, `pr_t`, `loop`, `ex_step`) และลิงก์ Process ใน nav ตามที่เจ้าของสั่ง; เรียงเลขใหม่ Tools 06, Education 07, Contact 08; ยกเลิก T-012
- หมายเหตุ: อย่าใส่ส่วนนี้กลับมา (key `s7`–`s9` ยังใช้ชื่อเดิม)

## 2026-12-17 · T-034 · ไฮไลต์ "keep moving" ค่อยๆ เลื่อนตาม scroll
- ผู้ทำ: Claude
- Section ที่แตะ: `#story`
- เปลี่ยน: ห่อคำใน `<b>` ของ `mani` ด้วย `mark.mhl` หลัง render, แถบม่วง #9676C8 กว้างตาม `--hp` (0→1 ขณะ mark เลื่อนจาก 62% ถึง 30% ของจอ) ตัวอักษรเป็นสีขาว ดีไซน์มืดเดิมคงไว้; โหมดลดการเคลื่อนไหวแสดงเต็มทันที

## 2026-12-17 · T-033 · เอาส่วน My approach ออก
- ผู้ทำ: Claude
- Section ที่แตะ: `#story`
- เปลี่ยน: ลบช่วงตรึงจอ 4 บท Think/Create/Measure/Grow และอนุภาค 3D (`#chap`, `#gl2`, `CHK`, `CHD`, `initStory`, `drawStory`, key `st_ch`) ตามที่เจ้าของสั่ง เหลือ quote Aidan Cramer ที่คำสว่างทีละคำ
- หมายเหตุ: อย่าใส่ 4 บทนี้กลับมา; `MOTTO` ยังใช้ใน marquee

## 2026-12-16 · T-032 · โลโก้ Le Méridien เป็น SVG ให้คม
- ผู้ทำ: Claude
- Section ที่แตะ: `assets/logo-lemeridien.svg` (ลบ `.webp`), `BR`
- เปลี่ยน: ไฟล์โลโก้จากเจ้าของกว้างแค่ ~330px พอขยายบนจอ retina เลยเบลอ จึง trace เป็นเวกเตอร์ (potrace) สีขาว คมทุกขนาด

## 2026-12-16 · T-031 · โลโก้ Le Méridien ไฟล์จริง
- ผู้ทำ: Claude
- Section ที่แตะ: `assets/logo-lemeridien.webp`
- เปลี่ยน: แทนโลโก้ที่ตัดจากใบประกาศด้วยไฟล์จริงจากเจ้าของ แปลงเป็นตัวอักษรขาวบนพื้นโปร่งใสสำหรับการ์ดพื้นดำ

## 2026-12-16 · T-030 · Brands เลื่อนแนวนอน + Le Méridien + พื้นพิกเซลสีตามโลโก้
- ผู้ทำ: Claude
- Section ที่แตะ: `#brands` (`BR`), `assets/logo-lemeridien.webp`
- เปลี่ยน:
  - `.br` เป็นแถวเลื่อนแนวนอน (scroll-snap) มีปุ่มก่อนหน้า/ถัดไป 44px, ลากด้วยเมาส์, ปัดบนมือถือ, ลูกศรคีย์บอร์ด
  - เพิ่มการ์ดที่ 4 Le Méridien Chiang Rai Resort (Marriotternship ฝ่าย Sales & Marketing)
  - พื้นหลังโลโก้แต่ละการ์ดเป็น canvas พิกเซล (`brPix`) สีตามโลโก้ (`BR[i][6]`) ขยับหนีเมาส์/นิ้วแบบเดียวกับ About หยุดในโหมดลดการเคลื่อนไหว
- หมายเหตุ: โลโก้ Le Méridien ตัดจากรูปใบประกาศ (ความละเอียดต่ำ) ถ้าเจ้าของส่งไฟล์โลโก้จริงมา ให้แทนที่ `assets/logo-lemeridien.webp` (ตัวอักษรขาวพื้นโปร่งใส)

## 2026-12-16 · T-029 · คืนพื้นหลังพิกเซลหลังรูป About
- ผู้ทำ: Claude
- Section ที่แตะ: `#about`
- เปลี่ยน: เจ้าของขอพื้นลายช่องๆ กลับมา คืน canvas + `initAboutPixels()` และกรอบ 10:11 จาก T-025 (ไม่มี `tilt`)
- หมายเหตุ: ที่ดูแปลกก่อนหน้านี้มาจากบั๊ก `.quote` ของ T-027 ไม่ใช่พื้นพิกเซล

## 2026-12-16 · T-028 · คืนดีไซน์เดิมของ Story และ About
- ผู้ทำ: Claude
- Section ที่แตะ: `#story`, `#about`
- เปลี่ยน:
  - เจ้าของบอกว่า 2 ส่วนนี้แสดงผลแปลก ให้คืนดีไซน์เดิมแล้วเปลี่ยนแค่ข้อความ
  - `#story`: คืน manifesto มืด + 4 บท + อนุภาค 3D (ย้อน T-027) แต่ข้อความ manifesto (`mani`) เป็น quote ของ Aidan Cramer พร้อมชื่อผู้พูด (`.mby`)
  - `#about`: เอาพื้นหลังพิกเซล canvas (`initAboutPixels`) ออก กลับเป็นกรอบ 4:5 พื้นขาว + `tilt` แบบเดิม แต่ใช้รูปใหม่ `assets/about-sirapong.webp`
  - แก้บั๊กจาก T-027: CSS `.quote` ของ story ไปชนกับ `.quote` ใน About ทำให้มีกล่องสีเทาทับ
- หมายเหตุ: อย่าใช้ชื่อ class `.quote` ซ้ำ (ใช้แล้วใน About)

## 2026-12-16 · T-027 · แทนส่วน "วิธีคิดของผม" ด้วย quote
- ผู้ทำ: Claude
- Section ที่แตะ: `#story`
- เปลี่ยน:
  - ลบ manifesto, ช่วง 4 บท Think/Create/Measure/Grow และอนุภาค 3D (`CHK`, `CHD`, `initStory`, `drawStory`, `#gl2`, key `mani`, `st_ch`)
  - ใส่ quote ของ Aidan Cramer บนพื้นกระดาษ (SVG noise) ตามภาพที่เจ้าของส่ง ตรึงจอ 190vh (มือถือ 160vh)
  - ไฮไลต์ม่วงบน "keep moving" กวาดตามการเลื่อน ผ่านตัวแปร CSS `--hp` ที่ตั้งใน `storyScroll()`
- หมายเหตุ: quote เป็นภาษาอังกฤษในทั้งสองภาษา (`lang="en"`) หัวข้อซ่อน `st_lab` ยังใช้ในสารบัญ

## 2026-12-16 · T-026 · โลโก้ Magnific ของจริงใน Tools
- ผู้ทำ: Claude
- Section ที่แตะ: `#tools` (`LOGO["Magnific"]`)
- เปลี่ยน: แทนโลโก้ Freepik ด้วยสัญลักษณ์ Magnific (วงกลมดำ ตัว M เจาะขาว) ตามไฟล์ที่เจ้าของส่งมา วาดเป็น path 24×24 แบบ evenodd สีแบรนด์ #000000
- หมายเหตุ: ตัดคำว่า "Magnific" ใต้ตัว M ออกเพราะที่ 40px อ่านไม่ออก ชื่อยังแสดงใน tooltip และ aria-label

## 2026-12-16 · v16 · T-025 · ภาพ About บนพื้นหลังพิกเซลสีขาว
- ผู้ทำ Codex
- แก้ `#about` ใน `index.html` เพิ่ม `assets/about-sirapong.webp` ขนาด 97,172 ไบต์และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- เปลี่ยนเป็นภาพสวมสูทชูสองนิ้วที่ตัดฉากหลังออก รูปอยู่กับที่ พิกเซลด้านหลังเคลื่อนตามเมาส์และสัมผัสแล้วกลับที่เดิม เคารพโหมดลดการเคลื่อนไหว รองรับคำบรรยายภาพ EN/TH
- ทดสอบ Chrome บน localhost ที่ความกว้าง 320, 375, 1280 และ 1440 พิกเซล ตรวจว่าภาพอยู่กับที่ พิกเซลขยับและกลับสู่สภาพเดิม ไม่มีการเลื่อนแนวนอน
- Lighthouse 13.8.0 บน localhost โหมดละสามรอบ คะแนน Performance มือถือ 91, 92, 92 มัธยฐาน 92 เดสก์ท็อป 99, 100, 100 มัธยฐาน 100

## 2026-12-16 · T-024 · กดดูรูปใบประกาศ/รางวัลได้
- ผู้ทำ: Claude
- Section ที่แตะ: `#education`, `assets/certs/` (ไฟล์ .webp 10 ไฟล์)
- เปลี่ยน:
  - การ์ดใบรับรอง (`.ce`) และรางวัล (`.aw`) เป็น `<button>` มีป้าย "View certificate / ดูใบประกาศ"
  - เพิ่ม `<dialog id="certView">` แสดงรูปใบประกาศ ปุ่มปิด 44px, Esc/คลิกพื้นหลังปิด, โฟกัสกลับปุ่มเดิม
  - รางวัลเรียนดีมี 2 รูป เลื่อนด้วยปุ่มหรือลูกศรซ้าย/ขวา
  - `CERT[].img` และ `AWARD[i][2]` = รายชื่อไฟล์ใน `assets/certs/`
- หมายเหตุ: รูปถูกปิดทับข้อมูลส่วนตัวแล้ว (รหัสนักศึกษา, Learner/Course ID ของ CMU MOOC, เกรดเฉลี่ยในรางวัลเรียนดี) ห้ามใส่ไฟล์ต้นฉบับที่ยังไม่ปิดทับ

## 2026-12-16 · T-010 + T-011 · ใบรับรอง รางวัล และปีที่เรียน
- ผู้ทำ: Claude (ตามคำขอเจ้าของ จากไฟล์ที่เจ้าของส่ง)
- Section ที่แตะ: `#education` (markup, CSS `.awards/.aw/.certh/.ce`, ค่าคงที่ `AWARD`, `CTG`, `CERT`, key ใหม่ `ed_c`, `ed_a`, แก้ `ed_d` ทั้ง EN/TH), `README.md`, `docs/spec.md`, `TASKS.md`
- เปลี่ยน: เพิ่มคอลัมน์ "Honours & awards" (เกียรตินิยมอันดับสอง 2568, รางวัลเรียนดีคณะบริหารธุรกิจ ปีการศึกษา 2566 และ 2567) และตาราง "Certificates & courses" 7 ใบ: Marriotternship ฝ่ายขายและการตลาด Le Méridien เชียงราย (เม.ย.–พ.ค. 2567), CMU MOOC 4 วิชา (Data Analyzing, Data Management, Excel Dashboard, Charts and Advanced Report in Excel · ส.ค. 2568), ภาษาจีนกลางเพื่อการท่องเที่ยวและบริการ 30 ชม. (กรมพัฒนาฝีมือแรงงาน · พ.ค. 2568), CMU-eGrad CEFR A2 (ก.ย. 2567)
- ปีที่เรียนยืนยันแล้วเป็น 2021–2025 (ตาม resume และรหัสนักศึกษารุ่น 64)
- ตัดซ้ำ: ไฟล์ PDF/PNG ของใบเดียวกัน และหน้าไทย/อังกฤษของ CMU MOOC นับเป็นใบเดียว
- ไม่ได้ใส่: transcript, ใบรายงานตัวคาดว่าจะจบ, หนังสือรับรองคุณวุฒิ (ใช้แค่ข้อมูลเกียรตินิยม), ใบรับรอง Thailand Marketing Day on Tour 2024 (เจ้าของเคยสั่งเอา TMD 2024 ออก) และไม่แสดงรหัสนักศึกษา คะแนนสอบ หรือเกรดรายปี

## 2026-12-16 · T-001 · รูปโปรไฟล์จริงในส่วน About
- ผู้ทำ: Claude (ตามคำขอเจ้าของ)
- Section ที่แตะ: `#about` (markup + CSS `.photo img`), `assets/profile.webp`, `README.md`, `docs/spec.md`, `TASKS.md`
- เปลี่ยน: ใช้รูปเจ้าของจากงาน Harmony (สูท ดำ เสื้อคอส้ม ชูสองนิ้ว) ตัดคนข้างหลังและพื้นหลังออกเหลือพื้นขาว ครอป 4:5 ขนาด 960×1200 WebP 27 KB แทนภาพ placeholder ป้าย "Placeholder" เอาออก
- หมายเหตุ: ตัดพื้นหลังด้วย SAM + u2net_human_seg (rembg) แล้วเก็บขอบมือ/หน้าเอง ถ้าเจ้าของส่งรูปใหม่ ให้แทนไฟล์ `assets/profile.webp` ขนาด 4:5

## 2026-12-16 · v15 · T-023 · เปลี่ยนท่ากระโดด
- ผู้ทำ Codex
- เปลี่ยน `assets/auu-jump.webp` เป็นท่าชูกำปั้นและยกเข่าสองข้างพร้อมกัน ปรับ `#hero` ใน `index.html` ให้ใช้สัดส่วนภาพจริงและเว้นพื้นที่เหนือศีรษะ อัปเดต `README.md`, `docs/spec.md` และ `TASKS.md`
- ทดสอบท่ากระโดดบน Chrome ที่ความกว้าง 320, 375, 1280 และ 1440 พิกเซล และตรวจการลาก ยื้อ หิ้ว ปล่อยด้วยเมาส์และจอสัมผัสจำลอง

## 2026-12-16 · T-022 · ย้ายแท็บสารบัญไปด้านซ้าย
- ผู้ทำ: Claude (ตามคำขอเจ้าของ)
- Section ที่แตะ: `index.html` (CSS `/* toc */` เท่านั้น), `README.md`, `docs/spec.md`, `TASKS.md`
- เปลี่ยน: การ์ดสารบัญย้ายจากขวาไปซ้ายกลางจอ ขีดอยู่ซ้ายของชื่อ และขยายออกไปทางขวา บนมือถือปุ่มย้ายไปมุมซ้ายล่าง
- ทดสอบ: Playwright 1280×800 และ 375×812 ทั้ง EN/TH ลิงก์กระโดดไป Tools ได้ ไม่มี error ไม่มี scroll แนวนอน

## 2026-12-16 · v14 · T-021 · กระโดด ยื้อ และหิ้วตัวละคร
- ผู้ทำ Codex
- แก้ `#hero` ใน `index.html` เพิ่มภาพ WebP โปร่งใสสามท่าใน `assets/` รวม 159,878 ไบต์ และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- คลิกหรือแตะเพื่อกระโดดจากตำแหน่งปัจจุบัน ลากสั้น ๆ เพื่อให้ตัวละครยื้อ ดึงต่อเพื่อหิ้ว ปล่อยแล้วตก เด้ง และเดินต่อจากจุดลงบนชื่อ รองรับ Enter/Space และโหมดลดการเคลื่อนไหว
- ตรวจ Chrome บน localhost ที่ 320, 375, 1280 และ 1440 พิกเซล ทั้ง EN/TH ทดสอบจำลองเมาส์และจอสัมผัส ตรวจการกระโดดจากท่าเดิน นั่ง นอน และการลากเร็วแล้วปล่อย
- Lighthouse 13.8.0 บน localhost วัด Performance บน Chrome ก่อนปรับจังหวะปล่อยเร็ว มือถือ 100, 92, 100 และเดสก์ท็อป 100, 100, 99 ค่ามัธยฐาน 100 ทั้งสองโหมด

## 2026-12-16 · v13 · T-020 · ท่าเดิน นั่ง และนอนบนชื่อ SIRAPONG
- ผู้ทำ Codex
- แก้ `#hero` ใน `index.html` เพิ่มภาพ WebP โปร่งใสใน `assets/` และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- เพิ่มภาพเดินสี่เฟรม นั่งห้อยขา และนอนหลับ รวม 230,438 ไบต์ คำนวณเส้นทางตามตำแหน่งตัวอักษรหลังโหลดฟอนต์และเมื่อขนาดจอเปลี่ยน
- แตะ คลิก หรือใช้คีย์บอร์ดเพื่อทักทายด้วยท่ายืนถือบัตร auu. เมื่อเปิดโหมดลดการเคลื่อนไหวตั้งแต่เริ่มจะโหลดเฉพาะท่ายืน
- ทดสอบ Chrome ทั้ง EN/TH กว้าง 320, 375, 1280 และ 1440 พิกเซล ตรวจเดินทั้งสองทิศ ครบ 4 เฟรม สลับนั่งและนอน แตะปลุก และหยุดหรือเปิดการเคลื่อนไหวอีกครั้ง
- Lighthouse 13.8.0 บน localhost วัด Performance บน Chrome โหมดละสามรอบ มือถือ 100, 92, 92 มัธยฐาน 92 เดสก์ท็อป 100 ทั้งสามรอบ

## 2026-12-16 · v12 · T-019 · ตัวละครพิกเซลบนหน้าแรก
- ผู้ทำ Codex
- แก้ `#hero` ใน `index.html` เพิ่ม `assets/sirapong-auu.webp` และอัปเดต `README.md`, `docs/spec.md`, `TASKS.md`
- ใช้ภาพพิกเซลถือบัตร auu. ขนาด 111,800 ไบต์เหนือชื่อแทนตัวละคร 3D แสดงได้แม้ไม่มี WebGL คงอนุภาคพื้นหลังและสารบัญของ T-018 ไว้
- ตัวละครขยับตามเมาส์และกระโดดทักทายเมื่อคลิก แตะ หรือกด Enter/Space ข้อความเปลี่ยนตามภาษา EN/TH และยังทักทายได้เมื่อปิดการเคลื่อนไหว
- ทดสอบ Chrome บน localhost ที่ความกว้าง 320, 375, 1280 และ 1440 พิกเซล ทั้งสองภาษาและโหมดลดการเคลื่อนไหว

## 2026-12-16 · v11 · T-018 · สารบัญด้านข้าง
- ผู้ทำ: Claude (ตามคำขอเจ้าของ)
- Section ที่แตะ: `index.html` (เพิ่ม `nav#toc` ใต้ header, CSS `/* toc */`, ค่าคงที่ `TOCS`, ฟังก์ชัน `tocUpd()`/`tocSet()`, key ใหม่ใน `T.en`/`T.th`: `toc_t`, `toc_n`, `toc_h`), `README.md`, `docs/spec.md`, `TASKS.md`
- เปลี่ยน: เพิ่มการ์ดสารบัญลอยขวากลางจอ แสดงขีดของทั้ง 11 ส่วนและเลขส่วนปัจจุบัน (เช่น 03/11) ชี้เมาส์หรือกดปุ่มแล้วขยายเป็นรายชื่อพร้อมเลขและหัวข้อ "Contents · 11 sections" คลิกเพื่อกระโดดไปส่วนนั้น ส่วนที่กำลังดูอยู่เป็นขีดสีส้มและมี `aria-current`
- มือถือ (≤900px): เป็นปุ่มมุมขวาล่าง แตะแล้วเปิดรายการ ปุ่มสูง 44px แตะชื่อแล้วปิดเอง กด Esc หรือแตะข้างนอกเพื่อปิด
- ทดสอบ: Playwright 1280×800 และ 375×812 ทั้ง EN/TH คลิกไป Tools แล้วหัวข้อขึ้นที่ใต้ nav และตัวนับเป็น 09 ไม่มี error ไม่มี scroll แนวนอน
- หมายเหตุ: เพิ่ม/ลบ section ต้องแก้ `TOCS` ด้วย

## 2026-12-16 · v10 · T-013 · ลดขนาดภาพและเวลาโหลดหน้าแรก
- ผู้ทำ Codex
- ส่วนที่แก้ ได้แก่ `#hero`, `#story`, `#brands`, `#work`, การโหลดฟอนต์และสคริปต์ใน `index.html`, `assets/`, `README.md`, `docs/spec.md` และ `TASKS.md`
- แปลงโลโก้ 3 แบรนด์เป็น WebP แบบ lossless และแยกภาพ Rocket เป็นรูปย่อกับปกเต็ม เก็บไฟล์ PNG/JPG ต้นฉบับไว้ รูปย่อและโลโก้โหลดเมื่อเข้าใกล้จอ ปกเต็มโหลดเมื่อเปิดรายละเอียด ภาพที่ใช้ครบทุกขนาดรวม 161,280 ไบต์ จากเดิม 264,571 ไบต์ ลดลง 39%
- ให้เนื้อหาแสดงได้ระหว่างโหลดฟอนต์และ Three.js เริ่มสร้างฉากอนุภาคเมื่อใกล้ถึงช่วง 4 บท ลดการวัดตำแหน่งซ้ำ และเพิ่ม favicon จุดสีส้มเพื่อแก้ 404
- ทดสอบ Lighthouse 13.8.0 บน localhost ด้วย Chrome 158 โหมดละ 3 รอบ ค่ามัธยฐาน Performance มือถือ 82 → 88 (รอบหลังแก้ 89, 83, 88) และเดสก์ท็อป 94 → 99 (100, 99, 99) ค่ามัธยฐาน LCP มือถือ 3.6 → 1.4 วินาที คะแนนขึ้นกับเครื่องและการเชื่อมต่อ CDN
- ทดสอบ Chrome ที่ 1440×900 และมือถือจำลอง 375×812 ทั้ง EN/TH การลดการเคลื่อนไหว ลิงก์ไปส่วนผลงาน การกรอง และการเปิดรายละเอียด ไม่พบการเลื่อนแนวนอนหรือข้อผิดพลาดใน console

## 2026-12-16 · T-017 · กฎใหม่: PR ค้างให้รีวิวแล้ว merge ได้เลย
- ผู้ทำ: Claude (ตามคำสั่งเจ้าของ)
- Section ที่แตะ: `README.md`, `AGENTS.md`, `TASKS.md`
- เปลี่ยน: เพิ่มข้อ 0 ในกติกา agent ว่าถ้ามี PR เปิดค้าง ให้รีวิวแล้ว merge เข้า `main` ได้เลยโดยไม่ต้องรอเจ้าของ พร้อมขั้นตอนรีวิว

## 2026-12-16 · T-014 · เปิดเว็บจริงด้วย GitHub Pages
- ผู้ทำ: Claude
- Section ที่แตะ: `README.md`, `TASKS.md`, `.nojekyll`
- เปลี่ยน: เจ้าของตัดสินใจเปิดเว็บผ่าน GitHub Pages และทำ repo เป็น public, เพิ่ม `.nojekyll`, README มี URL และกติกา deploy
- หมายเหตุ: การเปลี่ยน visibility และเปิด Pages ทำใน Settings โดยเจ้าของ

## 2026-12-16 · T-016 · ให้ AI ทุกเจ้าทำงานบน repo นี้ได้
- ผู้ทำ: Claude
- Section ที่แตะ: `README.md`, `TASKS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursorrules`
- เปลี่ยน: เพิ่มไฟล์คำสั่งของ Gemini/Copilot/Cursor ที่ชี้ไป `AGENTS.md`, ระบุว่า repo นี้คือแหล่งหลัก, ยกเลิกแผน GitHub Pages (ลบ `.nojekyll`)
- หมายเหตุ: เจ้าของไม่ต้องการเปิดเว็บสาธารณะหรือทำ repo เป็น public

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
