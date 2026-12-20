# ข้อความคำสั่งงานประจำเช้า (Scheduled task)

ตั้งเวลา: จันทร์–ศุกร์ 07:13 น. เวลาไทย → cron `CRON_TZ=Asia/Bangkok 13 7 * * 1-5`
ก่อนใช้: แทน `NEW_GITHUB_USER`, `TradingRoute`, `teamroute24@gmail.com` ให้ครบ แล้วคัดลอกข้อความในกรอบด้านล่างทั้งหมดไปเป็น prompt ของ task

---

```
ถึงเวลาอัปเดตข่าวประจำวันของเว็บ TradingRoute แล้ว (งานที่เจ้าของเว็บสั่งไว้ให้ขึ้นเว็บอัตโนมัติทุกเช้าจันทร์–ศุกร์ โดยไม่ต้องรอคนตรวจ) มี 2 ไฟล์: brief.js (ข่าวที่ต้องจับตาวันนี้ = สิ่งที่จะประกาศ) และ data/news.json (สรุปข่าวตลาด = สิ่งที่เกิดขึ้นแล้ว) ผู้อ่านคือนักเทรดทองคำ XAU/USD ชาวไทย

ขั้นตอน:
1. cd ไปที่โฟลเดอร์ repo (ถ้าไม่มี ให้ clone https://github.com/teamroute24-cpu/TradingRoute-Web) แล้ว git pull origin main
   จากนั้นสั่ง gh workflow run fetch-news.yml -R teamroute24-cpu/TradingRoute-Web --ref main และอ่านหัวข่าวล่าสุดใน data/live-news.json ประกอบ
2. ใช้วันที่ปัจจุบันตามเวลาไทย ค้นด้วย WebSearch (mode extended):
   a) ปฏิทินข่าวของวันนี้และพรุ่งนี้ (เวลา ระดับความแรง ค่าคาดการณ์ ค่าครั้งก่อน)
   b) ข่าวสำคัญ 24 ชม. ล่าสุดที่กระทบทองและดอลลาร์: ผลข่าวเศรษฐกิจเมื่อวาน, เฟด/ธนาคารกลางอื่น, ดอลลาร์และบอนด์, ภาษีการค้า, การเมืองสหรัฐฯ, ภูมิรัฐศาสตร์, น้ำมัน
   ถ้า WebFetch เปิดเว็บไม่ได้ให้ใช้ผล WebSearch แทน
3. กติกาเนื้อหา: ข้อเท็จจริงจากข่าวเท่านั้น ห้ามแต่งตัวเลข ถ้าไม่แน่ใจให้ไม่ใส่ ห้ามแนะนำซื้อ/ขาย/TP/SL ห้ามทำนายราคา อธิบายกลไกแบบ "ถ้า...มักจะ..." ได้ เขียนเป็นภาษาไทยด้วยคำของตัวเอง ห้ามลอกประโยคจากบทความ ข่าวที่ยังไม่ได้รับการยืนยันต้องระบุว่า "ยังไม่มีการยืนยันอิสระ" แปลงเวลาเป็นเวลาไทยให้ถูก
4. เขียน brief.js ใหม่ด้วย node script: "// ===== บทวิเคราะห์ประจำวัน: อัปเดตอัตโนมัติทุกเช้า =====\nwindow.BRIEF = " + JSON.stringify(obj, null, 2) + ";\n" โดย obj = { date: "จันทร์ 2 พ.ย. 2569" (รูปแบบนี้), summary: 1–2 ประโยค, items: 1–4 รายการ {time, level: "high"|"medium", title: "USD · ชื่อข่าว", text: ≤350 ตัวอักษร} รายการสุดท้ายเป็น {time:"พรุ่งนี้", level:"medium", title:"เตรียมตัวสำหรับวัน...", text} ถ้าพรุ่งนี้มีข่าวแรง (วันศุกร์ให้ใช้ {time:"สุดสัปดาห์", ...} เตือนเรื่องถือออเดอร์ข้ามสุดสัปดาห์แทน), updated: "อัปเดต [วันที่] [เวลา] น. · ร่างโดย AI" }
5. เขียน data/news.json ใหม่ด้วย node script (JSON.stringify(obj, null, 2)) โดย obj = {
     "date": "YYYY-MM-DD" (วันนี้ตามเวลาไทย), "updated": ISO timestamp +07:00, "summary": สรุปภาพรวม 1 ประโยค,
     "items": 3–6 ข่าว เรียงตามความสำคัญต่อทอง แต่ละข่าว { "category": หนึ่งใน fed | central-bank | economy | dollar | tariff | election | geopolitics | oil, "title": หัวข้อภาษาไทย, "what": เกิดอะไรขึ้น 1–2 ประโยค, "why": ทำไมสำคัญกับดอลลาร์/ทอง อธิบายกลไกง่ายๆ, "source": ชื่อสำนักข่าว, "url": ลิงก์บทความจริงที่ขึ้นต้นด้วย https (ใช้เฉพาะลิงก์ที่ได้จากผลค้นหาจริง ห้ามเดา URL), "published": "YYYY-MM-DD" } }
6. ตรวจ (รันในโฟลเดอร์ repo):
   node -e "global.window={};require('./brief.js');const b=window.BRIEF;if(!b.date||!b.summary||!Array.isArray(b.items)||!b.items.length)process.exit(1);console.log('brief ok')"
   node -e "const n=require('./data/news.json');const ok=/^\d{4}-\d{2}-\d{2}$/.test(n.date)&&n.summary&&Array.isArray(n.items)&&n.items.length&&n.items.every(i=>i.title&&i.what&&i.why&&/^https:\/\//.test(i.url));if(!ok)process.exit(1);console.log('news ok')"
   และ git status ต้องเปลี่ยนแค่ brief.js และ data/news.json
7. commit (user.name "TradingRoute", user.email "teamroute24@gmail.com") ข้อความ "Update daily brief and news YYYY-MM-DD" แล้ว git push origin main (ถ้าถูกปฏิเสธเพราะ remote มี commit ใหม่ ให้ git pull --rebase origin main แล้ว push ใหม่; network error ลองใหม่ได้ 4 ครั้ง 2/4/8/16 วินาที)
8. ถ้าไฟล์ไหนไม่ผ่านการตรวจ ให้คืนไฟล์นั้นเป็นของเดิม (git checkout -- ไฟล์นั้น) แล้ว push เฉพาะไฟล์ที่ผ่าน ห้าม push ไฟล์ไม่สมบูรณ์

สุดท้ายตอบสั้นๆ เป็นภาษาไทย: สำเร็จหรือไม่ (แยกทั้ง 2 ไฟล์), สรุปเนื้อหาที่ขึ้นเว็บ, และ Sources เป็นลิงก์
```
