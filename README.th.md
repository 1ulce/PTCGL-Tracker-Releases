[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Bahasa Indonesia](README.id.md) | [Italiano](README.it.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Español](README.es.md) | [ภาษาไทย](README.th.md)

# PTCGL Tracker

บันทึก เล่นซ้ำ และวิเคราะห์แมตช์ Pokémon TCG Live (PTCGL) ของคุณ ไม่ต้องทำอะไรเพิ่ม เพียงติดตั้ง Tracker แล้วเข้าสู่ระบบ บันทึกการต่อสู้ของทุกแมตช์จะถูกบันทึกและอัปโหลดให้อัตโนมัติ และดูย้อนหลังทีละเทิร์นได้ที่ PTCGL Replayer ใช้ได้ฟรีบน Windows และ macOS

## ดาวน์โหลด

| ระบบปฏิบัติการ | ดาวน์โหลด |
|---|---|
| Windows | **[Microsoft Store (แนะนำ)](https://apps.microsoft.com/detail/9NJ267DKPGZ0)** |
| Windows | [ดาวน์โหลดไฟล์ .exe](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.exe) (`PTCGL Tracker.exe`) |
| macOS | [Apple Silicon (M1 ขึ้นไป)](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.zip) (`PTCGL.Tracker.app.zip`) |
| macOS | [Mac รุ่น Intel](https://github.com/1ulce/PTCGL-Tracker-Releases/releases/latest/download/PTCGL.Tracker.app.x86_64.zip) (`PTCGL.Tracker.app.x86_64.zip`) |

> **Microsoft Store (แนะนำ)**: มีลายเซ็นของ Microsoft จึงแทบไม่ถูกโปรแกรมป้องกันไวรัสเตือน และได้รับอัปเดตอัตโนมัติ
>
> ไม่แน่ใจว่าเป็น Mac แบบไหน? ไปที่เมนู Apple → "เกี่ยวกับ Mac เครื่องนี้" ถ้าเป็น "Apple M1/M2/M3…" คือ Apple Silicon ถ้าเป็น "Intel" คือ Intel

เวอร์ชันเก่าและบันทึกการเปลี่ยนแปลงอยู่ที่ [Releases](https://github.com/1ulce/PTCGL-Tracker-Releases/releases)

## ⚠️ การตั้งค่า PTCGL ที่ต้องเปลี่ยน (มีเพียงข้อเดียว)

เพื่อให้วิเคราะห์รีเพลย์ได้ถูกต้อง โปรดตั้งค่าต่อไปนี้เป็น **OFF** ใน PTCGL เมื่อปิดแล้ว Tracker และ Replayer จะอ่านบันทึกการต่อสู้ของคุณได้

1. เปิดหน้าการตั้งค่าของ PTCGL (SETTINGS)
2. หาส่วน "BATTLE LOG SETTINGS"
3. **เอาติ๊ก "HIDE CARD IDS FROM EXPORT" ออก** (OFF)

![BATTLE LOG SETTINGS](ptcgl-battle-log-settings.png)

หากในล็อกไม่มีหมายเลขการ์ด รีเพลย์จะแสดงรูปการ์ดไม่ได้ และการอัปโหลดจะล้มเหลว

> หากล็อกไม่ถูกบันทึก ให้เปิด **WINDOWED** ใน `VIDEO OPTIONS` เล่น PTCGL ภาษาใดก็ได้ที่เกมรองรับ

## วิธีติดตั้ง

### Windows

1. **Microsoft Store**: เปิด[หน้าร้านค้า](https://apps.microsoft.com/detail/9NJ267DKPGZ0) แล้วกด "รับ"
2. **.exe**: ดาวน์โหลด `PTCGL Tracker.exe` วางไว้ในโฟลเดอร์ใดก็ได้แล้วเปิดใช้งาน ไม่ต้องติดตั้ง
3. เมื่อไอคอนปรากฏในถาดระบบ แสดงว่า Tracker ทำงานแล้ว

> เวอร์ชัน .exe และเวอร์ชันจาก Store เปิดพร้อมกันไม่ได้ หากจะเปลี่ยนไปใช้เวอร์ชัน Store ให้ปิดเวอร์ชัน .exe และปิด "เริ่มเมื่อเปิดเครื่อง" ในเมนูถาดก่อน การตั้งค่า การเข้าสู่ระบบ และล็อกที่บันทึกไว้จะยังอยู่ครบ

### macOS

1. ดาวน์โหลด zip ที่ตรงกับ Mac ของคุณ (Apple Silicon หรือ Intel)
2. แตกไฟล์แล้วย้าย `PTCGL Tracker.app` ไปไว้ในโฟลเดอร์ Applications
3. ครั้งแรกให้คลิกขวาที่แอปแล้วเลือก "เปิด"
4. อนุญาต PTCGL Tracker ใน การตั้งค่าระบบ → ความเป็นส่วนตัวและความปลอดภัย → **การบันทึกหน้าจอ** และ **การช่วยการเข้าถึง** จากนั้นปิดแล้วเปิด Tracker ใหม่

## วิธีใช้

1. เปิด PTCGL Tracker (ทำงานอยู่ในถาดระบบ / แถบเมนู)
2. เล่นแมตช์ใน PTCGL
3. ที่หน้าผลการแข่งขัน Tracker จะกด "BATTLE LOG" ให้อัตโนมัติ
4. บันทึกการต่อสู้จะถูกบันทึกไว้ที่ `~/PTCGLLogs/`

## สิ่งที่ทำได้

- **รีเพลย์และบันทึกผล** — เมื่อเข้าสู่ระบบด้วยบัญชี PTCG Tools ล็อกจะถูกอัปโหลดไปที่ [PTCGL Replayer](https://replay.ptcgtools.com) ซึ่งดูย้อนหลังได้ทีละเทิร์น และนับผลแพ้ชนะตามเด็คและตามซีซันให้อัตโนมัติ
- **แดชบอร์ด** — เปิดจากเมนูถาดเพื่อดูแมตช์ล่าสุด สถิติแพ้ชนะ กราฟเรตติ้ง อันดับเรตติ้งระหว่างผู้ใช้ Tracker และทัวร์นาเมนต์
- **HUD เด็ค** — ส่งออกเด็คจาก PTCGL มายัง Tracker ได้ในคลิกเดียว และดูรายการการ์ดในหน้าต่างเล็ก ๆ ข้างเกม
- **ทัวร์นาเมนต์** — ค้นหาและสมัครทัวร์นาเมนต์ของ [PTCGL Tournament](https://tournament.ptcgtools.com) ในวันแข่งจะแจ้งเตือนการจัดโต๊ะและกำหนดเวลา และส่งล็อกของโต๊ะให้อัตโนมัติ
- **แสดงเด็คในไลฟ์** — เมื่อใช้ส่วนขยาย Twitch "PTCGL Deck Viewer" ผู้ชมจะดูเด็คที่คุณกำลังใช้ได้

## การอัปเดต

- **เวอร์ชัน Microsoft Store**: อัปเดตจะมาทาง Store หากมีเวอร์ชันใหม่ระหว่างที่ Tracker ทำงาน จะมี "อัปเดต" แสดงในเมนูถาดและแดชบอร์ด
- **.exe / macOS**: เมื่อมีเวอร์ชันใหม่จะมีการแจ้งเตือน อัปเดตได้จากเมนูถาด
- หากมีอัปเดตที่จำเป็น Tracker จะหยุดเฉพาะการอัปโหลดจนกว่าคุณจะอัปเดต ล็อกยังถูกบันทึกต่อไปและจะส่งหลังอัปเดต ในวันที่มีทัวร์นาเมนต์ที่คุณสมัครไว้จะไม่หยุดการอัปโหลด

## วิธีใช้ ข้อกำหนด และความเป็นส่วนตัว

- [วิธีใช้](https://tracker.ptcgtools.com/guide)
- [ข้อกำหนดการให้บริการ](https://tracker.ptcgtools.com/terms)
- [นโยบายความเป็นส่วนตัว](https://tracker.ptcgtools.com/privacy)

## ความต้องการของระบบ

- Windows 10 / 11
- macOS 12 ขึ้นไป

## ภาษาที่รองรับ

- แอป: 🇯🇵 日本語 / 🇺🇸 English / 🇨🇳 简体中文 / 🇫🇷 Français / 🇩🇪 Deutsch / 🇮🇩 Bahasa Indonesia / 🇮🇹 Italiano / 🇰🇷 한국어 / 🇧🇷 Português / 🇪🇸 Español / 🇹🇭 ภาษาไทย
- บันทึกการต่อสู้: ทุกภาษาที่ PTCGL รองรับ (English / Español / Français / Deutsch / Italiano / Português)

## แอปในเครือ

- [PTCGL Replayer](https://replay.ptcgtools.com) — ดูแมตช์ย้อนหลังทีละเทิร์นและตรวจสอบอัตราชนะ
- [PTCGL Tournament](https://tournament.ptcgtools.com) — ค้นหาและเข้าร่วมทัวร์นาเมนต์ออนไลน์ของ PTCGL
- [PokeVPN](https://pokevpn.com) — VPN ที่สร้างมาเพื่อ Pokémon TCG Live

## แจ้งปัญหา

แจ้งบั๊กหรือคำขอได้ที่ [Issues](https://github.com/1ulce/PTCGL-Tracker-Releases/issues) "ข้อเสนอแนะ / รายงานบัก" ในเมนูถาด หรืออีเมล (ptcgtools@gmail.com)

## สัญญาอนุญาต

MIT License

---

<sub>PTCGL Tracker เป็นเครื่องมือที่แฟนทำขึ้นอย่างไม่เป็นทางการ และไม่มีความเกี่ยวข้อง ได้รับการรับรอง หรือได้รับการสนับสนุนจาก The Pokémon Company, Nintendo, Creatures Inc. หรือ GAME FREAK inc. Pokémon และชื่อที่เกี่ยวข้องเป็นเครื่องหมายการค้าของเจ้าของแต่ละราย</sub>
