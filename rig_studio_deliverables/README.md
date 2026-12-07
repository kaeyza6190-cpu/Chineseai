# BAANNABUN Character Rig Studio (standalone)

Studio สำหรับ Rig ตัวละคร 2D แบบ 8 ทิศ (skeletal + mesh deformation) แยกจากตัวเกมหลัก ไม่ได้แก้ระบบเกมบ้านนาบุญ

## เปิดใช้งาน
เปิดผ่าน http(s) เท่านั้น เช่นรัน `python3 -m http.server 8000` ที่โฟลเดอร์บนสุดของ repo แล้วเปิดหน้าเหล่านี้:

| หน้า | URL |
|---|---|
| Studio | `http://localhost:8000/rig_studio/index.html` |
| Benchmark (มือถือ) | `http://localhost:8000/rig_studio/runtime.html` |
| ตัวอย่างใช้ Runtime | `http://localhost:8000/rig_studio/runtime_example.html` |
| Runtime package (แยกใช้ได้) | `rig_studio/runtime_pkg/` (index.html = benchmark, example.html = ตัวอย่าง) |

มือถือ Android: ดู [docs/MOBILE_GUIDE_TH.md](docs/MOBILE_GUIDE_TH.md)

ลิงก์ claude.ai (ส่วนตัว เฉพาะบัญชีเจ้าของ, สำเนา ณ commit 7b08b2f, **ยังไม่ได้ทดสอบบนมือถือ** และยังไม่ได้ยืนยันการวาดตัวละครในลิงก์ ดู TECHNICAL_REPORT ข้อจำกัด 11):
- Studio: https://claude.ai/artifact/2ecpBJ3HkxX6mcsoa3h4L1
- Benchmark: https://claude.ai/artifact/5edM4Tv4J1RtwqNfnbqMEt

## FINAL update (studio 1.1) · branch `character-rig-studio-v1` @ `722d9b4`
| ไฟล์ | เนื้อหา |
|---|---|
| [FINAL/USER_GUIDE_TH.md](FINAL/USER_GUIDE_TH.md) | คู่มือใช้งานภาษาไทย พร้อมภาพหน้าจอจริง (`FINAL/guide/`) |
| [FINAL/FEATURE_MATRIX.md](FINAL/FEATURE_MATRIX.md) | ตารางความสามารถ + สถานะทดสอบ |
| [FINAL/FINAL_QA_REPORT.md](FINAL/FINAL_QA_REPORT.md) | ผลทดสอบ A–F, ไฟล์เดียว, ZIP, ข้อจำกัด (ไม่ได้ทดสอบบนอุปกรณ์จริง) |
| [FINAL/CHANGELOG.md](FINAL/CHANGELOG.md) | สิ่งที่เพิ่ม/แก้ |
| [blueprint/PLAYER_01_SW_MASTER_PARTS_BLUEPRINT.png](blueprint/PLAYER_01_SW_MASTER_PARTS_BLUEPRINT.png) | Blueprint ชิ้นส่วน PLAYER_01 ทิศ SW |

ไฟล์ด้านล่างนี้เป็นของ checkpoint ก่อนหน้า (`a992178`) ยกเว้น ASSET_PRODUCTION_SPEC.md ที่อัปเดตเป็นฉบับ FINAL แล้ว

## เอกสาร
| ไฟล์ | เนื้อหา |
|---|---|
| [docs/TECHNICAL_REPORT.md](docs/TECHNICAL_REPORT.md) | รายงานทางเทคนิค, QA (PASS / PARTIAL / FAIL / NOT TESTED), ข้อจำกัด, benchmark |
| [docs/ASSET_PRODUCTION_SPEC.md](docs/ASSET_PRODUCTION_SPEC.md) | สเปกการวาด Asset แบบชิ้นส่วนแยก (ชื่อไฟล์, ทิศ, canvas, สัดส่วน, ข้อต่อ, รอยต่อ, manifest) |
| [docs/MOBILE_GUIDE_TH.md](docs/MOBILE_GUIDE_TH.md) | คู่มือมือถือ Android (ภาษาไทย) |
| [docs/REFERENCE_ANALYSIS.md](docs/REFERENCE_ANALYSIS.md) | การวิเคราะห์วิดีโอและ GIF Reference พร้อมค่าที่วัดได้ |
| `docs/previews/` | GIF 8 ทิศ (Idle / Walk / Run) เรนเดอร์จาก Rig จริง |
| `docs/bench/` | ผล benchmark แบบ headless (ไม่ใช่ผลมือถือ) |

## Assets
| โฟลเดอร์ | หมายเหตุ |
|---|---|
| `assets/original/` | ภาพต้นฉบับ (ไม่แก้ไข) |
| `assets/placeholder/PH01/` | ชุดทดสอบชิ้นส่วนแยก **PLACEHOLDER** ไม่ใช่ Final Art |

## ทดสอบ (headless Chromium, ไม่ใช่การทดสอบบนมือถือจริง)
`tests/rig_studio/t_*.js`: `node tests/rig_studio/<test>.js http://localhost:8000 <outDir>`
(ต้องมี Playwright; รันเซิร์ฟเวอร์ที่โฟลเดอร์บนสุดของ repo)

| เทสต์ | สิ่งที่ตรวจ |
|---|---|
| t_static, t_anim | rig engine, IK, walk/run (เท้าไม่ไถล) |
| t_layers, t_studio_layers | นำเข้าชิ้นส่วนแยก, แทนที่ชิ้น, undo, round trip |
| t_studio | ทุก workspace เปิดได้โดยไม่มี error |
| t_export | export ทุกแบบ, round trip, autosave |
| t_anim8 | 8 ทิศพร้อมกัน, overlays, key override/shared |
| t_mobile | UI สัมผัส (จำลอง) |
| t_runtime | benchmark page, package, example, pool, latency |
| t_tune, t_gif | วัดจังหวะเดิน/วิ่ง, เรนเดอร์ GIF |
