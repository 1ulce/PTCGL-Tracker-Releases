[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

เครื่องมือที่บันทึกบันทึกการต่อสู้ที่แสดงหลังการแข่งขันใน Pokémon Trading Card Game Live (PTCGL) โดยอัตโนมัติ พร้อมแดชบอร์ดในตัวสำหรับติดตามสถิติแพ้/ชนะและเด็คของคุณ

## มีอะไรใหม่ใน 3.0.0

- 🌍 **ใช้งานได้ทุกภาษา** — เดิมทีรองรับเฉพาะภาษาอังกฤษ แต่ตอนนี้ tracker ใช้งานได้ทุกภาษาที่ PTCGL รองรับ (English, Español, Français, Deutsch, Italiano, Português) และ PTCGL Replayer ก็วิเคราะห์บันทึกได้ทุกภาษาแล้วเช่นกัน คุณไม่จำเป็นต้องเปลี่ยนเกมเป็นภาษาอังกฤษอีกต่อไป
- 📊 **แดชบอร์ดใหม่** — หน้าต่างเฉพาะสำหรับดูสถิติแพ้/ชนะในเครื่อง เข้าสู่ระบบบัญชี PTCGTools ของคุณ และเอ็กซ์พอร์ตเด็คด้วยคลิกเดียว
- 🍎 **บิลด์ macOS แบบเนทีฟ** — บิลด์ที่เซ็นรหัสแยกกันสำหรับ Mac ที่ใช้ Apple Silicon และ Intel

## ดาวน์โหลด

[ดาวน์โหลดเวอร์ชันล่าสุด](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest)

| OS | ไฟล์ |
|---|---|
| Windows | `PTCGL Tracker.exe` |
| macOS (Apple Silicon) | `PTCGL.Tracker.app.zip` |
| macOS (Intel) | `PTCGL.Tracker.app.x86_64.zip` |

> ไม่แน่ใจว่า Mac ของคุณเป็นรุ่นไหน? คลิกเมนู Apple → "About This Mac" หากขึ้นว่า "Apple M1/M2/M3…" แสดงว่าเป็น Apple Silicon ส่วน "Intel" แสดงว่าเป็น Intel

## วิธีการติดตั้ง

### Windows

1. ดาวน์โหลด `PTCGL Tracker.exe`
2. วางในโฟลเดอร์ใดก็ได้และเรียกใช้
3. การติดตั้งเสร็จสมบูรณ์เมื่อไอคอนปรากฏในถาดระบบ

### macOS

1. ดาวน์โหลดไฟล์ zip ที่ตรงกับ Mac ของคุณ (Apple Silicon หรือ Intel)
2. แตกไฟล์และย้าย `PTCGL Tracker.app` ไปยังโฟลเดอร์ Applications
3. เมื่อเปิดครั้งแรก ให้คลิกขวา → "Open" เพื่อเรียกใช้

## ⚠️ การตั้งค่า PTCGL (สำคัญ)

เพื่อให้การจับบันทึกการต่อสู้ทำงานได้อย่างถูกต้อง กรุณากำหนดค่าต่อไปนี้ใน PTCGL

![การตั้งค่า PTCGL](ptcgl-settings.png)

### 1. เปิดใช้งานโหมดหน้าต่าง
`VIDEO OPTIONS` → **เลือก "WINDOWED"**

จำเป็นสำหรับให้ tracker เข้าถึงไฟล์บันทึกได้

### 2. แสดง ID การ์ด
`BATTLE LOG SETTINGS` → **ยกเลิกการเลือก "HIDE CARD IDS FROM EXPORT"**

หากไม่มี ID การ์ด รูปภาพการ์ดจะไม่แสดงในบันทึก

> 💡 **ภาษา:** ตั้งแต่เวอร์ชัน 3.0.0 เป็นต้นไป คุณสามารถเล่นด้วยภาษาใดก็ได้ที่ PTCGL รองรับ ไม่จำเป็นต้องตั้งค่าเป็นภาษาอังกฤษอีกต่อไป

## วิธีการใช้งาน

1. เปิด PTCGL Tracker (ทำงานในถาดระบบ)
2. จบการต่อสู้ใน PTCGL
3. ปุ่ม "BATTLE LOG" บนหน้าจอผลลัพธ์จะถูกคลิกโดยอัตโนมัติ
4. บันทึกการต่อสู้จะถูกบันทึกอัตโนมัติใน `~/PTCGLLogs/`

## แดชบอร์ด

เปิดแดชบอร์ดจากเมนูถาดระบบเพื่อ:

- 📊 ติดตามสถิติแพ้/ชนะในเครื่องของคุณ
- 🔑 เข้าสู่ระบบบัญชี PTCGTools ของคุณ
- 📤 เอ็กซ์พอร์ตเด็คของคุณด้วยคลิกเดียว

## อัปโหลดไปยังคลาวด์
สร้างบัญชีที่ PTCGTools และเข้าสู่ระบบเพื่อจัดการบันทึกการต่อสู้และเด็คของคุณบน[เว็บไซต์ PTCGL Replayer](https://replay.ptcgtools.com)

## อัปเดตอัตโนมัติ

เมื่อมีการเผยแพร่เวอร์ชันใหม่ การแจ้งเตือนจะปรากฏขึ้นเมื่อเปิดแอป
คุณสามารถอัปเดตได้อย่างง่ายดายจากเมนูถาดระบบ

## ภาษาที่รองรับ

🇯🇵 日本語 | 🇺🇸 English | 🇨🇳 简体中文 | 🇫🇷 Français | 🇩🇪 Deutsch | 🇮🇩 Bahasa Indonesia | 🇮🇹 Italiano | 🇰🇷 한국어 | 🇧🇷 Português | 🇪🇸 Español | 🇹🇭 ภาษาไทย

## ความต้องการของระบบ

- Windows 10/11
- macOS 12+

## ลิขสิทธิ์

MIT License

## รายงานปัญหา

โปรดรายงานจุดบกพร่องและคำขอผ่าน [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues)
