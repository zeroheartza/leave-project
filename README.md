# Leave Management API

![NestJS](https://img.shields.io/badge/NestJS-7-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)
![Swagger](https://img.shields.io/badge/Docs-Swagger-85EA2D?logo=swagger&logoColor=black)

REST API ระบบลางานสำหรับองค์กร: พนักงานยื่นใบลา ผู้ดูแลจัดการผู้ใช้และดูประวัติการทำรายการ
สร้างด้วย NestJS + TypeORM (MySQL) ล็อกอินด้วย JWT และแยกสิทธิ์ตามตำแหน่ง

## ฟีเจอร์

- **ล็อกอิน / ล็อกเอาต์** ด้วยอีเมลและรหัสผ่าน (เก็บแบบ hash ด้วย bcrypt) ได้ JWT กลับไป
- **แยกสิทธิ์ 4 ระดับ:** Staff, Supervisor, HR Administrator, Administrator
- **จัดการผู้ใช้ (Admin):** สร้าง แก้ไข ลบ ดูโปรไฟล์พนักงาน
- **ใบลา:** ยื่นใบลา ดูประเภทการลา ดูใบลาของพนักงาน
- **Log การทำรายการ:** ดู log ทั้งหมดหรือรายคน (เฉพาะ Administrator)
- **เอกสาร API อัตโนมัติ** ด้วย Swagger ที่ `/api`

## โครงสร้าง

```
src/
├── main.ts                 # bootstrap + Swagger + CORS
├── app.module.ts           # TypeORM (MySQL) อ่านค่าจาก .env
├── core/enum.ts            # role ของผู้ใช้
└── user/
    ├── controller/         # admin.controller.ts, alluser.controller.ts
    ├── service/            # business logic (AdminService extends UserService)
    ├── dto/                # validation ด้วย class-validator
    └── entities/           # tbUser, tbUserProfile, tbLeave, tbLog
```

## Endpoints หลัก

| Method | Path | คำอธิบาย |
|---|---|---|
| POST | `/allusers/login` | ล็อกอิน รับ JWT |
| POST | `/allusers/user` | ข้อมูลผู้ใช้จาก token |
| POST | `/allusers/logout` | ล็อกเอาต์ |
| GET | `/allusers/getTypeLeave` | ประเภทการลา |
| POST | `/admin/createUser` | สร้างผู้ใช้ (ต้องเป็น admin) |
| POST | `/admin/editUser` / `/admin/deleteUser` | แก้ไข / ลบผู้ใช้ |
| POST | `/admin/addLeave` | ยื่นใบลา |
| GET | `/admin/getUserleave` | ใบลาทั้งหมด |
| POST | `/admin/getLogAll` / `/admin/getLogId` | ดู log (เฉพาะ Administrator) |

ดูรายการทั้งหมดได้ที่ Swagger UI: `http://localhost:8000/api`

## วิธีรัน

ต้องมี Node.js และ MySQL

```bash
npm install
cp .env.example .env     # แล้วใส่รหัส DB และ JWT_SECRET ของคุณ
npm run start:dev
```

TypeORM เปิด `synchronize: true` ไว้ ตารางจะถูกสร้างให้อัตโนมัติตอนรันครั้งแรก

## ที่มา

โปรเจกต์ฝึกงานปี 2021 ฝึกออกแบบ REST API ด้วย NestJS ตั้งแต่ auth, role-based access ไปจนถึง ORM
