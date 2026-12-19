# Prompt สำหรับสร้างเว็บพอร์ตโฟลิโอ (v32)

คัดลอกทั้งหมดในกรอบด้านล่างไปใช้กับ AI ตัวไหนก็ได้ (Claude, ChatGPT, v0, Cursor ฯลฯ) อัปเดตข้อมูลที่มีเครื่องหมาย [ ] ก่อนส่ง

```
บทบาท: คุณคือ Creative Front-end Developer และ UX/UI designer ระดับสตูดิโอ ถนัด Three.js, GSAP และ micro-interaction

เป้าหมาย: สร้าง Interactive Portfolio Website ส่วนตัวหน้าเดียว อ่านง่าย มีลูกเล่นตอบสนองเมาส์และการเลื่อน
แรงบันดาลใจด้านความรู้สึกจาก lusion.co และ dogstudio.co แต่ดีไซน์ต้องเป็นของใหม่ทั้งหมด

== Positioning ==
SIRAPONG. (Sirapong Wuttiattasarn) · Digital Marketing & Creative Strategist
Tagline: Turning Business Challenges into Creative Marketing Solutions.
Personal branding: Think like a strategist. Create like a designer. Measure like an analyst. Grow like a business owner.

== ดีไซน์ (เน้นอ่านง่าย) ==
- ส่วนเนื้อหาเป็นพื้นสว่าง #F6F6F4 ตัวอักษร #0A0A0A ข้อความรอง #4A4A4A การ์ดขาว เส้นแบ่ง #DEDEDE
- Hero, Creative playground และ Contact เป็นแถบมืด #0A0A0A ตัวอักษร #F5F5F5 ข้อความรอง #BDBDBD
- สีเน้น Electric Orange #FF5C00 (ปุ่ม ขีดใต้หัวข้อ จุดเน้น), ส้มเข้ม #C24600 สำหรับข้อความเล็กบนพื้นสว่าง (คอนทราสต์ ≥ 4.5:1)
- ฟอนต์: Space Grotesk (หัวข้อ), Inter (เนื้อหา), IBM Plex Sans Thai (ภาษาไทย) เนื้อหา 17px line-height 1.7
- Nav เปลี่ยนสีอัตโนมัติตามพื้นหลังที่อยู่ข้างใต้ (ใสบนส่วนมืด / ขาวเบลอบนส่วนสว่าง)
- ปุ่มสลับ EN/TH และปุ่มลดการเคลื่อนไหว ไม่มีโหมด Creative
- UX: ปุ่มทุกตัวสูง ≥ 44px, focus ring ชัด, ไอคอนเป็น SVG (ไม่ใช้ emoji), รองรับ prefers-reduced-motion, ไม่มี scroll แนวนอน

== Sections ==
Hero: ชื่อใหญ่เต็มจอ ตัวอักษรขยับหนีเมาส์, คำ Marketing หมุนเป็น Strategy/Creative/Technology, ตัวละครพิกเซลเต็มตัวของเจ้าของสวมแว่นกลม เสื้อเชิ้ตขาว กางเกงดำ เดินไปกลับบนขอบชื่อ SIRAPONG สลับนั่งห้อยขาและนอนหลับ มีตัว z สีส้มลอยขึ้นขณะหลับ ตัวอักษรใกล้ตัวละครอยู่กับที่ ส่วนตัวอื่นยังขยับหนีเมาส์ คลิก แตะ หรือกด Enter/Space เพื่อกระโดดชูกำปั้นสองข้างเหนือศีรษะ ยกเข่าคู่ขึ้นพร้อมกัน แล้วลงตรงตำแหน่งเดิม จากนั้นยืนถือบัตร “auu.” พร้อมบอลลูนคำทักทายตามภาษา ลากด้วยเมาส์หรือนิ้วแล้วตัวละครจะยื้อไปตามทิศที่ดึง ถ้าปล่อยเร็วจะกลับมายืนที่เดิม เมื่อดึงจนหลุดตัวละครจะห้อยและแกว่งตามมือ ปล่อยแล้วตกด้วยความเร่ง เด้งเบา ๆ และเดินต่อจากจุดที่ลงบนชื่อ ทักทายอัตโนมัติครั้งแรกเมื่อเปิดการเคลื่อนไหว โหมดลดการเคลื่อนไหวแสดงท่ายืนและยังเปิดคำทักทายได้,
      ปุ่ม Explore my work และ Download resume, แถบ marquee สีส้มประโยค personal branding
Story (แถบมืด ต่อจาก marquee): quote "Success isn’t linear. It’s built on pivots, failures, and reinvention. Adapt, learn, and keep moving." — Aidan Cramer ตัวใหญ่ คำสว่างขึ้นทีละคำตามการเลื่อน (คำไฮไลต์เป็นสีส้ม) (เจ้าของสั่งเอาช่วง 4 บท My approach ออกแล้ว T-033) · "keep moving" มีแถบไฮไลต์สีม่วงค่อยๆ กวาดตามการเลื่อน
หัวข้อทุก section: คำค่อยๆ ลอยขึ้นทีละคำเมื่อเลื่อนมาถึง (ตัดคำไทยด้วย Intl.Segmenter)
สารบัญด้านข้าง (ทุกหน้า): การ์ดลอยซ้ายกลางจอ แสดงขีดของทั้ง 10 ส่วน (Intro, How I think, 01–08) และเลขส่วนปัจจุบัน เช่น 03/10 ชี้เมาส์หรือกดปุ่มแล้วขยายเป็นรายชื่อพร้อมเลข คลิกเพื่อกระโดดไปส่วนนั้น รองรับ EN/TH และรักษาตำแหน่งหัวข้อเมื่อสลับภาษา
   ตัวละครจิ๋ววิ่งตามหัวข้อปัจจุบันด้วย auu-walk.webp 4 เฟรม แล้วกลับมายืนบนขีดสีส้มด้วย sirapong-auu.webp โหมดลดการเคลื่อนไหวเปลี่ยนตำแหน่งทันทีโดยไม่วิ่ง
   มือถือแสดงตัวละครบนปุ่มสารบัญมุมซ้ายล่าง เมื่อแตะเปิดรายการจะแสดงตัวละครที่หัวข้อปัจจุบัน เลื่อนรายการให้เห็นหัวข้อนั้นแม้จอเตี้ย แตะชื่อแล้วปิดเอง กด Esc หรือแตะข้างนอกเพื่อปิด
01 About: ภาพถ่ายสวมสูทสีดำชูสองนิ้วในกรอบ 10:11 ใช้ WebP โปร่งใส โหลดเมื่อใกล้ถึงจอ ภาพบุคคลอยู่กับที่ พื้นหลังพิกเซลสีขาวแยกตัวตามเมาส์หรือสัมผัสแล้วกลับที่เดิมเมื่อเลื่อนออกหรือปล่อย หยุดขยับในโหมดลดการเคลื่อนไหว + quote "I believe great marketing starts with understanding people." + 3 ย่อหน้า
02 Expertise: การ์ด 6 ด้าน เอียง 3D ตามเมาส์และมีแสงส้มตามเคอร์เซอร์ คลิกแล้วแสดงลิงก์ case study ที่เกี่ยวข้อง
   Marketing Strategy / Digital Marketing / Creative & Content / Website, SEO & AEO / Data & Analytics / AI & Automation
03 Brands & experience: การ์ดโลโก้จริง 4 แบรนด์ เลื่อนแนวนอนได้ (ปุ่ม/ลาก/ปัด) (Trandar, Harmony Foundation, Allable, Le Méridien Chiang Rai Resort) พื้นหลังโลโก้เป็นพิกเซลสีตามโลโก้ที่ขยับตามเมาส์ hover แล้วการ์ดยกขึ้น โลโก้ขยาย
   Employment: Trandar Acoustics, Allable (Online Marketing Specialist, ต.ค. 2025–ปัจจุบัน), Le Méridien Chiang Rai (Marcom intern, เม.ย.–พ.ค. 2024)
04 Selected projects: ใช้ปกตัวอักษร SEO&AEO สีขาวและส้มบนพื้นดำในรายการ พรีวิว และรายละเอียด Trandar SEO & AEO โดยไม่โหลดไฟล์ภาพเพิ่ม · แท็บหมวด (ทั้งหมด / SEO & AEO / เพิ่ม traffic โซเชียล / การตลาดอีเวนต์ / กลยุทธ์และแคมเปญ / AI) กรองแล้วรายการเลื่อนขึ้นทีละแถว · แสดงแค่ 7 รายการแรกของหมวด ที่เหลือซ่อนไว้ ปุ่ม "ดูโปรเจคทั้งหมด (จำนวน)" ใต้รายการกดเพื่อแสดงทั้งหมด/แสดงน้อยลง
   แต่ละแถวมีรูปย่อ hover แล้วรูปลอยตามเมาส์ คลิกเปิด panel case study (รูปปก + 9 หัวข้อ: Overview, Challenge, Objectives, Audience, Role, Strategy, Execution, Results, Learnings) หัวข้อ 08 Results & impact ที่มีข้อมูลจะเป็นกล่องสีส้มอ่อน มีแถบส้มด้านซ้าย ตัวอักษรใหญ่ขึ้น และตัวเลขเป็นตัวหนาสีส้ม (ไม่ทำกับวันที่ในวงเล็บ)
   ไม่แสดงป้ายสถานะ (Completed / In progress ฯลฯ) ทั้งในรายการและใน panel ตามที่เจ้าของสั่ง (T-054) สถานะในวงเล็บด้านล่างเป็นข้อมูลภายในเท่านั้น
   - Trandar SEO & AEO (In progress): keyword research, บทความ SEO, จัดเนื้อหาให้ AI หยิบไปตอบ (AEO), Search Console/GA4 ผลลัพธ์จริง: การแสดงผลต่อวันจาก ~50 เป็น ~3,000, คลิก 5.98K, การแสดงผล 162K, CTR 3.7%, อันดับเฉลี่ย 8.3 (17 ธ.ค. 2568 – ธ.ค. 2569)
   - Social Media Traffic Growth (In progress): ดูแลโซเชียล 13+ ช่องทาง จาก 3 บริษัทในเครือ เน้น Facebook Trandar, Facebook Ads, วิเคราะห์ผล ผลลัพธ์: ยอดวิวเฉลี่ย/เดือนของ Facebook Trandar จาก ~3,000–4,000 เป็น ~11,000–13,000, ยอดวิว 184.3K (organic 170.1K) 1 ม.ค. – 18 ธ.ค. 2569 จาก Facebook Content overview
   - Harmony & Friends WAGC Golf 2026 (Completed) · สื่อก่อนแข่ง วันงาน และหลังงานสำหรับกิจกรรมของ 12 บริษัท
   - Harmony Movie Night #5 (Completed) · วิดีโอ 10 บริษัทและบรอดแคสต์สำหรับผู้ได้รับเชิญ
   - Harmony Movie Night #4 (Completed) · ริชเมนู LINE โปสเตอร์บูธ และคอนเทนต์
   - Harmony Rocket to the Star 2025 (Completed) · การ์ด LINE Broadcast ป้ายเพิ่มเพื่อน และภาพถ่ายหน้างาน
   - Harmony Rocket to the Star 2026 (Completed) · Harmony Movie Night #6 (Completed) · สื่อออนไลน์และหน้างาน LINE OA และงานสตาฟสำหรับกิจกรรม CRM
   - Trandar Marketing Plan 2027 (Proposed) · Trandar Store Campaign [สถานะ] · AI Marketing Workflow (In progress)
05 Creative playground (แถบมืด): ผลงานเรียงเป็นวงแหวน 3D ลากหมุนได้ มีแรงเฉื่อย สลับ Grid ได้ กรองตามหมวด (All works / Graphic design / Video production) คลิกเปิดดู
   Things I made. → การ์ดทุกใบในวงแหวนและ Grid ขนาดเท่ากัน (4:5) ปกอัลบั้มแสดงภาพเต็มไม่ตัดข้อความ ส่วนที่เหลือของกรอบเติมด้วยภาพเดียวกันแบบเบลอ (T-043)
   Graphic design แสดงการ์ดเดี่ยว 10 ใบตามลำดับ คริสต์มาส Harmony Foundation, ฝ้าซับเสียง 6 แบบ, ลอยกระทง, สินค้าขายดี Trandar Store, dBphon S50, ZIVANA, VOKE, dBphon บรรจุภัณฑ์ใหม่, HEPLAR และ FocusF ใช้ภาพย่อ WebP กว้าง 480px กดดูภาพเต็มทีละชิ้นตามสัดส่วนต้นฉบับ มีชื่อและคำบรรยาย EN/TH ไม่มีตัวนับหรือแถบเลื่อนภาพ
   ชุด Trandar ศาลาการเปรียญ วัดกลางบางปลาม้า ใช้ปลาม้า (4) เป็นปก
   แสดงรูปย่อ WebP 480×600 แบบ lazy เปิดแกลเลอรีแล้วจึงโหลดภาพเต็ม 1080×1350 เริ่มที่ภาพ (5) ต่อด้วย (6) และ (7) กลับไปดูปกเต็มได้ เลือกรูปย่อ ปัดซ้ายขวา กดปุ่มหรือลูกศรคีย์บอร์ด ปิดด้วย Esc ปุ่มปิด หรือแตะพื้นหลัง
   Things I made. → Video production แสดงการ์ดสนามยิงปืนพันระวังของ Trandar Acoustics ใช้เฟรมแรกเป็นปก WebP และระบุความยาว 1:32 กดแล้วเล่น MP4 720p ใน dialog ผ่าน video controls และ playsinline ใช้ได้ทั้ง 3D และ Grid หยุดและคืนทรัพยากรเมื่อปิด ใช้ไฟล์เว็บที่แทนเบอร์โทรท้ายคลิปด้วยเว็บไซต์แล้วเท่านั้น
06 Tools: Design: Canva · Video: CapCut · Marketing: Facebook Ads, LINE OA, Meta Business Suite, Google Ads, YouTube, TikTok, Instagram, LinkedIn, Website ·
   Analytics: GA4, Search Console, Semrush · Productivity: Word, Excel, PowerPoint ·
   AI: ChatGPT, Gemini, Claude, Grok, Gemini Notebook, Magnific, Reve, ElevenLabs, MiniMax  (แสดงเป็นโลโก้แอปแบบ inline SVG ในการ์ดหมวดแบบ bento; โลโก้ใกล้เมาส์ขยาย ขยับเข้าหาเมาส์ และเปลี่ยนเป็นสีแบรนด์; hover/แตะขึ้นชื่อแอป; คลิกแล้วหมุน; Magnific ใช้โลโก้ M ของ Magnific)
07 Education & certificates: มหาวิทยาลัยเชียงใหม่ BBA Marketing, minor Mass Communication, GPAX 3.27 ปี 2021–2025 เกียรตินิยมอันดับสอง + รางวัลเรียนดี 2566/2567 + ใบรับรอง 7 ใบ (Marriotternship, CMU MOOC 4 วิชา, ภาษาจีนกลาง 30 ชม., CMU-eGrad A2) · ทุกการ์ดกดดูรูปใบประกาศได้ (dialog, รูปปิดรหัสนักศึกษา/เกรดแล้ว)
08 Contact (แถบมืด): LET'S CREATE / WHAT'S NEXT. — แสดงเฉพาะข้อมูล: อีเมล Sirapong.wutt@gmail.com (ปุ่มคัดลอก),
   LinkedIn https://www.linkedin.com/in/sirapong-wuttiattasarn-a1ba7a335/, Bangkok, Thailand · open to relocate (ไม่มีฟอร์ม ไม่แสดงเบอร์โทร)
Footer: 4 ประโยค personal branding

== เทคนิค ==
v32 ใช้ HTML, CSS และ JavaScript ใน index.html ข้อความ en/th อยู่ใน T โหลด Google Fonts โดยให้ข้อความแสดงได้ก่อนฟอนต์พร้อม และโหลด Three.js r128 ด้วย defer
วิดีโอสนามยิงปืนพันระวังใช้ MP4 แบบ Fast Start ขนาด 20.4 MB ภาพ H.264 1280×720 ที่ 30 fps เสียง AAC 112 kbps
เริ่มสร้างการ์ดผลงานเมื่ออยู่ห่างจากส่วน Playground ไม่เกิน 700px หรือเมื่อเลือกหมวด
Video production มี 10 คลิปในวงแหวนและ Grid ใช้ปก WebP แบบ lazy เริ่มโหลด MP4 เมื่อกดเล่นและคืนทรัพยากรเมื่อปิด ตั้ง portrait:true เพื่อใช้กรอบ 9:16 สำหรับคลิปแนวตั้ง 6 คลิป ส่วน 4 คลิปแนวนอนใช้ 16:9 วิดีโอใหม่ใช้ Fast Start H.264/AAC แนวตั้ง 540×960 แนวนอน 1280×720
เริ่มฉาก Hero หลัง DOM พร้อม และเคารพปุ่มลดการเคลื่อนไหวกับ prefers-reduced-motion
ภาพตัวละครใช้ assets/sirapong-auu.webp พื้นหลังโปร่งใส โหลดทันทีและแสดงได้แม้ไม่มี WebGL โหลด auu-walk.webp (4 เฟรม), auu-sit.webp, auu-sleep.webp, auu-jump.webp, auu-resist.webp และ auu-carry.webp หลังภาพท่ายืนเมื่อเปิดการเคลื่อนไหว ปรับตำแหน่งตามฟอนต์และพื้นที่แสดงชื่อ ใช้ Three.js สำหรับอนุภาคพื้นหลัง
โลโก้แบรนด์ใช้ WebP แบบ lossless Social Media Traffic Growth ใช้ภาพย่อ WebP ของ Facebook, Instagram, LINE, TikTok, YouTube และ LinkedIn ในรายการและพรีวิว เปิดรายละเอียดจึงโหลดปกเต็ม
ภาพย่อโปรเจกต์และโลโก้ใช้ lazy loading และถอดรหัสแบบ async
WAGC Golf ใช้ Pic-455 เป็นปกและภาพย่อ wagc-thumb.webp เปิดรายละเอียดจึงโหลดแกลเลอรี WebP 455, 952, 1766, 2224 พร้อมคำบรรยาย EN/TH
Harmony Movie Night #5 ใช้ Pic_2 เป็นปกและ movie5-thumb.webp เป็นภาพย่อ แกลเลอรี EN/TH แสดง Pic_2, โปสเตอร์ Spider-Man พร้อมลิงก์ขนาดเต็ม, Pic_88, Pic_33 และ Pic_542
Harmony Movie Night #4 ใช้ 251217-505 เป็นปกและภาพย่อ movie4-thumb.webp เปิดรายละเอียดจึงโหลดแกลเลอรี WebP 505, 328, 150, 189 พร้อมคำบรรยาย EN/TH
Harmony Movie Night #6 ใช้ DSC08301 เป็นปก แสดง movie-night-thumb.webp ในรายการและพรีวิว เปิดรายละเอียดจึงโหลดภาพปกและภาพบรรยากาศ 48, 159, 169, 186 ตามลำดับ พร้อมคำบรรยาย EN/TH
Rocket 2025 ใช้ภาพเวที 251220-573 เป็นปกและ rocket25-thumb.webp เป็นภาพย่อ แกลเลอรี EN/TH มีภาพเวที โปสเตอร์พร้อมลิงก์ขนาดเต็ม ฉากถ่ายภาพ ช่วงมอบรางวัล และภาพหมู่
Rocket 2026 ใช้ rocket-entrance-thumb.webp ในรายการและเมื่อชี้เมาส์ เปิดรายละเอียดจึงโหลด WebP 4 ภาพ เริ่มด้วยทางเข้า Phothalai Bangkok (DSC06772) ต่อด้วยจุดลงทะเบียน บูธกิจกรรม และงานเลี้ยง เลื่อนได้ด้วยปุ่ม ปัดหน้าจอ ลากเมาส์ หรือลูกศรคีย์บอร์ด มีตัวนับและคำบรรยาย EN/TH
เป้าหมาย Lighthouse Performance ≥ 85 ทั้ง Mobile และ Desktop
เผยแพร่ผ่าน GitHub Pages จาก root ของ main ที่ https://sirapong-dotcom.github.io/portfolio/ ใช้ path รูปแบบ relative เช่น assets/rocket-entrance.webp
แผนระยะยาวที่รอการตัดสินใจของเจ้าของคือ Next.js หรือ Astro + GSAP และแยกข้อความ en/th เป็น JSON
```

## ข้อมูลที่ยังต้องเตรียม
- รูปโปรไฟล์ และไฟล์ Resume PDF
- รูปปกและรายละเอียดของ case study แต่ละชิ้น
- สถานะของ Store Campaign
- ไฟล์ผลงานเพิ่มเติมสำหรับหมวดอื่นใน Creative playground
