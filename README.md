# บทที่ 4: การออกแบบซอฟต์แวร์เครือข่าย (Network Software Design)

## สมาชิกผู้พัฒนา
- นายพชรพล เพ็ชรเมืองทอง (รหัสนักศึกษา 6814951011)

## โครงสร้างโปรเจกต์
```
.
├── .gitignore
├── README.md
├── docs/
│   └── screenshots/          # ภาพหน้าจอผลการทำงาน
├── load-balance/             # แบบฝึกหัดที่ 1: Load Balancer (HAProxy + Flask x2)
│   ├── docker-compose.yml
│   ├── load_balancer/
│   ├── server1/
│   └── server2/
└── monitor/                  # แบบฝึกหัดที่ 2: Server Monitoring System
    ├── docker-compose.yml
    ├── config/servers.json
    ├── backend/
    └── frontend/
```

---

## แบบฝึกหัดที่ 1: ระบบเครือข่ายที่ใช้ Load Balancer

ผู้ใช้เข้าผ่าน `localhost:8080` → HAProxy กระจายคำขอแบบ Round Robin ไปยัง Server 1 และ Server 2

### วิธีการติดตั้งและรันระบบ
```bash
cd load-balance
docker-compose up --build
```
เปิดเบราว์เซอร์ที่ http://localhost:8080 แล้วกด Refresh ข้อความจะสลับกันระหว่าง Server 1 และ Server 2

หยุดระบบ:
```bash
docker-compose down
```

### ผลการทดสอบการทำงาน
**คำขอครั้งที่ 1 → Server 1**

![Load Balancer - Server 1](docs/screenshots/loadbalance-server1.png)

**คำขอครั้งที่ 2 → Server 2**

![Load Balancer - Server 2](docs/screenshots/loadbalance-server2.png)

---

## แบบฝึกหัดที่ 2: ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

### วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `monitor/config/servers.json`
3. รันคำสั่ง:
   ```bash
   cd monitor
   docker-compose up -d
   ```
4. เปิดเบราว์เซอร์ที่ http://localhost:8080
5. เมื่อแก้ไข `servers.json` ให้รีสตาร์ท Backend:
   ```bash
   docker-compose restart backend
   ```

### ผลการทดสอบการทำงาน
**ภาพแสดงสถานะระบบตอนปกติ (Online)**

![Dashboard Online](docs/screenshots/dashboard-online.png)

**ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)** — เพิ่ม Server 3 (`192.168.1.10:22`) และ Server 4 (`myserver.local:8080`) ที่ไม่สามารถเชื่อมต่อได้

![Dashboard Offline](docs/screenshots/dashboard-offline.png)
