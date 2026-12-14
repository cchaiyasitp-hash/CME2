# CME² — TPMS Scaffold Designer

ซอฟต์แวร์สำหรับออกแบบโครงร่างพรุนแบบ Triply Periodic Minimal Surface (TPMS) และวิเคราะห์ความแข็งแรงด้วยระเบียบวิธีไฟไนต์เอลิเมนต์ภายในโปรแกรมเดียว พัฒนาด้วย MATLAB R2023b โดยไม่ต้องมีลิขสิทธิ์ MATLAB

Software for designing TPMS porous scaffolds and analysing their stiffness and strength with the finite element method, in one program. Built with MATLAB R2023b; no MATLAB licence is needed.

## ดาวน์โหลด / Download

ไปที่ **[Releases ล่าสุด](../../releases/latest)** แล้วเลือกไฟล์ตามกรณี

| กรณี | ไฟล์ |
|---|---|
| ติดตั้งครั้งแรก | `CME2_Setup_v1.1.0.zip` (รวม MATLAB Runtime R2023b, ประมาณ 1.3 GB) แตกไฟล์แล้วดับเบิลคลิก `Setup.exe` |
| ใช้แท็บ Flow Analysis / Turbulence | `tpms-openfoam-v2012.tar.gz` (ประมาณ 850 MB) วางไว้ในโฟลเดอร์ `openfoam` ข้าง `Setup.exe` ก่อนติดตั้ง |
| ติดตั้งรุ่น Lite (ไม่มีแท็บ Heat Transfer, Flow Analysis, Turbulence) | `CME2_Lite_Setup_v1.1.0.zip` (ประมาณ 1.3 GB) แตกไฟล์แล้วดับเบิลคลิกตัวติดตั้งข้างใน ไม่ต้องใช้ OpenFOAM |
| ติดตั้งแล้ว ต้องการอัปเดต | `TPMS_Scaffold_Designer.exe` หรือ `TPMS_Scaffold_Designer_Lite.exe` สำหรับรุ่น Lite (ประมาณ 40 MB) |
| คู่มือการใช้งาน | `CME2_Manual_TH.pdf` |

GitHub รับไฟล์ได้ไม่เกิน 2 GB ต่อไฟล์ ตัวติดตั้งและ OpenFOAM จึงแยกเป็น 2 ไฟล์ หากไม่ได้ดาวน์โหลด OpenFOAM ตอนท้ายการติดตั้งจะขึ้นข้อความว่าไม่พบไฟล์ OpenFOAM ซึ่งไม่มีผลกับแท็บอื่น โปรแกรมติดตั้งเสร็จแล้วและใช้งานได้ตามปกติ

## การอัปเดต / Updating

เมื่อมีเวอร์ชันใหม่ โปรแกรมจะแจ้งเตือนตอนเปิด ให้ดาวน์โหลด `TPMS_Scaffold_Designer.exe` แล้วคัดลอกไปวางทับไฟล์เดิมที่

```
C:\Program Files\TPMS_Scaffold_Designer\application\
```

รุ่น Lite ใช้ `TPMS_Scaffold_Designer_Lite.exe` วางทับใน `C:\Program Files\TPMS_Scaffold_Designer_Lite\application\`

Windows จะขอสิทธิ์ผู้ดูแลระบบตอนวางทับ ไม่ต้องติดตั้ง MATLAB Runtime ใหม่ ยกเว้นในบันทึกของเวอร์ชันนั้นระบุว่าต้องติดตั้งใหม่ทั้งหมด

The app tells you at start-up when a newer version exists. Download `TPMS_Scaffold_Designer.exe` and copy it over the old one in the folder above (Windows asks for administrator rights). The MATLAB Runtime stays as it is unless the release notes say a full reinstall is needed.

## การขอสิทธิ์ใช้งาน / Licence

ผู้ใช้ต้องลงทะเบียนก่อนใช้งาน ผ่าน[แบบฟอร์มขอสิทธิ์ใช้งาน](https://docs.google.com/forms/d/e/1FAIpQLScNYYXMHTvONi6paN-iGCKnd-bPpQH6Ttrd258vWCkx_2jTXQ/viewform) ระบบอนุมัติให้ทันที 30 วัน

## ความต้องการของระบบ / Requirements

- Windows 10 (21H2 ขึ้นไป) หรือ Windows 11 แบบ 64-bit
- หน่วยความจำ 8 GB ขั้นต่ำ แนะนำ 16 GB ขึ้นไป ตามขนาดของแบบจำลอง
- พื้นที่ว่างประมาณ 4 GB (และอีกประมาณ 4 GB หากติดตั้ง OpenFOAM สำหรับแท็บ Flow Analysis)

## อ้างอิง / Citation

CME² — TPMS Scaffold Designer. ซอฟต์แวร์การออกแบบและวิเคราะห์ความแข็งแรงของโครงร่างพรุน. ภาควิชาวิศวกรรมเครื่องกล คณะวิศวกรรมศาสตร์ มหาวิทยาลัยธรรมศาสตร์. https://github.com/cchaiyasitp-hash/CME2
