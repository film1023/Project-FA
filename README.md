# Project-FA

โครงงานจบการศึกษาระดับปริญญาตรี สาขาวิศวกรรมซอฟต์แวร์ มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา

| | |
|---|---|
| ผู้จัดทำ | นายธีรนัย ไชยกันทะ (68543210066-5) · นายสันติ ปัญญาหน้อย (68543210077-2) |
| อาจารย์ที่ปรึกษา | อาจารย์ธนิต เกตุแก้ว |
| ภาคการศึกษา | ภาคเรียนที่ 2 ปีการศึกษา 2569 |
| สถานะ | เสนอ 3 หัวข้อ เพื่อขอคำแนะนำจากอาจารย์ · ร่างแรกก่อนสัมภาษณ์ผู้เกี่ยวข้อง |

---

## หัวข้อที่เสนอ

| # | หัวข้อ | ปัญหาโดยย่อ | เอกสาร |
|---|---|---|---|
| 1 | **Online Leave Request and Attendance System with AI-Based Medical Certificate Verification**<br>ระบบยื่นใบลา แจ้งไม่เข้าเรียน และเช็คชื่อออนไลน์ พร้อมการตรวจสอบใบรับรองแพทย์ด้วย AI | นักศึกษาต้องแจ้งลาทีละวิชาหลายช่องทาง ใบลาและใบรับรองแพทย์กระจายหาย และไม่รู้ว่าใกล้หมดสิทธิ์สอบ | [Profile](Online%20Leave%20%26%20Attendance%20System/docs/00-project-profile.md) · [SRS-01](Online%20Leave%20%26%20Attendance%20System/srs/SRS-01-problem.md) · [Case Card](Online%20Leave%20%26%20Attendance%20System/cases/C01-leave-attendance.md) |
| 2 | **Pre-Transfer Scam Detection System for Messages, Links, and Phone Numbers with a Fraud Analytics Dashboard**<br>ระบบตรวจข้อความ ลิงก์ และเบอร์ก่อนโอนเงิน พร้อมแดชบอร์ดกลโกง | ปี 2568 มีคดีออนไลน์กว่า 380,000 เรื่อง เสียหายกว่า 25,000 ล้านบาท ผู้รับข้อความน่าสงสัยต้องตัดสินใจเองก่อนโอน | [Profile](Scam%20Check%20%26%20Fraud%20Dashboard/docs/00-project-profile.md) · [SRS-01](Scam%20Check%20%26%20Fraud%20Dashboard/srs/SRS-01-problem.md) |
| 3 | **Interactive Scam Simulation Web Application for Fraud Awareness Training**<br>เว็บจำลองสถานการณ์โดนหลอก ให้ฝึกรับมือ | สื่อเตือนภัยส่วนใหญ่เป็นแบบอ่านหรือดูทางเดียว ผู้คนไม่เคยฝึกตัดสินใจภายใต้แรงกดดันแบบที่เจอจริง | [Profile](Scam%20Simulation%20Training%20Web/docs/00-project-profile.md) · [SRS-01](Scam%20Simulation%20Training%20Web/srs/SRS-01-problem.md) |

---

## โครงสร้าง repo

```
Project-FA/
├── README.md
├── Online Leave & Attendance System/
│   ├── docs/00-project-profile.md    สรุปโปรเจค ขอบเขต ผู้ใช้
│   ├── srs/SRS-01-problem.md         Problem Brief 8 ส่วน
│   └── cases/C01-leave-attendance.md การ์ดเคส (ข้อมูลจำลอง)
├── Scam Check & Fraud Dashboard/
│   ├── docs/00-project-profile.md
│   └── srs/SRS-01-problem.md
└── Scam Simulation Training Web/
    ├── docs/00-project-profile.md
    └── srs/SRS-01-problem.md
```

เอกสาร SRS-01 เขียนตามแม่แบบ Problem Brief ของรายวิชา ENGSE206 (อาจารย์ธนิต เกตุแก้ว) ได้แก่ ปัญหา ผลกระทบและหลักฐาน ผู้เกี่ยวข้อง เป้าหมาย วิธีทำงานตอนนี้ ขอบเขต ข้อจำกัดและข้อสมมติ และเรื่องที่ต้องยืนยัน

## ป้ายที่มาของหลักฐาน

| ป้าย | ความหมาย |
|---|---|
| **จริง** | มาจากประสบการณ์ตรงของผู้จัดทำ หรือสถิติจากหน่วยงานรัฐ |
| **จำลอง** | มาจากการ์ดเคสที่ทีมเขียนขึ้น ยังไม่ใช่ข้อมูลจริง ต้องยืนยันก่อนใช้ |
| **ASM** | ข้อสมมติที่ทีมตั้งเอง ระบุว่าจะตรวจกับใคร |

## ขั้นต่อไป

- [ ] นำเสนอ 3 หัวข้อ และเลือกหัวข้อตามคำแนะนำของอาจารย์ที่ปรึกษา
- [ ] สัมภาษณ์ผู้เกี่ยวข้องตามคำถาม Q-xx ใน SRS-01 ส่วนที่ 8
- [ ] แทนตัวเลขจำลองด้วยหลักฐานจริง และแก้ SRS-01 หลังสัมภาษณ์
- [ ] เขียน SRS-02 ความต้องการและหลักฐาน
