# UOS 27.0 (Ultrasmooth OS)

[ภาษาไทย](#ภาษาไทย) · [English](#english)

---

## ภาษาไทย

UOS เป็นระบบปฏิบัติการจำลองที่ทำงานบนเว็บเบราว์เซอร์ทั้งระบบอยู่ในไฟล์ HTML ไฟล์เดียว ไม่ต้องติดตั้งโปรแกรมเพิ่ม เปิดไฟล์ในเบราว์เซอร์ได้เลย

### ไฟล์ในโปรเจกต์

- `UOS_27_0___Ultrasmooth_OS__1_.html` ตัวระบบทั้งหมด รวมโค้ด วอลเปเปอร์ และแอปย่อยไว้ในไฟล์นี้
- `UOS_27_0_Ultrasmooth.zip` ไฟล์เดียวกันที่บีบอัดแล้ว สำหรับดาวน์โหลด (ต้องแตกไฟล์ก่อนใช้งาน)

### วิธีเปิดใช้งาน

1. ดาวน์โหลดไฟล์ HTML (หรือแตกไฟล์ zip ก่อน)
2. ดับเบิลคลิกไฟล์ เพื่อเปิดในเบราว์เซอร์
3. หรืออัปโหลดขึ้น GitHub Pages แล้วเปิดผ่านลิงก์ของ Pages

### สิ่งที่มีใน UOS 27.0

- **หน้าจอหลัก** มีแดชบอร์ด แถบด้านล่าง และแอปดรอวเออร์ สามารถจัดลำดับแอปบนหน้าจอได้
- **วอลเปเปอร์** มีลายไล่สีในตัวและรูปแบบ WebP 6 ลาย เลือกได้ในการตั้งค่า รวมถึงอัปโหลดรูปของตัวเองได้
- **ธีม** สลับโหมดสว่างและมืดได้ ปรับสีเน้น ความสว่าง และความคมชัดของขอบได้
- **แอปในระบบ** เช่น นาฬิกา โน้ต ปฏิทิน สภาพอากาศ ไฟล์ ค้นหา เครื่องคิดเลข ผู้ติดต่อ ตัวแปลงหน่วย แกลเลอรี่ เครื่องบันทึกเสียง เครื่องสแกน QR งาน คลิปบอร์ด และศูนย์แอป
- **เครื่องเล่นเพลง (Tune)** เล่นเพลงจากไฟล์ของเครื่องได้ อ่านข้อมูลเพลง และส่งออกคลังเพลงเป็นไฟล์ได้
- **ผู้ช่วย AI (ISEMBEA AI)** แชตกับโมเดลผ่านหลายผู้ให้บริการ
- **เทอร์มินัล (ishell 1.0)** เป็นระบบไฟล์จำลองในเบราว์เซอร์ มีคำสั่งพื้นฐาน เช่น `ls` `cd` `mkdir` `cat` และ `help`
- **ตรวจระบบและจัดการแอป** ดูสถานะระบบ จัดการแอปที่ติดตั้ง และดูประวัติเวอร์ชัน
- **การรีบูต** เลือกบูตเป็น UOS หรือ Simplex OS (SPOS) ได้
- **ภาษา** รองรับภาษาไทยและภาษาอังกฤษ
- **สำรองข้อมูล** ส่งออกการตั้งค่า แอป โน้ต และวอลเปเปอร์เป็นไฟล์ `.json` และนำกลับเข้าระบบได้

### การเก็บข้อมูล

ข้อมูลทั้งหมดเก็บในเบราว์เซอร์ของเครื่องนั้น (localStorage) ไม่ได้ส่งขึ้นเซิร์ฟเวอร์ ข้อมูลจะหายถ้าล้างข้อมูลเว็บไซต์ของเบราว์เซอร์ จึงควรส่งออกไฟล์สำรองเป็นระยะ

**การย้ายจากเวอร์ชันเก่า** เมื่อเปิดครั้งแรก ระบบจะคัดลอกการตั้งค่าจากเวอร์ชัน 26.7 และรุ่นทดลองเก่า (`isembea-reborn-v11`) มาให้อัตโนมัติ ถ้ามีข้อมูล 27.0 อยู่แล้วจะใช้ข้อมูลนั้นและไม่ยุ่งกับข้อมูลเก่า

### ข้อควรรู้

- แอปสภาพอากาศและฟีเจอร์ AI ต้องใช้การเชื่อมต่ออินเทอร์เน็ต
- ฟอนต์ภายนอกโหลดจาก Google Fonts จึงต้องมีอินเทอร์เน็ตตอนเปิดครั้งแรกเพื่อให้แสดงผลสมบูรณ์
- นี่เป็นการจำลองระบบปฏิบัติการในเบราว์เซอร์ ไม่ได้เข้าถึงไฟล์หรือฮาร์ดแวร์จริงของเครื่อง

### ประวัติเวอร์ชัน

- **27.0** เปลี่ยนชื่อเวอร์ชันทั้งระบบจาก 26.8 และย้ายการเก็บข้อมูลไปใช้ key ใหม่พร้อมการย้ายข้อมูลอัตโนมัติ
- **26.8** เวอร์ชันก่อนหน้า มีการปรับปรุงหน้าตาและฟีเจอร์หลายส่วน

---

## English

UOS is a simulated operating system that runs entirely in a web browser, packaged as a single HTML file. No installation is needed. Just open the file in a browser.

### Project files

- `UOS_27_0___Ultrasmooth_OS__1_.html` The complete system. Code, wallpapers, and sub-apps are all bundled in this file.
- `UOS_27_0_Ultrasmooth.zip` The same file, compressed for download (extract it before use).

### How to run

1. Download the HTML file (or extract the zip first).
2. Double-click the file to open it in a browser.
3. Or upload it to GitHub Pages and open it through the Pages link.

### What's in UOS 27.0

- **Home screen** with a dashboard, bottom bar, and app drawer. Apps can be reordered on the home screen.
- **Wallpapers** include built-in gradients and 6 WebP images, selectable in Settings. You can also upload your own photo.
- **Themes** switch between light and dark modes. You can adjust the accent color, brightness, and border contrast.
- **Built-in apps** include Clock, Notes, Calendar, Weather, Files, Search, Calculator, Contacts, Converter, Gallery, Recorder, QR Scanner, Tasks, Clipboard, and App Store.
- **Tune music player** plays audio files from your device, reads track metadata, and exports your music library as a file.
- **AI assistant (ISEMBEA AI)** chats with models from several providers.
- **Terminal (ishell 1.0)** is a simulated file system in the browser with basic commands such as `ls`, `cd`, `mkdir`, `cat`, and `help`.
- **System diagnostics and app management** show system status, manage installed apps, and display version history.
- **Reboot options** let you boot into UOS or Simplex OS (SPOS).
- **Languages** Thai and English are supported.
- **Backup** exports settings, apps, notes, and wallpapers as a `.json` file, which can be restored later.

### Data storage

All data is saved in the browser's localStorage on that device. Nothing is sent to a server. Clearing the browser's site data will erase it, so export a backup regularly.

**Migration from older versions.** On first launch, the system automatically copies settings from version 26.7 and the older experimental build (`isembea-reborn-v11`). If 27.0 data already exists, that data is used and the old data is left untouched.

### Things to know

- The weather app and AI features need an internet connection.
- External fonts load from Google Fonts, so an internet connection is needed on first load for the fonts to display correctly.
- This is a browser simulation. It does not access the real files or hardware of your device.

### Version history

- **27.0** Renamed the system version from 26.8, and moved data storage to new keys with automatic migration.
- **26.8** Previous version with visual and feature improvements.
