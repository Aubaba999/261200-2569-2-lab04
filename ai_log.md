# AI Log: Lab 04 Interfaces and Subtyping (RPG Characters & Accessories)

- **วิชา:** 261200 Object-Oriented Programming
- **เครื่องมือ AI:** Claude (Anthropic)
- **วันที่ใช้งาน:** 1 ถึง 3 ธันวาคม 2026
- **จุดประสงค์:** ช่วยคิดการออกแบบ interface ของตัวละครและ accessory, อธิบายคำศัพท์ และตรวจทานไดอะแกรมก่อนส่ง

## บันทึกการใช้งาน

| # | วันที่ | สิ่งที่ถาม AI | สิ่งที่ AI ตอบหรือทำ |
| --- | --- | --- | --- |
| 1 | 1 ธ.ค. | ส่งภาพโจทย์ lab และลิงก์สไลด์ | ร่างการออกแบบเป็นภาษา Java ได้แก่ interface `Character`, `Attacker`, `SpellCaster`, `Healer` และ `Accessory`, `StatModifier`, `MovementModifier`, `StatusGuard` พร้อม class ตัวอย่าง ไดอะแกรม และโค้ดทดสอบ |
| 2 | 1 ธ.ค. | ขอ character แค่ 3 และ accessory แค่ 3 | ลดเหลือ Knight, BlackMage, RedMage กับ PowerGauntlet, WingedBoots, Ribbon และตัด `Healer` ออก |
| 3 | 3 ธ.ค. | ขอแบบไม่เยอะแต่ครบ requirement | ย่อเหลือ interface และ operations, ตาราง class และเหตุผลการออกแบบ 3 ข้อ โดยตัดโค้ด implementation ออก |
| 4 | 3 ธ.ค. | ให้ตัด comment ในโค้ดออก | ลบ comment ในโค้ด interface ทั้งฝั่ง character และ accessory |
| 5 | 3 ธ.ค. | ส่ง PDF งานที่ทำเอง (ฉบับแรก) ให้ดู | ให้ feedback ว่า support ควรต่อกับ Attacker ด้วย, ควรใช้เส้นที่แยก extends กับ implements, ยังมี comment ค้าง และ dodge ไม่อยู่ใน interface |
| 6 | 3 ธ.ค. | ถามว่าเพิ่ม dodge ใน MovementModifier ได้ไหม และกล่อง class ควรเขียนคล้าย interface หรือไม่ | เพิ่ม `getDodgeChance()` และแนะนำให้กล่อง class ใส่ `public class X implements Y` ตามด้วยคำอธิบายสั้นๆ |
| 7 | 3 ธ.ค. | ถามว่า `getMp()` คืออะไร | อธิบายว่า MP คือแต้มเวทที่ใช้ร่ายเวท และเมธอดนี้คืนค่า MP ปัจจุบัน |
| 8 | 3 ธ.ค. | ถามว่า strength คือพลังโจมตีหรือไม่ และ status มีอะไรบ้าง | อธิบายว่า strength คือพลังโจมตีกายภาพ ยกตัวอย่าง status (POISON, SLEEP, SILENCE, BLIND, STUN) และอธิบายความต่างระหว่าง Stats กับ status |
| 9 | 3 ธ.ค. | ถามว่ารายละเอียดพวกนี้ค่อยเพิ่มตอน implement ใช่ไหม | ยืนยันว่าใช่ และแนะนำให้ใช้ `enum` แทน `String` ตอน implement |
| 10 | 3 ธ.ค. | ส่ง PDF ฉบับอัปเดตให้ดู | ให้ feedback เรื่องเส้นที่ตัดกัน, บรรทัด `implements` ในกล่อง class, comment ค้าง และการตั้งชื่อ class |

## ส่วนที่ทำเอง

- วาดไดอะแกรมใน PDF ที่ส่งเองทั้งหมด รวมถึงการจัดวาง การเลือกสี และเส้นเชื่อม
- ตั้งชื่อและเขียนคำอธิบาย class เอง: fighter, mage, support (fight และ buff ตัวเอง), PowerGauntlet (บวกเลือดและโจมตี), WingedBoots (เพิ่ม speed และ dodge), Ribbon
- ตัดสินใจเองว่าจะเก็บหรือตัดอะไรจากร่างของ AI เช่น ตัด `canFloat()` และเพิ่ม `getDodgeChance()`

## ส่วนที่นำมาจาก AI

- โครงสร้าง interface และชื่อเมธอดใน `Character`, `Attacker`, `SpellCaster`, `Accessory`, `StatModifier`, `MovementModifier` และ `StatusGuard`
- ชื่อ accessory ตัวอย่าง: PowerGauntlet, WingedBoots, Ribbon
- คำอธิบายแนวคิด เช่น เหตุผลที่ใช้ interface แทนการสืบทอดคลาส และความหมายของ MP, strength และ status
