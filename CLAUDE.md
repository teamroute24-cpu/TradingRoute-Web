# CLAUDE.md: คู่มือส่งต่องานเว็บ TradingRoute (สำหรับ Claude)

ไฟล์นี้คือบริบททั้งหมดของโปรเจกต์ อ่านให้จบก่อนเริ่มงาน ไม่ต้องถามข้อมูลย้อนหลังจากเจ้าของ
เจ้าของเป็นคนไทย ให้ตอบเป็นภาษาไทย สั้น ชัด ไม่ใช้ศัพท์เทคนิคเกินจำเป็น

---

## 1. โปรเจกต์คืออะไร

- เว็บหน้าเดียวของแบรนด์ **TradingRoute** คอมมูนิตี้เทรด Forex/ทองคำ (XAU/USD) สำหรับคนไทย
- คนเข้าเว็บโดยกดลิงก์จาก LINE / TikTok / YouTube
- **เว็บเป็น static ล้วน**: ไม่มีเซิร์ฟเวอร์ ไม่มีฐานข้อมูลแยก ข้อมูลทั้งหมดเป็นไฟล์ JSON/JS ใน repo นี้
- โฮสต์ฟรีบน **GitHub Pages** (deploy from branch `main`, root) และใช้ **GitHub Actions** ทำงานอัตโนมัติ
- สโลแกน: "Your Route to Smarter Trading"

### ลิงก์จริงของแบรนด์ (อยู่ใน content.js แล้ว)
- LINE OA: Route.Support https://lin.ee/PU1pnU2
- YouTube: https://youtube.com/@TradingRoute-TH
- TikTok: https://tiktok.com/@tradingroute

---

## 2. งานแรกเมื่อย้ายมาบัญชีใหม่ (ทำครั้งเดียว)

ค่าที่ต้องได้จากเจ้าของก่อน (ถามครั้งเดียวรวมกัน):
- `NEW_GITHUB_USER`: ชื่อบัญชี GitHub ใหม่
- `teamroute24@gmail.com`: อีเมลที่ใช้ commit
- `NEW_GTM_ID`: รหัส Google Tag Manager ใหม่ (รูปแบบ `GTM-XXXXXXX`) ถ้ายังไม่มี ให้คงรหัสเดิมไว้ก่อนและเตือนว่ายังนับสถิติเข้าบัญชีเดิม

สิ่งที่ต้องแก้ในโค้ด:
1. `index.html`: แทน `GTM-5XVS3HP2` ทั้ง 2 จุด (ใน `<head>` และ `<noscript>`) ด้วย `NEW_GTM_ID`
2. `scripts/fetch-ryt9.mjs`: ใน User-Agent แทน `4armflow.github.io/TradingRoute` ด้วย `teamroute24-cpu.github.io/TradingRoute-Web`
3. `docs/DAILY-ROUTINE-PROMPT.md`: แทน placeholder ทั้งหมด แล้วใช้ข้อความนั้นสร้าง Scheduled task

ขั้นตอนที่**เจ้าของต้องกดเอง** (Claude ทำแทนไม่ได้ ให้บอกทีละขั้น):
1. สร้าง repo ชื่อ `TradingRoute` (public) ในบัญชี GitHub ใหม่ (ถ้ามีเครื่องมือ `offer_new_repository` ให้ใช้เพื่อเปิดฟอร์มให้เจ้าของกดสร้าง)
2. ติดตั้ง **Claude GitHub App** ให้เข้าถึง repo นั้น (เพื่อให้ Claude push ได้)
3. หลังโค้ดขึ้นแล้ว: repo → Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save
4. repo → Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save
5. repo → แท็บ Actions → ถ้ามีปุ่ม "I understand my workflows, go ahead and enable them" ให้กด
6. ถ้าจะนับสถิติแยก: สร้าง GA4 property + GTM container ใหม่ใน Google บัญชีใหม่ (ใน GTM ใส่ tag "Google tag" ด้วย Measurement ID ของ GA4 แล้ว Publish)

แล้ว Claude ทำ:
- `git init` → commit (ใช้ `-c user.name="<ชื่อ>" -c user.email="teamroute24@gmail.com"`) → `git remote add origin https://github.com/teamroute24-cpu/TradingRoute-Web.git` → `git push -u origin main`
- สั่ง `gh workflow run fetch-news.yml -R teamroute24-cpu/TradingRoute-Web --ref main` และ `build-promos.yml` เพื่อสร้างข้อมูลรอบแรก
- ตรวจเว็บที่ `https://teamroute24-cpu.github.io/TradingRoute-Web/`
- สร้าง Scheduled task ประจำเช้า (ข้อ 6) ให้ผูกกับ session ที่ push ได้ (session ที่มี repo นี้อยู่ใน sources)
- เตือนเจ้าของว่า **ลิงก์เว็บเปลี่ยนแล้ว** ต้องไปเปลี่ยนลิงก์ใน LINE / TikTok / YouTube bio

---

## 3. โครงสร้างไฟล์

| ไฟล์ | หน้าที่ | ใครแก้ |
|---|---|---|
| `index.html` | หน้าเว็บทั้งหมด (CSS + JS ในไฟล์เดียว) | dev |
| `content.js` | `window.SITE`: ชื่อ สโลแกน โลโก้ ลิงก์ติดต่อ รีวิว คำเตือน | เจ้าของ/dev |
| `brief.js` | `window.BRIEF`: "ข่าวที่ต้องจับตาวันนี้" | Claude ทุกเช้า |
| `data/news.json` | "สรุปข่าวตลาด" | Claude ทุกเช้า |
| `data/live-news.json` | หัวข่าว ryt9 | Actions ทุก 15 นาที |
| `data/promos.json`, `data/promo-img/` | โปรโมชั่นที่ประมวลผลแล้ว | Actions |
| `promos/` | เจ้าของอัปโหลดรูปโปร + .txt ที่นี่ (วิธีอยู่ใน `promos/README.md`) | เจ้าของ |
| `images/profile.jpg` | โลโก้กลม (รูปโปรไฟล์ 320px) | |
| `images/logo.svg` | favicon | |
| `images/reviews/` | รูปรีวิวตัวอย่าง (ยังปิดอยู่) | |
| `scripts/fetch-ryt9.mjs` | ดึง RSS ryt9 + กรองข่าว | dev |
| `scripts/test-filter.mjs` | ทดสอบตัวกรอง 36 กรณี (ต้องผ่านทั้งหมด) | dev |
| `scripts/build-promos.mjs` | ย่อรูปโปรเป็น WebP 1200px (sharp@0.33.5), อ่าน .txt, ซ่อนโปรหมดเขต | dev |
| `.github/workflows/fetch-news.yml` | cron `*/15` + workflow_dispatch: test filter → fetch → commit live-news.json | |
| `.github/workflows/build-promos.yml` | on push `promos/**`, cron `5 17 * * *` (00:05 ไทย), workflow_dispatch | |
| `.nojekyll` | ให้ Pages เสิร์ฟไฟล์ตรงๆ | |

---

## 4. หน้าเว็บ (index.html)

- **ธีมสว่าง** tokens: `--bg #F3F5FA`, `--surface #FFF`, `--raise #EEF2FA`, `--fg #0E1A33`, `--muted #56637E`, `--line #D7DEEC`, `--gold #A7801F`, `--high #C93A32`, `--med #C26A12`
- ฟอนต์: Prompt, IBM Plex Sans Thai, IBM Plex Mono (Google Fonts)
- ลำดับส่วน:
  1. hero: โลโก้กลม 88px ขอบทอง + ชื่อ + สโลแกน
  2. ปุ่มลิงก์ (LINE สีทองเด่นสุด)
  3. `#promo`: carousel โปรโมชั่น (กว้างสูงสุด 400px, รูป 1:1, เลื่อนเองทุก 5 วินาที, ซ่อนเองถ้าไม่มีโปร)
  4. `#gold`: ราคาทองสด TradingView single-quote `OANDA:XAUUSD`
  5. `#news`: "สรุปข่าวตลาด" จาก `data/news.json` (ชิปหมวด, ถ้าข้อมูลเก่าแสดง "ข่าวล่าสุดจากวันที่ …", ไม่มีข้อมูลแสดง "ยังไม่มีข่าวอัปเดต")
  6. `#brief`: "ข่าวที่ต้องจับตาวันนี้" จาก `brief.js`
  7. `#live`: "ข่าวทองคำและตลาดล่าสุด" จาก `data/live-news.json` (แต่ละข่าวกดขยายเห็นเนื้อสรุป + "ที่มา: … · อ่านฉบับเต็ม ↗", ฟิลเตอร์ ทั้งหมด/ทองคำ/เศรษฐกิจ/ภูมิรัฐศาสตร์, รีเฟรชทุก 5 นาที)
  8. `#calendar`: ปฏิทินเศรษฐกิจ TradingView (th_TH, light, importance 0,1)
  9. `#review`: รีวิว (ซ่อนอยู่เพราะ `reviews: []`)
- หน้าย่อยใช้ hash: `#reviews`, `#promos`, `#promo-N`
- โหลดไฟล์ข้อมูลแบบกัน cache (`?v=Date.now()`, `fetch` แบบ `cache:"no-store"`)
- แสดงผลด้วย `textContent` และรับเฉพาะลิงก์ `https://` (กัน XSS)
- **GTM + Consent Mode v2**: ค่าเริ่มต้น denied, มีแบนเนอร์คุกกี้ (PDPA) ด้านล่าง เก็บค่าที่ localStorage key `tr-consent`
- ปุ่ม CTA ในโปรขึ้นเฉพาะเมื่อ .txt มี `ปุ่ม:` หรือ `ลิงก์:` (ถ้าไม่มีลิงก์ จะพาไป LINE)

---

## 5. ตัวดึงข่าว ryt9 (scripts/fetch-ryt9.mjs)

- แหล่ง: RSS `https://www.ryt9.com/news/rss.xml` (ใช้ได้ฟรี ไม่ต้องมีบัญชี) ให้เครดิตแหล่งข่าวทุกครั้ง ไม่ลอกบทความเต็ม (เก็บแค่ excerpt ≤280 ตัวอักษร)
- เก็บเฉพาะหมวด world และ economy
- `classify(title, category)` ติดแท็ก: gold, fed, central, dollar, economy (ต้องเป็นเศรษฐกิจใหญ่), oil, tariff, geo, uspol
- DROP: ทองแดง, โปรโมชั่น/แจกทอง/รางวัล/Gold Medal/เหรียญทอง, ข่าวหุ้น, ข่าวในประเทศไทย (เงินบาท, กนง., ดีเซล, สนค., ค่ากลางหยวน) ข่าวที่มีคำว่า "ไทย" ทิ้ง ยกเว้นแท็ก gold
- กรองข่าวเก่าซ้ำทุกรอบ เก็บ 3 วัน สูงสุด 60 ข่าว
- แก้ตัวกรองแล้วต้องเพิ่มเคสใน `scripts/test-filter.mjs` และรัน `node scripts/test-filter.mjs` ให้ผ่านทั้งหมด
- รันในเครื่อง Claude cloud: ต้องให้ environment อนุญาต host `www.ryt9.com` และ `ryt9.com` และรันด้วย `NODE_USE_ENV_PROXY=1 NODE_EXTRA_CA_CERTS=/root/.ccr/ca-bundle.crt node scripts/fetch-ryt9.mjs`

---

## 6. งานประจำเช้า (สำคัญที่สุด)

- Scheduled task: **จันทร์–ศุกร์ 07:13 น. เวลาไทย** (`CRON_TZ=Asia/Bangkok 13 7 * * 1-5`)
- เจ้าของสั่งให้**ขึ้นเว็บอัตโนมัติ ไม่ต้องรอคนตรวจ**
- ข้อความคำสั่งเต็มอยู่ใน `docs/DAILY-ROUTINE-PROMPT.md`
- ต้องผูก task กับ session ที่ push repo ได้ (เคยมีปัญหา: task แบบสร้าง session ใหม่ทุกครั้ง push ไม่ได้ เพราะ repo ไม่อยู่ใน sources)

### เพิ่มเติมจากคำสั่ง (ทำทุกรอบ)
- ก่อนเขียน: `gh workflow run fetch-news.yml -R teamroute24-cpu/TradingRoute-Web --ref main` เพราะ cron ของ GitHub รันไม่สม่ำเสมอ (บางวันแค่ 1–4 รอบ)
- อ่านหัวข่าวล่าสุดใน `data/live-news.json` ใช้เป็นแหล่งข่าวได้ (ลิงก์ ryt9 จริง)
- ถ้า push ถูกปฏิเสธ (fetch first) ให้ `git pull --rebase origin main` แล้ว push ใหม่ (เพราะ Actions commit live-news.json ชนกัน)
- เวลาสหรัฐฯ → ไทย: ช่วงเวลามาตรฐาน (พ.ย.–มี.ค.) ET+12 ชม. (08:30 ET = 20:30 น.), ช่วง Daylight (มี.ค.–พ.ย.) ET+11 ชม. (08:30 ET = 19:30 น.) ยุโรป GMT+7 (ฤดูหนาว)
- ถ้าแหล่งข่าวให้ตัวเลขต่างกัน ให้ใส่เป็นช่วง หรือไม่ใส่ และบอกเจ้าของในข้อความตอบ
- ถ้าเขียนผิดเมื่อวาน ให้แก้ในฉบับวันนี้และแจ้งเจ้าของ

### กติกาเนื้อหา (ห้ามละเมิด)
- ข้อเท็จจริงจากข่าวเท่านั้น ห้ามแต่งตัวเลข ไม่แน่ใจ = ไม่ใส่
- **ห้ามแนะนำซื้อ/ขาย/TP/SL ห้ามทำนายราคา** อธิบายกลไกแบบ "ถ้า… มักจะ…" ได้
- เขียนภาษาไทยด้วยคำของตัวเอง ห้ามลอกประโยค
- ข่าวที่ยังไม่ยืนยัน ต้องเขียนว่า "ยังไม่มีการยืนยันอิสระ"
- url ต้องมาจากผลค้นหาจริง ห้ามเดา

---

## 7. โปรโมชั่น (เจ้าของทำเองได้)

- อัปโหลดรูปเข้า `promos/` บน GitHub → Actions ประมวลผล → ขึ้นเว็บใน 2–3 นาที
- ไฟล์ .txt ชื่อเดียวกับรูป ใส่ได้: `หัวข้อ:`, `หมดเขต:` (dd/mm/พ.ศ. หรือ YYYY-MM-DD), `ปุ่ม:`, `ลิงก์:`, `รายละเอียด:` (บรรทัดต่อไปเป็นเนื้อหา) บรรทัดขึ้นต้น `#` = คอมเมนต์
- หมดเขตแล้วซ่อนเอง (เช็กทุกวัน 00:05 น.) ไม่มีโปรเลย = แถบโปรซ่อนเอง
- โปร HFM 2 อันที่ติดมาในแพ็กนี้หมดเขตแล้ว (16/11/2569 และ 27/11/2569) ลบได้

---

## 8. ปัญหาที่เคยเจอ + วิธีแก้

| ปัญหา | วิธีแก้ |
|---|---|
| push 403 | ยังไม่ได้ติดตั้ง Claude GitHub App บน repo |
| เปิด Pages ผ่าน API ไม่ได้ | ให้เจ้าของกดเปิดเองใน Settings → Pages |
| Actions commit ไม่ได้ | Settings → Actions → Workflow permissions → Read and write |
| เว็บยังโชว์ข้อมูลเก่า | cache เบราว์เซอร์ / Pages ใช้เวลา 1–2 นาที (โค้ดกัน cache ไว้แล้ว) |
| ฟีด ryt9 ไม่อัปเดตทุก 15 นาที | cron GitHub ไม่แม่น ทางแก้ถาวร: ตั้ง cron-job.org ยิง POST `https://api.github.com/repos/teamroute24-cpu/TradingRoute-Web/actions/workflows/fetch-news.yml/dispatches` body `{"ref":"main"}` ทุก 15 นาที ด้วย fine-grained token (Actions: read/write เฉพาะ repo นี้) **เจ้าของใส่ token เองในเว็บนั้น ห้ามวาง token ในแชท** |
| ข่าวขยะหลุดเข้าฟีด | เพิ่มคำใน DROP + เพิ่มเทสต์ |
| กากบาทแดงใน Actions "pages build" | ส่วนใหญ่เป็น deploy ที่ถูกยกเลิกเพราะมี commit ใหม่ตามมา ไม่เป็นไร |
