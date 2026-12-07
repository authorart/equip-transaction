# Login fix — LINE sign-in slow / stuck / needs close-and-reopen

สำเนาไฟล์เดิมอยู่ที่ `backup/20261207-login-fix-before/` (admin.html, dashboard.html, ui.js)

## สาเหตุ (พบจากโค้ด)
1. `liff.init()` ไม่มี retry — หลัง login กลับมา URL ยังมี `code`/`state` เก่า (รีโหลด/กดย้อนกลับ) → init error → หน้า error ต้องปิดหน้าต่างแล้วเปิดใหม่
2. `liff.login()` ไม่ระบุ `redirectUri`
3. ไม่มี timeout ที่ไหนเลย (init, fetch) → Apps Script cold start หรือเครือข่ายช้า = หมุนค้าง
4. admin: `checkAuth` เรียกครั้งเดียว ไม่ retry และ `resp.json()` พังเมื่อ Apps Script ตอบ HTML
5. dashboard: ต้องรอ init → โปรไฟล์ → checkAuth ครบก่อนเห็นหน้าใดๆ
6. admin `?view=` หายเมื่อเปิดผ่าน `liff.line.me/...` (พารามิเตอร์ไปอยู่ใน `liff.state`)

## สิ่งที่แก้
- `ui.js`: เพิ่ม `LineAuth` (init พร้อม timeout 15 วิ + ล้าง code/state แล้วลองใหม่ 1 ครั้ง, login กลับหน้าเดิม, อ่าน userId จาก ID token ก่อน, fetch พร้อม timeout/retry, warm-up Apps Script ขนานกับ init, จำสิทธิ์ล่าสุด 12 ชม. ไว้วาดหน้าเร็ว)
- `admin.html`: ใช้ LineAuth; error ทางเทคนิคมีปุ่ม "ลองใหม่" (โหลดด้วย URL สะอาด); อ่าน `?view=` จาก `liff.state` ได้
- `dashboard.html`: แสดงข้อมูลสาธารณะทันที แล้วยืนยันสิทธิ์เบื้องหลัง; `post()` มี timeout 30 วิ; deep link `#admin` ฯลฯ เปิดต่อเมื่อยืนยันสิทธิ์เสร็จ
- สิทธิ์ที่แคชใช้วาด UI เท่านั้น — server ตรวจสิทธิ์ซ้ำทุกคำสั่ง

## ต้องยืนยัน (ตั้งค่าใน LINE Developers Console)
- Endpoint URL ของ LIFF `2009365358-i1GNhWzs` ต้องเป็น `.../admin.html` และ `2009365358-XIHw2A0N` เป็น `.../dashboard.html` (redirectUri ต้องขึ้นต้นด้วย endpoint ที่ลงทะเบียน)
- เปิด scope `openid` เพื่อให้อ่าน userId จาก ID token ได้ (ถ้าไม่เปิดจะ fallback ไป getProfile)

## ยังไม่ได้แก้ (พบระหว่างตรวจ — ต้องแก้ฝั่ง Apps Script)
- `checkAuth` เชื่อ `userId` ที่ client ส่งมา ใครก็ปลอมได้ — ควรส่ง ID token แล้วตรวจที่ server (ดูแนวทางใน broncho-booking)
- `central.html` เรียก `getCentralPipeline` โดยไม่ระบุตัวตน
- เร่งความเร็วเพิ่ม: แคช `getUserAuth` ด้วย `CacheService` (ต้อง `clasp push` + deploy version ใหม่)

## ยังไม่ได้ทดสอบ
ทดสอบในเบราว์เซอร์/ใน LINE จริงไม่ได้ในรอบนี้ — ตรวจแล้วเฉพาะ syntax (`node --check`)
