# SIRAPONG. — Interactive Portfolio

เว็บพอร์ตโฟลิโอส่วนตัวแบบ interactive ของ **Sirapong Wuttiattasarn** (Digital Marketing & Creative Strategist)
ได้แรงบันดาลใจด้านความรู้สึกจาก lusion.co และ dogstudio.co แต่ดีไซน์ เลย์เอาต์ และโค้ดเป็นของใหม่ทั้งหมด

> **AI agent ทุกตัว: อ่านไฟล์นี้ให้จบก่อนแก้อะไร** แล้วทำตาม [กติกาการทำงานร่วมกัน](#-กติกาสำหรับ-ai-agent-อ่านก่อนเริ่มงาน) ด้านล่าง
> ไฟล์ที่ต้องอ่านคู่กัน: [`TASKS.md`](TASKS.md) (ใครทำอะไรอยู่) · [`CHANGELOG.md`](CHANGELOG.md) (แก้อะไรไปแล้ว) · [`docs/spec.md`](docs/spec.md) (สเปกเต็ม)

---

## สถานะปัจจุบัน

| | |
|---|---|
| เวอร์ชันล่าสุด | v32 (ดู `CHANGELOG.md`) |
| สถานะ | Mockup ใช้ข้อมูลจริงบางส่วน ยังมี placeholder (ผลลัพธ์ case study, ผลงาน playground) |
| เว็บจริง | https://sirapong-dotcom.github.io/portfolio/ (GitHub Pages จาก branch `main` / root, repo เป็น public) |
| แหล่งความจริง | **repo นี้คือที่เดียวที่ใช้ทำเว็บ** AI ทุกเจ้า (Claude, ChatGPT/Codex, Gemini, Cursor, Copilot ฯลฯ) ทำงานที่นี่ ห้ามแก้สำเนาที่อื่นแล้วไม่ push กลับ |
| งานที่ค้าง | ดู `TASKS.md` |

## Tech stack

- **ไฟล์เดียว** `index.html` (HTML + CSS + JS แบบ vanilla ในไฟล์เดียว ไม่มี build step)
- **Three.js r128** จาก CDN (`cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`) โหลดด้วย `defer` สำหรับอนุภาคใน Hero วงแหวนใน Playground ใช้ CSS 3D
- **Google Fonts**: Space Grotesk (หัวข้อ), Inter (เนื้อหา), IBM Plex Sans Thai (ภาษาไทย)
- ไม่ใช้ GSAP/Lenis ในเวอร์ชันนี้ (แอนิเมชันเขียนเองด้วย `requestAnimationFrame` + IntersectionObserver)
- แผนอนาคตในสเปก: ย้ายไป Next.js/Astro + GSAP และแยกข้อความ i18n เป็น JSON (ยังไม่ได้ทำ)

## โครงสร้างไฟล์

```
.
├── index.html        ← เว็บทั้งหมด (CSS อยู่ใน <style>, JS อยู่ใน <script> ท้ายไฟล์)
├── assets/
│   ├── playground/        ← โปสเตอร์ Harmony Foundation และ Trandar กราฟิกสินค้า Trandar ภาพชุดวัดกลางบางปลาม้าและปกวิดีโอ (WebP) พร้อมวิดีโอ 10 คลิป (MP4)
│   ├── auu-walk.webp      ← ภาพเดินสี่เฟรมเรียงแนวนอน
│   ├── auu-sit.webp       ← ท่านั่งห้อยขา
│   ├── auu-jump.webp      ← กระโดดชูกำปั้นและยกเข่าทั้งสองข้าง
│   ├── auu-resist.webp    ← ท่ายื้อ
│   ├── auu-carry.webp     ← ท่าโดนหิ้ว
│   ├── auu-sleep.webp     ← ท่านอน
│   ├── about-sirapong.webp  ← ภาพบุคคลโปร่งใสในส่วน About
│   ├── sirapong-auu.webp  ← ตัวละครพิกเซลโปร่งใสบนหน้าแรก
│   ├── logo-trandar.webp
│   ├── logo-harmony.webp
│   ├── logo-allable.webp
│   ├── social-traffic*.webp  ← ปกและภาพย่อ Social Media Traffic Growth
│   ├── wagc-*.webp ← ภาพย่อและแกลเลอรี Harmony & Friends WAGC Golf 2026
│   ├── movie5-*.webp ← ภาพงานและโปสเตอร์ Harmony Movie Night #5
│   ├── movie4-*.webp ← ปกและแกลเลอรี Harmony Movie Night #4
│   ├── movie-night-*.webp ← ภาพย่อและภาพงาน Harmony Movie Night #6 จำนวน 5 ภาพ
│   ├── rocket25-*.webp ← ภาพงานและโปสเตอร์ Harmony Rocket to the Star 2025
│   ├── rocket-entrance-thumb.webp  ← รูปย่อในรายการและภาพตัวอย่างเมื่อชี้เมาส์
│   ├── rocket-*.webp      ← ปกทางเข้าและภาพลงทะเบียน บูธกิจกรรม งานเลี้ยงของ Harmony Rocket to the Star 2026
│   └── logo-*.png, rocket.jpg  ← ไฟล์ต้นฉบับ เก็บไว้สำหรับแปลงรูปครั้งต่อไป
├── docs/
│   └── spec.md       ← สเปก/พรอมต์เต็มของเว็บ (ภาษาไทย) — ต้องอัปเดตให้ตรงกับของจริงเสมอ
├── README.md         ← ไฟล์นี้: ภาพรวม + กติกา agent
├── TASKS.md          ← กระดานงาน: Backlog / In progress (มีเจ้าของ) / Done
├── CHANGELOG.md      ← บันทึกการแก้ไขทุกครั้ง (ใหม่สุดอยู่บน)
├── AGENTS.md         ← ทางลัดสำหรับ agent → ชี้มาที่ README
└── CLAUDE.md         ← ทางลัดสำหรับ Claude Code → ชี้มาที่ README
```

## แผนที่ section (ตาม `id` ใน `index.html`)

| ลำดับ | `id` | พื้น | เนื้อหา |
|---|---|---|---|
| – | `#hero` | มืด | ชื่อใหญ่ตัวอักษรหนีเมาส์, คำหมุน Marketing/Strategy/Creative/Technology, ตัวละครพิกเซลเดิน นั่ง และนอนบนชื่อ สลับกับยืนถือบัตร auu. คลิก แตะ หรือใช้คีย์บอร์ดเพื่อกระโดดทักทายที่เดิม ลากเพื่อยื้อและหิ้ว ปล่อยเพื่อตกกลับบนชื่อ, marquee สีส้ม |
| – | `#story` | มืด | quote ของ Aidan Cramer (key `mani`, อังกฤษทั้งสองภาษา) คำสว่างทีละคำ "keep moving" อยู่ใน `mark.mhl` ไฮไลต์ม่วงกวาดตามการเลื่อน (`--hp` ใน `storyScroll()`) |
| 01 | `#about` | สว่าง | ภาพชูสองนิ้วพื้นโปร่งใส (`assets/about-sirapong.webp`) บนพิกเซลสีขาวที่ตอบสนองต่อเมาส์และสัมผัส (`initAboutPixels`, canvas) + quote + 3 ย่อหน้า |
| 02 | `#expertise` | สว่าง | การ์ด 6 ด้าน เอียงตามเมาส์ คลิกแล้วลิงก์ไป case study |
| 03 | `#brands` | สว่าง | การ์ดเลื่อนแนวนอน (ปุ่ม ←/→, ลาก, ปัด, ลูกศรคีย์บอร์ด) โลโก้จริง Trandar / Harmony Foundation / Allable / Le Méridien Chiang Rai Resort บนพื้นพิกเซลสีตามโลโก้ที่ขยับตามเมาส์ (`brPix`) + ประวัติการทำงาน |
| 04 | `#work` | สว่าง | case studies กรองตามหมวด, แสดง 7 รายการแรก (`PJ_MAX`) ที่เหลือซ่อนไว้หลังปุ่มดูทั้งหมด, คลิกเปิด panel 9 หัวข้อ พร้อมปกตัวอักษร SEO&AEO และแกลเลอรี WAGC Golf (4 ภาพ), Harmony Movie Night #6 (5 ภาพ), Harmony Movie Night #5 (5 ภาพ), Harmony Movie Night #4 (4 ภาพ), Harmony Rocket to the Star 2026 (4 ภาพ) และ 2025 (5 ภาพ) |
| 05 | `#playground` | มืด | Things I made. สลับวงแหวน 3D กับ Grid ได้ หมวด Graphic design มีโปสเตอร์เทศกาลและสินค้า 4 ชิ้น กราฟิกสินค้า Trandar 6 ชิ้น และชุดวัดกลางบางปลาม้า 4 ภาพ ส่วน Video production เล่นได้ 10 คลิป ทั้งแนวนอนและแนวตั้ง มีแค่ 3 หมวด: All works, Graphic design, Video production |
| 06 | `#tools` | สว่าง | โลโก้เครื่องมือ (inline SVG) แบบ bento, ขยายและเปลี่ยนสีแบรนด์ตามเมาส์ |
| 07 | `#education` | สว่าง | มช. BBA Marketing 2021–2025 เกียรตินิยมอันดับสอง + รางวัล (`AWARD`) + ใบรับรอง 7 ใบ (`CERT`) |
| 08 | `#contact` | มืด | อีเมล (ปุ่มคัดลอก), LinkedIn, ที่อยู่ระดับเมือง |

ทุกหน้ามี **สารบัญด้านข้าง** (`nav#toc`) ลอยซ้ายกลางจอ แสดงทั้ง 10 ส่วน คลิกเพื่อกระโดดไปยังหัวข้อ ตัวละครพิกเซลวิ่งตามหัวข้อปัจจุบันและยืนบนขีดสีส้ม มือถือแสดงตัวละครข้างตัวนับมุมซ้ายล่าง เมื่อเปิดรายการจะเห็นหัวข้อปัจจุบัน โหมดลดการเคลื่อนไหวเปลี่ยนตำแหน่งทันที รายการมาจาก `TOCS` ถ้าเพิ่ม/ลบ section ต้องแก้ `TOCS` ด้วย

### ข้อมูลอยู่ตรงไหนใน JS (`<script>` ท้าย `index.html`)

| ค่าคงที่ | เก็บอะไร |
|---|---|
| `T` | ข้อความทั้งหมดของ UI แยก `en` / `th` — **แก้ข้อความต้องแก้ทั้งสองภาษา** |
| `EX` | 6 ด้านความเชี่ยวชาญ + id ของ project ที่เกี่ยวข้อง |
| `BR`, `TL` | การ์ดแบรนด์ (`BR[i][6]` = สีพิกเซลหลังโลโก้) และ timeline การทำงาน |
| `ST`, `CAT`, `PJ`, `CSH` | สถานะโปรเจกต์, หมวด, ข้อมูล case study (`img` ปกเต็ม และ `thumb` รูปย่อ และ `gallery` สำหรับภาพเลื่อนดูพร้อมคำบรรยายและ alt EN/TH), หัวข้อ 9 ส่วนของ panel |
| `CATS`, `WG`, `WORKS` | หมวด (`null` = หมวดที่เจ้าของสั่งเอาออก: Photography, Motion graphics, Social media content, AI creative, Experimental ห้ามใส่กลับ) สีตัวอย่าง และผลงานใน Creative playground ชุดภาพใช้ `title` EN/TH, `thumb` และ `images` แต่ละรูปเก็บชื่อไฟล์ WebP โดยไม่รวมนามสกุลกับ alt EN/TH ใน `openAlbum()` งานภาพเดียวไม่มีแถบนำทาง ชุดภาพเปิดตาม `startIndex` หรือเริ่มที่ภาพแรก |
| `WORKS[].video` | งาน Video production ใช้ `c:3`, `title` EN/TH, `brand`, `duration`, `thumb` และ `video` (MP4 H.264/AAC) คลิปแนวตั้งใช้ `portrait:true` โหลดคลิปเมื่อกดการ์ดผ่าน `openFilm()` และหยุดเล่นเมื่อปิด `#filmView` |
| `LOGO`, `TOOLS` | path SVG และสีแบรนด์ของโลโก้เครื่องมือ / การจัดกลุ่ม |
| `AWARD`, `CTG`, `CERT` | เกียรตินิยม/รางวัล, ป้ายประเภท, ใบรับรองและหลักสูตร; `CERT[].img` / `AWARD[i][2]` = รูปใน `assets/certs/` เปิดใน `dialog#certView` (รูปต้องปิดรหัสนักศึกษา/เกรดก่อน) |
| `MOTTO` | ข้อความใน marquee และ motto |
| `TOCS` | รายการสารบัญด้านข้าง: `[id ของ section, key ข้อความใน T]` |
| ฟังก์ชันหลัก | `render()`, `setLang()`, `showProjects()`, `openCase()`, `buildWorks()`, `storyScroll()`, `tocUpd()` (สารบัญ), `fitRoute()` (ตำแหน่งบนชื่อ), `showPose()` (ท่าและเฟรมเดิน), `poseMe()`, `jumpHere()`, `pull()`, `letGo()`, `updateAction()`, `greet()`, `frame()` (render loop) |

## Design system

| Token | ค่า | ใช้กับ |
|---|---|---|
| `--bg` | `#F6F6F4` | พื้นส่วนเนื้อหา (สว่าง) |
| `--ink` | `#0A0A0A` | ตัวอักษรหลัก / พื้นแถบมืด |
| `--mute` | `#4A4A4A` | ข้อความรองบนพื้นสว่าง (บนพื้นมืดใช้ `#BDBDBD`) |
| `--line` | `#DEDEDE` | เส้นแบ่ง 1px |
| `--card` | `#FFFFFF` | การ์ด |
| `--acc` | `#FF5C00` | Electric Orange: ปุ่ม จุดเน้น ขีดใต้หัวข้อ |
| `--acct` | `#C24600` | ส้มเข้มสำหรับข้อความเล็กบนพื้นสว่าง (contrast ≥ 4.5:1) |

- ฟอนต์เนื้อหา 17px / line-height 1.7, หัวข้อ Space Grotesk
- ปุ่มสูง ≥ 44px, focus ring ชัด, ไอคอนเป็น SVG (ไม่ใช้ emoji), รองรับ `prefers-reduced-motion` + ปุ่มลดการเคลื่อนไหว, ห้ามมี scroll แนวนอน
- ภาษา: EN เป็นค่าเริ่มต้น, ปุ่มสลับ EN/TH

### กฎด้านเนื้อหา (ห้ามฝ่าฝืน)

- **ห้ามแต่งตัวเลข KPI, ผลลัพธ์ หรือคำรับรอง (testimonial) ขึ้นเอง** ถ้ายังไม่มีข้อมูลจริงให้ใช้ placeholder (`.ph`) หรือสถานะ "Awaiting details"
- ไม่มี skill bar แบบเปอร์เซ็นต์
- ไม่แสดงป้ายสถานะโปรเจกต์ (Completed / In progress / Proposed / Status to confirm) บนหน้าเว็บแล้ว ตามที่เจ้าของสั่ง (T-054) ค่า `p.s` และ `ST` ยังเก็บไว้ในโค้ดเผื่อใช้ภายหลัง
- **ห้ามใส่เบอร์โทรศัพท์** ในเว็บ ใน repo หรือใน commit ใดๆ ข้อมูลติดต่อมีแค่อีเมล, LinkedIn และเมือง
- ส่วนที่เจ้าของสั่งเอาออกแล้ว อย่าใส่กลับ: หมวด Photography/Motion graphics/Social media content/AI creative/Experimental ใน Playground, Creative mode, ตัวเลข output + กราฟ, career path row, TMD 2024, before/after, testimonials, ฟอร์มติดต่อ, LINE/resume ในส่วน contact

## วิธีรัน

ไม่มี build step:

```bash
# เปิดไฟล์ตรงๆ
open index.html            # macOS
# หรือรันเซิร์ฟเวอร์ (แนะนำ เพื่อให้รูปใน assets/ โหลดถูก)
python3 -m http.server 8000   # แล้วเปิด http://localhost:8000
```

ต้องต่ออินเทอร์เน็ตเพื่อโหลด Three.js และฟอนต์จาก CDN
### Deploy

- เว็บ deploy อัตโนมัติด้วย GitHub Pages จาก branch `main` โฟลเดอร์ root ทุกครั้งที่ push (รอ 1–2 นาที)
- URL: https://sirapong-dotcom.github.io/portfolio/
- repo เป็น **public**: ห้าม commit ข้อมูลลับ, เบอร์โทร, ไฟล์ส่วนตัว หรือ API key
- `.nojekyll` ทำให้ GitHub เสิร์ฟไฟล์ตรงๆ ไม่ผ่าน Jekyll
- ใช้ path แบบ relative เสมอ (`assets/...` ไม่ใช่ `/assets/...`) เพราะเว็บอยู่ใต้ `/portfolio/`
- งานที่ยังไม่พร้อมขึ้นเว็บจริง ให้ทำใน branch `task/...` อย่าเพิ่ง merge เข้า `main`

### ไฟล์คำสั่งสำหรับ AI แต่ละเจ้า

ทุกไฟล์ชี้มาที่ `AGENTS.md` + README นี้ เพื่อให้ทุกเจ้าใช้กติกาเดียวกัน:
`AGENTS.md` (Codex/ChatGPT, Cursor และเครื่องมือส่วนใหญ่) · `CLAUDE.md` (Claude Code) · `GEMINI.md` (Gemini CLI) · `.github/copilot-instructions.md` (GitHub Copilot) · `.cursorrules` (Cursor รุ่นเก่า)
ถ้าแก้กติกา ให้แก้ที่ README/`AGENTS.md` ที่เดียว

### ตรวจประสิทธิภาพเมื่อเพิ่มรูป

- ใช้ WebP สำหรับรูปที่แสดงบนเว็บ โลโก้และภาพย่อใช้ `loading="lazy"` กับ `decoding="async"` ระบุ `thumb` ใน `PJ` คู่กับ `img` เพื่อให้รูปเต็มโหลดเฉพาะตอนเปิดรายละเอียด หากมีแค่ `img` หน้าเว็บจะใช้ไฟล์เดียวทั้งสองขนาด
- เปิดหน้าแรกที่ด้านบนใน Chrome โดยปิดแคช ตรวจแท็บ Network ว่ารูปใน `assets/` ที่โหลดทันทีคือ `sirapong-auu.webp` ตามด้วยภาพท่าทาง `auu-*.webp` 6 ไฟล์เมื่อเปิดการเคลื่อนไหว แล้วเลื่อนถึง Brands และ Work เพื่อดูรูปย่อ ลองชี้เมาส์และเปิดโปรเจกต์เพื่อตรวจจังหวะโหลดปกเต็ม
- รัน Lighthouse ผ่านเซิร์ฟเวอร์ HTTP ด้วยโหมด Mobile และ Desktop อย่างละ 3 รอบ ใช้ค่ามัธยฐาน Performance เทียบเป้าหมาย 85/100 และระบุสภาพแวดล้อมที่ใช้วัด

---

## 🤖 กติกาสำหรับ AI agent (อ่านก่อนเริ่มงาน)

repo นี้อาจมี agent หลายตัว (Claude, ChatGPT, Cursor, Codex ฯลฯ) ทำงานพร้อมกัน กติกานี้มีไว้กันงานทับกัน

### 0. ถ้ามี PR ค้าง ให้รีวิวแล้ว merge ได้เลย (เจ้าของอนุญาตไว้แล้ว)

ก่อนเริ่มงานใหม่ ให้ดู Pull requests ที่เปิดค้างใน repo ก่อน แล้วจัดการทีละอัน:
1. รีวิว: อ่าน diff, เช็กว่าทำตามกฎในไฟล์นี้ (ไม่แต่งตัวเลข, ไม่มีเบอร์โทร, แก้ทั้ง EN/TH, path แบบ relative) และเปิดหน้าเว็บแล้วไม่มี error ใน console
2. ถ้าผ่าน → **merge เข้า `main` ได้เลย ไม่ต้องรอเจ้าของ** (แนะนำ squash merge) แล้วลบ branch
3. ถ้ามีปัญหาเล็กน้อย → แก้ใน branch นั้นแล้ว merge, ถ้ามีปัญหาใหญ่หรือ conflict ที่ตัดสินใจไม่ได้ → คอมเมนต์ใน PR ว่าติดอะไร แล้วข้ามไป
4. หลัง merge: ตรวจว่า PR นั้นเพิ่ม `CHANGELOG.md` และย้ายงานใน `TASKS.md` ไป Done แล้ว ถ้ายังให้เพิ่มให้ครบ
5. merge เข้า `main` = เว็บจริงอัปเดตทันที ควรเปิด https://sirapong-dotcom.github.io/portfolio/ เช็กหลัง deploy

### 1. ก่อนเริ่มงาน

1. `git pull` ให้เป็นล่าสุด
2. อ่าน `README.md` (ไฟล์นี้), `TASKS.md` และ 3 รายการบนสุดของ `CHANGELOG.md`
3. ดูใน `TASKS.md` ส่วน **In progress** ว่ามีใครจองงานที่แตะ **section หรือไฟล์เดียวกัน** อยู่หรือไม่
   - ถ้ามีและวันที่จองยังไม่เกิน 24 ชั่วโมง → **ห้ามแตะ** ส่วนนั้น เลือกงานอื่น
   - ถ้าเกิน 24 ชั่วโมงและไม่มี commit ใหม่ใน branch นั้น → ถือว่าหมดอายุ จองต่อได้ แต่ให้เขียนหมายเหตุไว้

### 2. จองงาน (claim) ก่อนลงมือ

- ย้ายงานจาก **Backlog** ไป **In progress** ใน `TASKS.md` แล้วกรอก: `เจ้าของ (ชื่อ agent/คน)`, `branch`, `วันที่เวลา (Asia/Bangkok)`, `section/ไฟล์ที่จะแตะ`
- ถ้างานยังไม่มีใน Backlog ให้เพิ่มเองโดยใช้ ID ถัดไป (`T-xxx`)
- commit การจองนี้แยกไว้ก่อน แล้ว push ทันที: `chore(tasks): claim T-012`
  เพื่อให้ agent อื่นเห็นว่าจองแล้ว

### 3. ระหว่างทำ

- **1 งาน = 1 branch** ตั้งชื่อ `task/T-012-short-name` แตกจาก `main`
- แก้เฉพาะ section/ไฟล์ที่จองไว้ ถ้าจำเป็นต้องแตะส่วนอื่น ให้เพิ่มลงในช่อง "แตะ" ของงานใน `TASKS.md` ก่อน
- `index.html` เป็นไฟล์ใหญ่ไฟล์เดียว ให้แก้แบบเจาะจุด (อย่า reformat ทั้งไฟล์ อย่าเปลี่ยน indentation ส่วนที่ไม่เกี่ยว) เพื่อลด merge conflict
- แก้ข้อความ UI ต้องแก้ทั้ง `T.en` และ `T.th`
- ตรวจก่อน commit: เปิดหน้าเว็บ ไม่มี error ใน console, สลับ EN/TH ได้, ปุ่มลดการเคลื่อนไหวยังทำงาน, มือถือ (กว้าง 375px) ไม่มี scroll แนวนอน

### 4. เมื่อทำเสร็จ (ทุกครั้งที่แก้ไข — ห้ามข้าม)

1. เพิ่มรายการบนสุดของ `CHANGELOG.md` ตามรูปแบบในไฟล์ (วันที่, งาน, ผู้ทำ, สิ่งที่เปลี่ยน, section ที่แตะ)
2. ใน `TASKS.md` ย้ายงานจาก **In progress** ไป **Done** พร้อมวันที่และลิงก์ PR/commit
3. ถ้าการแก้ทำให้ข้อมูลใน README ไม่ตรง (section ใหม่, ค่าคงที่ใหม่, สี, ไลบรารี, กฎใหม่จากเจ้าของ) **อัปเดต README ด้วย**
4. ถ้าเปลี่ยนเนื้อหา/ดีไซน์ ให้อัปเดต `docs/spec.md` ให้ตรง
5. เปิด PR เข้า `main` แล้ว merge ได้เลยถ้ารีวิวผ่านตามข้อ 0 (เจ้าของอนุญาตแล้ว) ใส่ ID งานในชื่อ PR: `T-012: เพิ่มรูปโปรไฟล์จริง`

### 5. รูปแบบ commit

```
<type>(<section>): <สรุปสั้น>  [T-012]
```
`type` = `feat` / `fix` / `style` / `content` / `docs` / `chore` · `section` = id ใน `index.html` เช่น `hero`, `work`, `tools`

### 6. ถ้าเจอ conflict หรือไม่แน่ใจ

- อย่าเขียนทับงานของคนอื่น ให้ rebase บน `main` แล้วแก้ conflict โดยเก็บของทั้งสองฝั่ง
- ถ้าต้องตัดสินใจเรื่องเนื้อหา/ดีไซน์ที่เปลี่ยนเป้าหมายของเจ้าของ ให้ถามเจ้าของก่อน และจดคำถามไว้ในช่อง "รอเจ้าของ" ใน `TASKS.md`

---

## ข้อมูลที่ยังรอจากเจ้าของ

รายการล่าสุดอยู่ใน `TASKS.md` ส่วน **Waiting on owner**
