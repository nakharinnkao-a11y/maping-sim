# BU Smart Waste — แผนที่และถังจำลอง (ข้อ 1)

ส่วนงาน **ข้อ 1: แผนที่และถังจำลอง (Map & Simulated Bins)** สำหรับโปรเจกต์ระบบจัดการถังขยะอัจฉริยะ มหาวิทยาลัยกรุงเทพ (วิทยาเขตรังสิต) ออกแบบโครงสร้างข้อมูลและฟังก์ชันให้ตรงกับ `Route.md` เพื่อนำไปต่อยอดกับข้อ 2 และข้อ 3 ได้ทันที

## โครงสร้างไฟล์

```text
bu-smart-waste/
├── index.html   # หน้าเว็บหลัก (โหลด Leaflet + store.js + map.js)
├── style.css    # สไตล์หน้าเว็บและไอคอนถังขยะ
├── store.js     # โมเดลข้อมูลกลาง (Bin, Depot, FULL_THRESHOLD, localStorage)
├── map.js       # แผนที่ ม.กรุงเทพ (Esri/Leaflet) + ถังจำลอง + ปุ่มจำลอง
└── README.md    # คู่มือการใช้งานและการเชื่อมต่อสำหรับทีม
```

## วิธีรัน
- ดับเบิลคลิกเปิดไฟล์ `index.html` บนเบราว์เซอร์ได้ทันที (ไม่ต้องลงแพ็กเกจเพิ่ม)
- หรือเปิดผ่าน VS Code Live Server / GitHub Pages

## ฟีเจอร์ที่มี (ข้อ 1)
- แผนที่ ม.กรุงเทพ (รังสิต) พร้อมหมุดถังขยะจำลอง 11 จุด (Zone A – Zone D) และจุดเริ่มรถเก็บขยะ `Depot` (ศูนย์บริการอาคารสถานที่ จุด 11)
- สลับมุมมองแผนที่ได้ (แผนที่ถนน / ภาพดาวเทียม / พื้นหลังจำลอง Offline)
- คลิกถังเพื่อปรับค่า `0–100%` ได้ทั้ง **สไลเดอร์**, **ช่องกรอกตัวเลข**, และปุ่มลัด `0% / 50% / 80% / 100%`
- ไอคอนเปลี่ยนสี + แสดงตัวเลข `%` อัตโนมัติ (เขียว `0–49%`, เหลือง `50–79%`, แดง `≥ 80%`)
- ปุ่มช่วยจำลอง: สุ่มเพิ่มขยะ, สุ่มทำให้ถังเต็ม, รีเซ็ตเป็น 0%, คืนค่าเริ่มต้น

---

## การเชื่อมต่อสำหรับเพื่อนในทีม (ข้อ 2 และ ข้อ 3)

ไฟล์ `store.js` และ `map.js` เปิด API กลางไว้ที่ `window.SmartBinApp` (ตรงตามชื่อใน `Route.md`) สามารถเพิ่ม `<script src="..."></script>` ต่อท้ายใน `index.html` แล้วเรียกใช้ได้ทันที:

| ฟังก์ชัน / ค่าคงที่ | คำอธิบาย |
|---|---|
| `SmartBinApp.FULL_THRESHOLD` | ค่าเกณฑ์ถังเต็มเริ่มต้น (`80`) |
| `SmartBinApp.getBins()` | ดึงรายการถังขยะทั้งหมด (`Bin[]`) |
| `SmartBinApp.getBin(binId)` | ดึงข้อมูลถังตาม `id` (เช่น `'B-01'`) |
| `SmartBinApp.saveBin(bin)` | บันทึกการแก้ไขถังและอัปเดตแผนที่อัตโนมัติ |
| `SmartBinApp.setBinFill(binId, fillLevel)` | ปรับ % ถัง (เช่น `0` ตอนกด "เก็บแล้ว") |
| `SmartBinApp.selectFullBins(bins)` | คัดเฉพาะถังที่ `fillLevel >= FULL_THRESHOLD` |
| `SmartBinApp.getDepot()` | พิกัด `Depot` (`{ lat, lng, name }`) |
| `SmartBinApp.getMap()` | Instance ของ Leaflet `L.map` สำหรับวาด `L.polyline` |
| `SmartBinApp.onBinsChange(cb)` | รับแจ้งเตือนทุกครั้งที่ค่าถังเปลี่ยน |

### ตัวอย่างการเรียกใช้
```js
// ข้อ 2 (Alert & Task): ฟังการเปลี่ยนแปลงของถังทุกครั้งที่เลื่อนสไลเดอร์
SmartBinApp.onBinsChange((bins) => {
  const fullBins = SmartBinApp.selectFullBins(bins);
  console.log('ถังที่ต้องเก็บ:', fullBins);
});

// ข้อ 3 (Route & Collection): ดึงพิกัด + วาดเส้นทาง + รีเซ็ตถังเมื่อเก็บแล้ว
const map = SmartBinApp.getMap();
const depot = SmartBinApp.getDepot();
const fullBins = SmartBinApp.selectFullBins(SmartBinApp.getBins());

// ตอนกด "เก็บแล้ว" ใน collectStop(route, binId):
const bin = SmartBinApp.getBin('B-01');
bin.fillLevel = 0;
bin.lastCollectedAt = new Date().toISOString();
SmartBinApp.saveBin(bin); // แผนที่และตัวเลข % จะอัปเดตเป็นสีเขียว 0% อัตโนมัติ
```
