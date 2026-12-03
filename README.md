# Chapter 4: Network Software Design – แบบฝึกหัด

## แบบฝึกหัดที่ 1: Load Balancer (HAProxy + Flask)
```bash
cd load-balance
docker compose up --build
```
เปิด http://localhost:8080 แล้วรีเฟรชหลายครั้ง ข้อความจะสลับ "I'm Docker Server 1" / "I'm Docker Server 2" (Round Robin)
หยุดระบบ: `docker compose down`
![alt text](<Screenshot 2026-12-03 094517.png>)
![alt text](<Screenshot 2026-12-03 094550.png>)

## แบบฝึกหัดที่ 2: Server Monitoring System
```bash
cd monitor
docker compose up --build
![alt text](image.png)

```
![alt text](<Screenshot 2026-12-03 100100.png>)
เปิด http://localhost:8080 จะเห็นสถานะ Online (สีเขียว) / Offline (สีแดง) ของแต่ละเซิร์ฟเวอร์ใน `config/servers.json`
แก้ไฟล์ servers.json แล้ว `docker compose restart backend` เพื่อทดสอบ

> หมายเหตุ: รันทีละแบบฝึกหัด เพราะทั้งสองใช้พอร์ต 8080 เหมือนกัน
