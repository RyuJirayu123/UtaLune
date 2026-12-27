<p align="center">
  <img src="media/uta-lune-banner.png" alt="Uta Lune — เพลงที่ชอบ อยู่กับคุณทุกที่" width="100%">
</p>

<p align="center">
  เครื่องเล่นเพลงและคาราโอเกะโอเพนซอร์ส สำหรับ <strong>Windows</strong> และ <strong>Android</strong><br>
  เวที 3D Three.js &amp; Liquid Aurora · เนื้อเพลงซิงก์พร้อมคำอ่าน Romaji · คาราโอเกะ Pro &amp; AI · ซิงก์ข้ามเครื่องได้
</p>

<p align="center">
  <a href="https://github.com/RyuJirayu123/UtaLune/releases/download/windows-v2.3.0/UtaLune-Setup-2.3.0.exe"><img src="media/download-windows.png" alt="ดาวน์โหลดตัวติดตั้ง Windows" width="256"></a>
  <a href="https://github.com/RyuJirayu123/UtaLune/releases/download/android-v2.1.0/UtaLune-2.1.0.apk"><img src="media/download-android.png" alt="ดาวน์โหลด Android APK" width="256"></a>
</p>

<p align="center">
  <strong>Windows v2.3.0</strong> (Rust + Tauri v2 + Three.js + โหมดเกม) · Windows 10/11 64-bit<br>
  <strong>Android v2.1.0</strong> (Native ExoPlayer + On-Device AI Karaoke + Liquid Aurora 3D) · Android 8.0 ขึ้นไป<br>
  <a href="https://github.com/RyuJirayu123/UtaLuna">ซอร์สโค้ด (GPL-3.0)</a> ·
  <a href="https://github.com/RyuJirayu123/UtaLune/releases/latest">มีอะไรใหม่</a> ·
  <a href="https://github.com/RyuJirayu123/UtaLune/releases">ดูทุกรุ่น</a> ·
  <a href="https://github.com/RyuJirayu123/UtaLune/issues">แจ้งปัญหา</a>
</p>

## ฟีเจอร์เด่นในรุ่น 2.x

<table>
  <tr>
    <td width="50%"><strong>เพลงโปรดในที่เดียว</strong></td>
    <td width="50%"><strong>เนื้อเพลงพร้อมคำอ่าน Romaji</strong></td>
  </tr>
  <tr>
    <td><a href="media/library-dark.png"><img src="media/library-dark.png" alt="หน้าเพลย์ลิสต์ Uta Lune ธีมมืด" width="100%"></a></td>
    <td><a href="media/lyrics-dark.png"><img src="media/lyrics-dark.png" alt="หน้าเนื้อเพลงพร้อมคำอ่าน" width="100%"></a></td>
  </tr>
</table>

- **เบาและลื่นด้วย Rust + Tauri v2 + 🎮 โหมดเกม (Windows)** — ใช้ RAM เพียง ~40 MB มีเวที **Three.js Liquid GLSL Aurora 60fps** และปุ่ม **🎮 โหมดเกม (`G`)** ที่ปิด 3D, หยุด WASAPI 0%, ปิด DWM blur/animation, ลดการอัปเดต UI เหลือ 1Hz และลด Priority ฝั่ง UI เพื่อให้เล่นเกมได้ลื่นไม่แลคโดยเสียงเพลงยังชัดไม่สะดุด
- **เนื้อเพลง Apple Music Sing + คำอ่าน Romaji** — ดึงเนื้อจาก LRCLIB อัตโนมัติ พร้อมระบบสำรอง **ดึงซับ YouTube (CC) ภาษาต้นฉบับ**, **วางไฟล์ `.lrc` เอง**, และ **AI ถอดซับ Whisper GPU** (Windows)
- **คาราโอเกะ Pro + AI สตูดิโอ (GPU)** — ตัดเสียงร้องเรียลไทม์ 0–100%, ปรับคีย์ −6..+6 และแยกเสียงร้อง FLAC คู่ด้วย AI DirectML บน Windows
- **EQ 3 แบนด์สด + ปุ่มรีเซ็ต EQ + Sleep Timer** — ปรับฟังผลทันทีพร้อมตั้งเวลาปิดแบบค่อยๆ เฟดเสียง 8 วินาที
- **Floating Always-on-Top Mini Player (Windows)** — หน้าต่างลอยใสบนสุด มีโหมดการ์ดเต็ม/ย่อขนาดคงที่ คลื่นเสียงสด เนื้อเพลง+คำอ่าน และแถบเลื่อนเวลา
- **Android v2.1.0 โฉมใหม่ + AI แยกเสียงบนมือถือ** — Liquid Aurora 60fps + โบเก้ตามจังหวะเบส, ปกอัลบั้ม 3D 1:1, คลื่น 28 แท่ง + Dynamic AGC, **AI แยกเสียงร้อง (MDX-Net ONNX) บนมือถือโดยตรง** พร้อมปรับเสียงร้องไกด์ 0–100% + คีย์เพลง −6..+6 และแท่นควบคุมกระจกฝ้า เล่นปิดหน้าจอเสถียรด้วย Media3 ExoPlayer
- **ซิงก์เพลย์ลิสต์ข้ามเครื่อง** — เข้าสู่ระบบด้วย Google (ไม่บังคับ) เพื่อซิงก์เพลย์ลิสต์ระหว่าง Windows และ Android

<details>
<summary><strong>ดูธีมสว่าง</strong></summary>

<p><img src="media/library-light.png" alt="หน้าเพลย์ลิสต์ Uta Lune ธีมสว่าง" width="100%"></p>

</details>

## วิธีติดตั้ง

<details>
<summary><strong>ติดตั้งบน Windows (v2.3.0)</strong></summary>

1. [ดาวน์โหลด UtaLune-Setup-2.3.0.exe](https://github.com/RyuJirayu123/UtaLune/releases/download/windows-v2.3.0/UtaLune-Setup-2.3.0.exe) แล้วเปิดไฟล์
2. ทำตามหน้าต่างติดตั้ง (ติดตั้งแบบรายผู้ใช้ ไม่ต้องใช้สิทธิ์ Admin · ถอนการติดตั้งได้จาก Settings → Apps)
3. เปิด Uta Lune แล้วพิมพ์ชื่อเพลงหรือวางลิงก์ในช่องค้นหาด้านบน

> Windows SmartScreen อาจขึ้นเตือนเนื่องจากตัวติดตั้งโอเพนซอร์สยังไม่ได้ซื้อใบรับรองดิจิทัลเชิงพาณิชย์ → กด **More info → Run anyway**

</details>

<details>
<summary><strong>ติดตั้งบน Android (v2.1.0)</strong></summary>

1. [ดาวน์โหลด UtaLune-2.1.0.apk](https://github.com/RyuJirayu123/UtaLune/releases/download/android-v2.1.0/UtaLune-2.1.0.apk) บนมือถือ
2. เปิดไฟล์และอนุญาตการติดตั้งแอปจากแหล่งนี้
3. รุ่น 1.2.0 ขึ้นไปใช้ signing key เดียวกัน สามารถอัปเดตทับได้ทันทีโดยเพลย์ลิสต์ไม่หาย

</details>

## คีย์ลัดบน Windows

| คีย์ | การใช้งาน |
|---|---|
| `Space` | เล่น / หยุดชั่วคราว |
| `Ctrl + ← / →` | เพลงก่อนหน้า / ถัดไป |
| `Ctrl + K` | โฟกัสช่องค้นหา / วางลิงก์ |
| `Ctrl + F` | กรองเพลงในเพลย์ลิสต์ |
| `L` | เปิด / ปิดหน้าเนื้อเพลง |
| `M` | เปิดหน้าต่างลอย Mini Player |
| `G` | เปิด / ปิด โหมดเกม (ลดภาระ GPU & CPU) |
| `S` / `R` | สลับสุ่มเพลง / เล่นซ้ำ |

---

## ไลเซนส์และข้อจำกัดความรับผิดชอบ (License & Legal Notice)

- **สัญญาอนุญาตโอเพนซอร์ส:** เผยแพร่ภายใต้ **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)** สามารถตรวจสอบซอร์สโค้ดเต็มได้ที่ [RyuJirayu123/UtaLuna](https://github.com/RyuJirayu123/UtaLuna) และดูเครดิต/ซอร์สโค้ดต้นทางของส่วนประกอบภายนอก (`mpv`, `FFmpeg`, `yt-dlp`, `youtubedl-android`, ฟอนต์ OFL ฯลฯ) ได้ที่ [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)
- **การใช้งานเพื่อการศึกษาและส่วนบุคคลเท่านั้น:** แอปนี้แจกฟรี 100% ไม่แสวงหากำไร ไม่มีการเก็บค่าบริการหรือโฆษณา
- **ไม่เกี่ยวข้องกับบุคคลที่สาม:** โปรเจกต์นี้ไม่ได้มีส่วนเกี่ยวข้อง ได้รับการสนับสนุน หรือรับรองจาก Google LLC หรือ YouTube
- **ไม่จัดเก็บสื่อลิขสิทธิ์:** Uta Lune ไม่ได้โฮสต์หรือแจกจ่ายไฟล์เพลงหรือวิดีโอใดๆ เพลย์ลิสต์และแคชเก็บอยู่ในอุปกรณ์ของผู้ใช้เอง ผู้ใช้มีหน้าที่ใช้งานให้สอดคล้องกับกฎหมายและข้อกำหนดของบริการต้นทาง
- **การแจ้งลบ / ติดต่อ:** หากเจ้าของสิทธิ์พบเนื้อหาหรือส่วนใดที่ควรแก้ไขหรือลบออก สามารถแจ้งได้ที่ [GitHub Issues](https://github.com/RyuJirayu123/UtaLune/issues)

---

[ซอร์สโค้ด (UtaLuna)](https://github.com/RyuJirayu123/UtaLuna) · [อัปเดตล่าสุด](https://github.com/RyuJirayu123/UtaLune/releases/latest) · [LICENSE (GPL-3.0)](LICENSE) · [เครดิตส่วนประกอบภายนอก](THIRD-PARTY-NOTICES.txt)
