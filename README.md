# POS ขายน้ำมันเครดิต — ชำนาญฤทธิ์เซอร์วิส

เว็บแอปขายน้ำมันเครดิตหน้าปั๊ม: ขายเครดิตตามทะเบียนรถ, บิลย้อนหลัง, สรุปยอดพร้อมส่วนลด, ตัดยอดตามช่วงวันที่, รายงาน Excel/PDF และประวัติการแก้ไข

- หน้าเว็บ: `index.html` (ไฟล์เดียว เปิดผ่าน GitHub Pages)
- การเชื่อมต่อ: `config.js` (URL และคีย์สาธารณะของ Supabase)
- ฐานข้อมูล: Supabase project `etgpbxtegtqtcwadalmb` (Singapore) — ต้องล็อกอิน และบัญชีต้องอยู่ในตาราง `members` จึงจะอ่าน/เขียนข้อมูลได้

## เพิ่มผู้ใช้
1. Supabase → Authentication → Users → Add user (ติ๊ก Auto Confirm)
2. เพิ่ม `user_id` ของบัญชีนั้นลงตาราง `public.members`
