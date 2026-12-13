# Steel Surface Defect Detection — Dataset Config

การตั้งค่าดาต้าเซ็ต [NEU Surface Defect Dataset](https://universe.roboflow.com/pavithraa-sekar/neu-surface-defect-dataset)
(export จาก Roboflow, YOLOv11 format) ที่ใช้เป็นจุดเริ่มต้นของโปรเจคตรวจจับตำหนิพื้นผิวเหล็ก

> **โปรเจคฉบับเต็ม (pipeline, โมเดล, UI, ผลการทดลอง) อยู่ที่**
> [Final-Project_Steel-Testing-](https://github.com/wongsarat7006-lang/Final-Project_Steel-Testing-) —
> repo นี้เก็บไว้เป็นประวัติการตั้งค่าดาต้าเซ็ตเริ่มต้นเท่านั้น

## ไฟล์ในนี้

| ไฟล์ | เนื้อหา |
|---|---|
| `data.yaml` | config dataset สำหรับเทรนโมเดล YOLO — 6 คลาส: crazing, inclusion, patches, pitted_surface, rolled-in_scale, scratches |
| `README.dataset.txt` / `README.roboflow.txt` | ข้อมูลที่มาและ license ของดาต้าเซ็ต (export อัตโนมัติจาก Roboflow) |

ดาต้าเซ็ตจริง (โฟลเดอร์ `train/` / `valid/` / `test/`) ไม่ได้เก็บไว้ใน git (ดู `.gitignore`) —
ดาวน์โหลดได้จากลิงก์ Roboflow ด้านบน

## License

ดาต้าเซ็ตเผยแพร่ภายใต้ **CC BY 4.0** โดยเจ้าของเดิมบน Roboflow (ดู `README.dataset.txt`)
ไฟล์ config ในนี้ไม่มีโค้ดต้นฉบับของตัวเอง
