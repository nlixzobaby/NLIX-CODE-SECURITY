# NLIX CODE SECURITY

รายการตรวจความปลอดภัย 40 ข้อ สำหรับคนที่ทำแอปหรือเว็บด้วย AI ส่งให้ AI ใช้ได้เลย ไม่ต้องติดตั้งโปรแกรม

[English below](#english)

## วิธีใช้

**แบบที่ 1: ตรวจครั้งเดียวก่อนเปิดใช้งาน (ง่ายที่สุด)**
เปิด [PROMPT_TH.md](PROMPT_TH.md) ก๊อปข้อความในกรอบ แล้วส่งให้ AI ที่เปิดโปรเจกต์ของคุณอยู่

**แบบที่ 2: ให้ AI ทำตามทุกครั้งที่เขียนโค้ด**
วางไฟล์นี้ไว้ที่โฟลเดอร์หลักของโปรเจกต์
- [AGENTS.md](AGENTS.md) สำหรับเครื่องมือ AI ที่อ่านไฟล์ `AGENTS.md`
- [CLAUDE.md](CLAUDE.md) สำหรับ Claude Code

ถ้ามีไฟล์ชื่อนี้อยู่แล้ว ให้ก๊อปเนื้อหาไปต่อท้าย อย่าวางทับ

**แบบที่ 3: ติดตั้งเป็น skill ของ Claude Code**
ก๊อปโฟลเดอร์ [skills/nlix-code-security](skills/nlix-code-security) ไปไว้ใน `.claude/skills/` ของโปรเจกต์ แล้วพิมพ์ `/nlix-code-security`

อยากเข้าใจแต่ละข้อ อ่านได้ที่ [CHECKLIST.md](CHECKLIST.md)

## ควรรู้ก่อนใช้

- สำรองโปรเจกต์หรือ commit ก่อนให้ AI แก้
- อย่าส่งคีย์หรือรหัสผ่านในแชต
- ทดสอบเฉพาะระบบของคุณเอง
- รายการนี้ช่วยลดความเสี่ยง แต่ไม่รับประกันว่าปลอดภัย 100% ระบบที่มีเงินหรือข้อมูลสำคัญควรให้ผู้เชี่ยวชาญตรวจด้วย

## English

40 security checks for people who build apps with AI. Plain text, nothing to install.

1. **One check before launch:** copy the box in [PROMPT_EN.md](PROMPT_EN.md) into the AI tool that has your project open.
2. **Every time code is written:** put [AGENTS.md](AGENTS.md), or [CLAUDE.md](CLAUDE.md) for Claude Code, in the root of your project. If the file exists, add the text to its end.
3. **As a Claude Code skill:** copy [skills/nlix-code-security](skills/nlix-code-security) into `.claude/skills/` and type `/nlix-code-security`.

Back up first, keep keys out of the chat, and test only your own systems. This lowers the risk; it does not guarantee security, and it does not replace a professional review.

## เครดิต / Credits

แนวคิดของ 27 ข้อแรกมาจาก[คลิปของ punim.ai](https://www.instagram.com/reel/DhFE1W3jgsD/) ข้อ 28 ถึง 40 เพิ่มโดย NLIX คำอธิบาย กฎ และคำสั่งในนี้เขียนขึ้นใหม่โดย NLIX โครงการนี้ไม่ได้เป็นของ punim.ai และไม่ได้รับการรับรองจาก punim.ai

The first 27 topics were inspired by a reel by punim.ai; NLIX added 28 to 40. The rules, prompts and explanations here were written by NLIX. Not affiliated with or endorsed by punim.ai.

## สัญญาอนุญาต / License

[MIT](LICENSE): ใช้ แก้ไข และแจกต่อได้ฟรี / free to use, change and share.
