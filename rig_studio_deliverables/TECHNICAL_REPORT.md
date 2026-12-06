# รายงานทางเทคนิค: BAANNABUN Master 2D Rig Studio (Production Readiness & Mobile)

**Branch:** `character-rig-studio-v1` (แยกจากเกมหลัก ไม่ได้แก้ระบบเกมบ้านนาบุญ)

**สภาพแวดล้อมทดสอบ:** ทุกการทดสอบอัตโนมัติรันบน Chromium แบบ headless ใน cloud container โดยใช้ SwiftShader ซึ่งเป็น GPU แบบซอฟต์แวร์
- **ไม่มีผลใดในเอกสารนี้มาจาก Xiaomi 15 หรือ Android เครื่องจริง**
- ตัวเลข FPS จาก headless จำกัดด้วยการเรนเดอร์แบบซอฟต์แวร์ จึงไม่ใช้ประเมินความเร็วของมือถือ

---

## 1. โครงสร้าง

| ส่วน | ไฟล์ | หมายเหตุ |
|---|---|---|
| Runtime (ใช้ในเกม) | `src/runtime/rig-core.js`, `rig-gl.js`, `rig-runtime.js`, `zip.js` | ไม่มีโค้ด editor · ต้องใช้ WebGL2 · ใช้แยกได้ |
| Editor core | `src/editor/*.js` | นำเข้า, ประมวลผลภาพ, สร้าง Mesh/weights, สร้างแอนิเมชัน, ตรวจ Mesh |
| Studio UI | `src/studio/*.js`, `index.html` | 12 workspace, undo/redo, autosave |
| หน้าเสริม | `runtime.html`, `runtime_example.html` | benchmark มือถือ และตัวอย่างการใช้ API |
| Runtime package | `runtime_pkg/` | สร้างจากปุ่ม Export จริง (`tools/make_runtime_pkg.js`) |

**รูปแบบไฟล์ (มี format version ทุกไฟล์)**

| format | ใช้กับ |
|---|---|
| `baannabun.rig/1` | rig.json, project |
| `baannabun.layers/1` | ชุดชิ้นส่วนแยก |
| `baannabun.rigbench/1` | ผล benchmark |

## 2. Rig Engine

**โครงสร้างหลัก**
- 40 กระดูก มีเป้า IK สำหรับเท้า/มือ และกระดูก attach (ของในมือ, หมวก)
- Bind pose แยกต่อทิศ สร้างจากข้อต่อของแต่ละทิศ
- Mesh แต่ละชิ้นมี weights ได้หลายกระดูก (GPU skinning)

**IK สองแบบ**
- `bend`: ใช้ในมุมข้างและเฉียง
- `compress`: ใช้ในมุมหน้า/หลัง ขายุบได้ถึง 0.6 เท่า

**แอนิเมชันแบบ shared + override**
- track ร่วมใช้กับทุกทิศ
- `dirs.<ทิศ>` เป็น override เฉพาะทิศ
- ทดสอบใน `t_anim8.js`:
  - key แบบ override ที่ NE เปลี่ยนเฉพาะ NE
  - key ร่วมเปลี่ยนครบ 8 ทิศ
  - undo ได้ทั้งสองกรณี
- ทดสอบใน `t_studio_layers.js`: แก้ข้อต่อทิศ S แล้ว rebuild เฉพาะทิศนั้น อีก 7 ทิศ (bind, slots, mesh) ไม่เปลี่ยน

**ความสามารถอื่น**
- Draw order keys, attachment keys, IK mix keys, events

## 3. นำเข้าชิ้นส่วนแยก (Separated-part)

**รับไฟล์**
- PNG / WebP / JPG / ZIP / โฟลเดอร์ + manifest
- ตั้งชื่อตามทิศได้หลายแบบ, `directionMap`, `mirror`
- full-canvas หรือ trimmed + `offsets`

**สิ่งที่สร้างให้ต่อชิ้น**
- slot, กระดูก, weights ตามชนิดชิ้น, draw order ต่อทิศ, equipment จาก `@variant`

**ภาพต้นฉบับ**
- เก็บแบบไบต์ต่อไบต์ที่ `layers/<set>/…`
- เมื่อแทนที่ ภาพเดิมย้ายไป `.replaced/<เวลา>/`

**แทนที่ชิ้นเดียว**
- คงข้อต่อ, bind, draw order
- โอน weights ที่ระบายเองไปยัง Mesh ใหม่
- undo/redo ได้

**ปรับสัดส่วน (เช่น ขายาวขึ้น)** ทำได้โดยไม่ต้องสร้างโปรเจกต์ใหม่: ลากข้อต่อใน Skeleton แล้ว rebuild เฉพาะทิศ หรือแทนที่ภาพชิ้นนั้น

**ผลทดสอบ** (`t_layers.js`, `t_studio_layers.js`)
- PH01 331 ไฟล์ → 8 ทิศ, 11 equipment
  - ใช้เวลา 1.1–1.6 s (headless)
  - atlas 2048²
  - ไม่มีไฟล์ถูกข้าม
- Project ZIP round trip:
  - ภาพ 1150 ภาพ, ต่างกัน 0 พิกเซล
  - sources 334 ไฟล์, ต่างกัน 0
- Autosave → กู้คืน: ผ่าน

## 4. ความเนียนของข้อต่อ

**ค่าวัดรอยต่อ** วัดใน `t_layers.js`: walk/run, 8 ทิศ, 8 เฟส, ค่ามากสุด
- ค่านี้นับพิกเซลที่ไม่ทึบซึ่งมีพิกเซลทึบอยู่ทั้งสองฝั่งภายใน 2 px
- ค่านี้เป็นตัวชี้วัดแทน (proxy) ไม่ได้นับเฉพาะรอยแตก เพราะนับช่องแคบตามธรรมชาติด้วย เช่น ช่องระหว่างแขนกับลำตัว หรือระหว่างขา

| Template | walk | run | สาเหตุหลัก |
|---|---|---|---|
| player (ตัดอัตโนมัติจากภาพ 8 ทิศ) | 263–429 | 298–385 | **ประเภท A:** ส่วนที่ถูกบัง (ขาไกล, กางเกงใต้ขาใกล้) ไม่มีในต้นฉบับ จึงเห็นรอยขาดของกางเกงในทิศ W/E และเศษเส้นขอบรอบมือ |
| ph01 (ชิ้นส่วนแยกตามสเปก, Placeholder) | 41–113 | 30–83 | ส่วนใหญ่เป็นช่องแคบตามธรรมชาติ |

- ชิ้นส่วนแยกตามสเปกลดค่าลง 4–8 เท่าโดยไม่ต้องแก้ engine ซึ่งยืนยันว่าปัญหาหลักของ player เป็นประเภท A ไม่ใช่ B
- **เครื่องมือตรวจ**
  - "ตรวจการบิดเบี้ยว" ในหน้า Mesh ตรวจสามเหลี่ยมพลิก/ยุบ/ยืดเกินทุก clip ทุกทิศ
  - overlay Mesh และเส้นทางเท้า/มือในหน้า Animation

## 5. Idle / Walk / Run

เทียบกับ GIF ของเจ้าของ (ดู REFERENCE_ANALYSIS.md) วัดซ้ำรอบนี้ด้วย `t_tune.js`:

| คลิป | ความยาวรอบ | หัวโยก (% ความสูง) 8 ทิศ | เท้าที่รับน้ำหนักไถล | ขายืดเกิน |
|---|---|---|---|---|
| walk | 1.10 s (GIF 1.12) | 3.03–3.34% (GIF ≈ 3.3%) | ≤ 0.01 px | 0 |
| run | 0.85 s (GIF 0.86) | 4.87–5.57% (GIF ≈ 5.5%) มีช่วงลอยตัว | ≤ 0.03 px | 0 |
| idle | หายใจ ≈ 1 px | | | |

**การทำงานของคลิป**
- ความเร็วเคลื่อนที่ได้จากคลิปเอง: walk 47–82 px/s, run 129–224 px/s ตามทิศบนจอ isometric
- คลิปเพิ่มได้ใน Animation (ปุ่มสร้าง clip และ keyframe) โดยใช้โครงสร้างเดียวกัน

**ภาพตัวอย่าง** `docs/previews/player/` และ `docs/previews/ph01_placeholder/` (GIF 8 ทิศ เรนเดอร์จาก Rig จริง)
- ไม่ได้เล่น sprite sheet แล้วเรียกว่า skeletal animation
- Baked sprite sheet เป็นเพียงตัวเลือกส่งออก

## 6. Animation Editor

**มีแล้ว**
- timeline / dope sheet / curve
- หมุน, ย้าย, ย่อขยายด้วย gizmo (รองรับนิ้ว, dead zone)
- auto-key, easing 6 แบบ, copy/paste pose, pose library
- events, draw order keys, attachment keys, IK mix keys
- shared / override ต่อทิศ, onion skin, stepped preview, undo/redo

**เพิ่มในรอบนี้**
- **"8 ทิศพร้อมกัน":** ตัวเล็ก 8 ทิศข้างตัวที่กำลังแก้ ใช้ clip และเวลาเดียวกัน
  - ท่าที่ยังไม่ key แสดงทุกทิศ หรือเฉพาะทิศเมื่อเปิด override
  - แตะตัวเล็กเพื่อสลับทิศ
- **Overlay เปิด/ปิดได้:** โครงกระดูก, Mesh (CPU skinning แบบเดียวกับ GPU), เส้นพื้น/root, เส้นทางเท้า/มือตลอดทั้ง clip

## 7. Customization

**ทำงานแล้ว**
- equipment ต่อ slot: player 18 รายการ, ph01 11 รายการ
- เปลี่ยนสีด้วย mask atlas, สีหน้า, กะพริบตา, พูด
- appearance JSON แบบย่อสำหรับเครือข่าย

**หัวโล้น (ตามจริง)**
- **player:** ตัวเลือก "หัวโล้น (ศีรษะสร้างเติม)" สร้างหนังศีรษะใต้ผมด้วยการเติมภาพ (inpaint) จากภาพหน้า **ไม่ได้เปลี่ยนสีผมเป็นสีผิว**
  - แต่ก็ **ไม่ใช่ศีรษะล้านที่สมบูรณ์** ระบบจึงติดป้าย Missing Artwork ไว้
  - ศีรษะล้านจริงต้องใช้ภาพ `head` ที่วาดหนังศีรษะเต็มใบ (ดู ASSET_PRODUCTION_SPEC.md ข้อ 4 และ 6)
- **ph01:** ศีรษะวาดเต็มใบ จึงถอดผมได้จริง แต่เป็นภาพ Placeholder

## 8. มือถือ (ดู MOBILE_GUIDE_TH.md)

**ทำแล้ว**
- แนวนอนเป็นหลัก, แนวตั้งใช้ได้, ซ่อน/แสดงแผงและ timeline, เต็มจอ + ล็อกแนวนอน
- pinch / pan, นิ้วที่สองยกเลิกเครื่องมือ, gizmo ขนาดนิ้ว
- ระบาย weights ด้วยนิ้ว, scrub timeline, ปุ่ม undo บนจอ
- ปิดท่าทางของเบราว์เซอร์, UI ภาษาไทย
- ตัวเลือกไฟล์ Android (หลายไฟล์, ZIP)
- บันทึกอัตโนมัติใน IndexedDB + กู้คืน, เตือนพื้นที่ใกล้เต็ม, บันทึก/เปิด Project ZIP
- ไม่พึ่ง File System Access API (ใช้ `<input type=file>` และการดาวน์โหลดปกติ)

**ทดสอบแล้ว** (`t_mobile.js`, จำลองการสัมผัสด้วย CDP, 915×412 และ 412×915)
- ปุ่มสลับ, pinch / pan (หน้าเว็บไม่ซูม)
- หมุนกระดูกด้วยนิ้ว + key + undo
- scrub, ระบาย weights + undo, ลากข้อต่อ + undo
- ไม่มีการล้นแนวนอน

**ผลบน http ธรรมดาที่ไม่ใช่ localhost**
- autosave ทำงาน
- เบราว์เซอร์ไม่ให้ค่าพื้นที่ว่างและ clipboard ดูวิธีเปิดที่แนะนำใน MOBILE_GUIDE_TH.md

## 9. ประสิทธิภาพ Runtime

**การออกแบบ**
- Atlas ต่อ template (base + mask สำหรับเปลี่ยนสี)
- 1 draw call ต่อตัวละคร (รวมทุกชิ้นของตัวนั้น)
- Pool ตัวละคร (spawn/despawn ใช้ซ้ำ)
- Culling: ตัวนอกจอยังเดินนาฬิกา animation แต่ไม่คำนวณท่าและไม่วาด
- LOD: ตัวที่ตั้ง `lod = 1` คำนวณท่าครึ่งอัตรา (15 Hz เมื่อ anim 30 Hz) · ใน benchmark ตั้งให้ 1 ใน 3 ตัว เพื่อจำลองตัวที่อยู่ไกล ยังไม่ได้เลือกตามระยะจริง
- อัตรา animation แยกจาก FPS จอ (10/15/30/60 Hz)
- ปรับ DPR และความละเอียดเรนเดอร์ได้
- `rt.dispose()` คืน GPU resource

**Benchmark** (`runtime.html`, headless SwiftShader, 4 cores, 915×412, DPR 1, anim 30 Hz, LOD + culling + network sim)
- ค่าวัดเป็นของ **คอนเทนเนอร์ทดสอบ ไม่ใช่มือถือ**
- ไฟล์ผล: `docs/bench/headless_swiftshader_runtime_test.json`

| ตัว | FPS | 1% low | frame avg / P95 (ms) | JS CPU (ms) | animation (ms) | draws | triangles |
|---|---|---|---|---|---|---|---|
| 1 | 60.0 | 59.5 | 16.7 / 16.7 | 0.26 | 0.04 | 1 | 1,014 |
| 15 | 23.7 | 20 | 42.2 / 50.1 | 0.76 | 0.27 | 15 | 24,856 |
| 30 | 16.7 | 12 | 60.0 / 83.3 | 1.25 | 0.57 | 30 | 49,797 |
| 50 | 11.0 | 10 | 90.6 / 100 | 2.24 | 1.23 | 50 | 82,138 |
| 100 | 10.0 | 10 | 100 / 100 | 3.91 | 2.31 | 100 | 163,474 |

**การอ่านผล**
- **CPU ฝั่ง JS** (animation + IK + ส่งข้อมูล) ใช้ 3.9 ms ต่อเฟรมที่ 100 ตัว บนคอนเทนเนอร์นี้
- **FPS ที่ต่ำ** มาจากการเรนเดอร์ด้วยซอฟต์แวร์ (SwiftShader) เป็นหลัก
- **GPU time ไม่ได้วัด** เพราะไม่มี GPU timer
- **ค่าประมาณ (ไม่ได้วัดตรง)**
  - texture ≈ 75 MB (2 templates × atlas 2048² × base + mask)
  - network จำลอง ≈ 160 B/s ต่อตัวที่ 10 Hz
- heap ที่ headless รายงานเป็นค่าหยาบ (23.4 MB คงที่) จึงไม่ควรใช้เปรียบเทียบ
- **ผลบน Xiaomi 15: ยังไม่มี** ต้องเปิด `runtime.html` บนเครื่องแล้วกด "คัดลอกผล"

## 10. ข้อมูลออนไลน์ (เบื้องต้น)

| ข้อมูล | ส่งเมื่อ | รูปแบบ |
|---|---|---|
| template + appearance + equipment + สีหน้า | ครั้งเดียวตอนเข้า / เมื่อเปลี่ยน | `encodeAppearance` เช่น `{"t":"player","e":{"hat":"hat.cap"},"c":{"top":"aa3322"}}` (เก็บเฉพาะค่าที่ต่างจาก preset) |
| ทิศ, ท่า, เฟส, ตำแหน่ง, flags | ทุก tick | `[id, dir 0-7, anim, phase 0-255, x, y, flags]` |
| timestamp | ทุก tick | `encodeTick(t, states)` = `{t, s:[…]}` |

**การรับฝั่งผู้รับ:** `tickAge` → `applyState(ch, state, age)` → `netSmooth`
- เฟสและตำแหน่งถูกเลื่อนไปข้างหน้าตาม age
- แก้เฟสเฉพาะเมื่อคลาดเกิน 1/8 รอบ เพื่อให้เคลื่อนไหวลื่น

**ทดสอบในหน้าเดียว** (latency จำลอง 200 ms ± 20%)
- ความคลาดเฟสกลาง 0.06–0.08 s เมื่อใช้ timestamp เทียบกับ 0.22–0.24 s เมื่อไม่ใช้
- **เป็นการจำลองเบื้องต้นเท่านั้น:** ไม่มี socket, ไม่มี packet loss, ไม่มีการ sync นาฬิกาจริง **ไม่ใช่ระบบ multiplayer ที่ทดสอบแล้ว**

## 11. บันทึก / ส่งออก

| ไฟล์ | สถานะ |
|---|---|
| Project ZIP (แก้ไขต่อได้) | ทำแล้ว, round-trip ไม่สูญเสีย (0 พิกเซลต่าง) |
| Runtime package | rig.json + atlas + mask + JSON + runtime JS + index.html (benchmark) + example.html + README |
| JSON แยก | Skeleton / Animations / Skins / Equipment / Appearance preset |
| Atlas | PNG + mask + JSON ต่อ template |
| ชิ้นส่วน PNG (ZIP), ชุดชิ้นส่วนแยก ZIP | ทำแล้ว |
| Baked sprite sheet | ทางเลือกเสริม |

**ตัวอย่างใน example.html:** load, เปลี่ยนท่า, เปลี่ยนทิศ, เปลี่ยนชุด/สี/สีหน้า, สลับ template (pool), network tick

---

## 12. QA

### ก. Engine ทำงานถูกต้อง (ตรวจอัตโนมัติบน headless desktop)

| รายการ | สถานะ | หลักฐาน |
|---|---|---|
| Skinning, IK, bind pose ต่อทิศ, draw order | PASS | t_static, t_anim |
| นำเข้าชิ้นส่วนแยก 8 ทิศ + manifest + mirror + offsets | PASS | t_layers, t_studio_layers |
| แทนที่ชิ้นเดียวโดยคง rig / order / weights ที่ระบาย + undo | PASS | t_studio_layers |
| แก้ข้อต่อทิศเดียวไม่กระทบทิศอื่น | PASS | t_studio_layers (`otherDirsUnchanged`) |
| key แบบ override / shared แยกทิศถูกต้อง + undo | PASS | t_anim8 |
| walk/run: เท้าไม่ไถล (≤ 0.03 px), ขาไม่ยืดเกิน, จังหวะใกล้ GIF | PASS | t_anim, t_tune |
| 8 ทิศพร้อมกัน + overlays | PASS | t_anim8 |
| Project ZIP round-trip ไม่สูญเสีย, autosave/กู้คืน | PASS | t_export, t_studio_layers |
| Runtime package, benchmark page, example, pool | PASS | t_runtime |
| ทุก workspace เปิดได้โดยไม่มี error | PASS | t_studio |
| UI สัมผัส (จำลอง) แนวนอน/แนวตั้ง | PASS (จำลองเท่านั้น) | t_mobile |
| เปิดผ่าน http ธรรมดา (LAN): autosave ทำงาน | PASS | ทดสอบด้วยสคริปต์ |

### ข. คุณภาพภาพ: รอ Final Asset

| รายการ | สถานะ | หมายเหตุ |
|---|---|---|
| รอยต่อของ player ที่ตัดอัตโนมัติ (กางเกง W/E, เศษเส้นขอบมือ) | **FAIL** (ประเภท A) | แก้ไม่ได้ด้วยการตัดภาพ ต้องใช้ Asset แยกชิ้น |
| รอยต่อเมื่อใช้ชิ้นส่วนตามสเปก | PARTIAL | PH01 ลดลง 4–8 เท่า แต่เป็นภาพ Placeholder ต้องตรวจซ้ำกับ Final Art |
| ความสวยของท่า Idle/Walk/Run เมื่อดูด้วยตา | PARTIAL | ตัวเลขตรงกับ Reference แต่การตัดสินด้วยตายังต้องทำกับ Final Art |
| หัวโล้น player | PARTIAL | สร้างเติม (Missing Artwork) ไม่ใช่ภาพจริง |
| ชุด/ทรงผมจำนวนมาก | NOT TESTED | อยู่นอกขอบเขต มีเฉพาะชุดทดสอบ |

### ค. ทดสอบบนมือถือจริง: ยังไม่ได้ทำ

| รายการ | สถานะ |
|---|---|
| Studio บน Xiaomi 15 / Android Chrome จริง (สัมผัส, ตัวเลือกไฟล์, ZIP, เต็มจอ, ล็อกแนวนอน) | NOT TESTED |
| Benchmark 1/15/30/50/100 บน Xiaomi 15 | NOT TESTED |
| GPU time, ความร้อน, แบตเตอรี่ | NOT TESTED |
| พื้นที่เก็บข้อมูล/โควตาบนเครื่องจริง | NOT TESTED |
| Multiplayer จริงผ่านเครือข่าย | NOT TESTED (มีเพียงการจำลองเบื้องต้น) |
| ลิงก์ claude.ai (Studio / Benchmark) วาดตัวละครได้ | NOT TESTED (ตรวจในกรอบ viewer ที่ปิด WebGL: หน้าเริ่มทำงานและ UI ครบ แต่ไม่เห็นการวาด) |

## 13. ข้อจำกัด

1. **player ที่ตัดอัตโนมัติ** มีรอยขาดและเศษเส้นขอบเมื่อเคลื่อนไหว (ประเภท A) การตัดภาพอัตโนมัติกู้ส่วนที่ไม่ปรากฏในต้นฉบับไม่ได้
2. **ไม่มีศีรษะล้านจริงสำหรับ player** มีเพียงแบบสร้างเติมที่ติดป้าย Missing Artwork
3. **PH01 เป็น Placeholder** ใช้ทดสอบโครงสร้างและ engine เท่านั้น
4. **ยังไม่ได้ทดสอบบน Xiaomi 15 หรือ Android จริง** ผลทั้งหมดเป็น headless desktop
5. **GPU time ไม่ได้วัด** heap จาก headless เป็นค่าหยาบ
6. **Texture ≈ 37 MB ต่อ template** (atlas 2048² + mask) บนมือถือที่มีหลาย template ควรพิจารณาลดขนาดหรือบีบอัด texture ซึ่งยังไม่ได้ทำ (ระบบไม่ลดความละเอียดเองโดยไม่แจ้ง)
7. **1 draw call ต่อตัวละคร** ยังไม่ได้รวมหลายตัวละครเป็น draw call เดียว (instancing)
8. **Network** เป็นรูปแบบข้อมูลและการจำลองเบื้องต้น ไม่ใช่ระบบ multiplayer
9. **ต้องใช้ WebGL2** ยังไม่มีทางเลือกสำรองเป็น WebGL1 · LOD ยังไม่ได้เลือกตามระยะจากกล้องจริง
10. **NPC ผู้สูงอายุพักไว้ตามคำสั่ง** ไฟล์ยังอยู่ แต่เปิดเฉพาะเมื่อใช้ `?elder=1`
11. **Hosting:** GitHub Pages ใช้ไม่ได้ (repo เป็น private) จึงเผยแพร่เป็น claude.ai artifact ส่วนตัว (เปิดได้เฉพาะบัญชีเจ้าของ):
    - Studio: https://claude.ai/artifact/2ecpBJ3HkxX6mcsoa3h4L1
    - Benchmark: https://claude.ai/artifact/5edM4Tv4J1RtwqNfnbqMEt
    
    เป็นสำเนาของ `rig_studio/` (Studio) และ `rig_studio/runtime_pkg/` (Benchmark) ณ commit 7b08b2f ไม่อัปเดตตาม repo เอง · ผลตรวจ: เปิดในกรอบ viewer แบบ headless ที่**ปิด WebGL** หน้าเริ่มทำงาน โหลด module และไฟล์ของตัวเองได้ UI แสดงครบ แต่ renderer หยุดที่ "WebGL2 not available" จึง**ยังไม่ได้ยืนยันว่าวาดตัวละครได้ในลิงก์** (NOT TESTED) · ในกรอบนี้ดาวน์โหลดต้องผ่านการยืนยัน, IndexedDB/เต็มจอ/ประมาณพื้นที่อาจใช้ไม่ได้ · ถ้าลิงก์ใช้ไม่ได้ ให้ใช้วิธี B ใน MOBILE_GUIDE_TH.md ข้อ 1
