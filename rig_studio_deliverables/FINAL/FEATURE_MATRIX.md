# FEATURE MATRIX · Baannabun Rig Studio FINAL

**สถานะงาน**: EXISTING = มีก่อน FINAL update · IMPLEMENTED = ทำใน FINAL update · PARTIAL = ทำได้บางส่วน · NOT IMPLEMENTED = ยังไม่มี
**ผลทดสอบ**: PASS · PARTIAL · FAIL · NOT TESTED

ทุก PASS มาจากการทดสอบอัตโนมัติใน Chromium headless + WebGL software (SwiftShader) บน Linux desktop
**ไม่ใช่การทดสอบบนอุปกรณ์จริง** · หลักฐาน: `tests/rig_studio/t_final_e2e.js` (กลุ่ม A–E, T), `t_oldproject.js`, และชุดทดสอบเดิม 10 ชุด (F) — ตัวเลขอยู่ใน `FINAL_QA_REPORT.md`

## §2 Smart Asset Import
| ความสามารถ | สถานะงาน | ผลทดสอบ | หมายเหตุ |
|---|---|---|---|
| เปิด PNG | IMPLEMENTED | PASS | A, B |
| เปิด WebP / JPG | IMPLEMENTED | NOT TESTED | ถอดรหัสด้วยเบราว์เซอร์ |
| ภาพพื้นสีเรียบ | IMPLEMENTED | PASS | ประมาณสีพื้นได้ (196,228,180) ตรงกับไฟล์ |
| ภาพพื้นโปร่งใส | IMPLEMENTED | NOT TESTED | |
| ภาพหลายชิ้นในไฟล์เดียว | IMPLEMENTED | PASS | ตรวจพบอัตโนมัติ 33/34 (ปากเล็กกว่าค่าต่ำสุด) · บันทึกครบ 34 ด้วยกรอบ |
| Sprite sheet 8 ทิศ → template | EXISTING | PASS | t_studio, t_static |
| ภาพตัวละครทั้งตัว → ตัดอัตโนมัติ | EXISTING | PASS | ส่วนที่ถูกบังไม่ถูกกู้คืน: ใช้ภาพแทน + บันทึก "Missing Artwork" |
| ZIP + manifest (layer set) | EXISTING | PASS | t_layers, t_studio_layers |
| ZIP ในแท็บนำเข้า | IMPLEMENTED | NOT TESTED | |
| เปิดหลายไฟล์พร้อมกัน | IMPLEMENTED | PASS | T.batch_open_two_files |
| ตรวจหาชิ้นส่วนอัตโนมัติ | IMPLEMENTED | PASS | |
| คลิกเลือกชิ้น | IMPLEMENTED | PASS | |
| กรอบเลือก (เมาส์) | IMPLEMENTED | PASS | |
| Lasso (เมาส์) | IMPLEMENTED | PASS | |
| ไม้กายสิทธิ์ (เมาส์) | IMPLEMENTED | PASS | |
| รวม/ลบ/ตัดกันการเลือก | IMPLEMENTED | PASS | แก้ว = ตัวแก้ว + หูจับ ด้วย "เพิ่ม" |
| ดูดสีพื้นหลัง (เครื่องมือ) | IMPLEMENTED | NOT TESTED | การประมาณสีอัตโนมัติ PASS |
| ปรับ tolerance | IMPLEMENTED | NOT TESTED | ใช้ค่าเริ่มต้น 32 ในการทดสอบ |
| ลบพื้นหลังจากขอบ / ทั้งภาพ | IMPLEMENTED | PASS | |
| Defringe | IMPLEMENTED | PARTIAL | ทำงาน แต่ที่หดขอบ 0 px ยังเห็นขอบสีพื้นจาง ๆ บนเสื้อขาว |
| ครอบตัดเอง (เมาส์) + ย้อนกลับ | IMPLEMENTED | PASS | |
| ครอบตัดอัตโนมัติ | IMPLEMENTED | NOT TESTED | |
| ยางลบ / คืนพิกเซล (เมาส์) | IMPLEMENTED | PASS | ย้อนกลับ 2 ขั้นได้ภาพเดิมตรงทุกพิกเซล |
| ดูบนหมากรุก / ขาว / ดำ | IMPLEMENTED | PASS | ภาพหน้าจอ B0 |
| บันทึกเข้าคลัง (ชื่อ ชนิด ทิศ) | IMPLEMENTED | PASS | ขนาดเท่าต้นฉบับ 34/34 |
| ไม่ทำลายต้นฉบับ | IMPLEMENTED | PASS | เก็บ `sources/import/…` · round-trip 0 ภาพต่าง |
| ประมวลผลในเครื่องเท่านั้น | IMPLEMENTED | PASS | ไม่มีการเรียกเครือข่าย (ดู §18) |

## §3 Parts Editor (แท็บ ชิ้นส่วน/Attachment)
| ความสามารถ | สถานะงาน | ผลทดสอบ | หมายเหตุ |
|---|---|---|---|
| ย้าย X/Y · หมุน · ย่อขยาย XY | IMPLEMENTED | PASS | ไม่แก้พิกเซล (UV ต่อ vertex) |
| กลับด้าน | IMPLEMENTED | PASS | กลับแล้วกลับคืนตรง 0 px |
| Pivot | IMPLEMENTED | PASS | ย้าย pivot ภาพไม่ขยับ · หมุนรอบ pivot ใหม่ คลาด 0.0005 px |
| ค่าตัวเลข | IMPLEMENTED | PARTIAL | ฟังก์ชันเดียวกับที่ทดสอบ · ช่องกรอกไม่ได้ทดสอบด้วยการพิมพ์ |
| Handle บนภาพ (เมาส์/สัมผัส) | IMPLEMENTED | NOT TESTED | |
| Snap / grid | IMPLEMENTED | NOT TESTED | |
| ความทึบ / สี / ความสว่าง / ความอิ่ม | IMPLEMENTED | PASS | เก็บต้นฉบับ `orig/…` · ตรวจค่าพิกเซลตรงสูตร · ค่านอกช่วงถูกจำกัด |
| ครอบตัด / ลบ-คืนพิกเซลของชิ้นในตัวละคร | PARTIAL | NOT TESTED | ทำในแท็บนำเข้าแล้ว `อัปเดตจากคลัง` |
| ทำซ้ำ / ลบ / เปลี่ยนชื่อ slot | IMPLEMENTED | PASS | เปลี่ยนชื่อแล้ว key animation ตามไปด้วย (ถ้าไม่ใช้ร่วมกับ template อื่น) |
| แทนที่ภาพ | EXISTING + IMPLEMENTED | PASS (EXISTING) | t_studio_layers · ในคลัง: NOT TESTED |
| รีเซ็ต transform | IMPLEMENTED | NOT TESTED | |
| ล็อก / ซ่อน | IMPLEMENTED | PASS | |
| ลำดับวาด | IMPLEMENTED | PASS | |
| กลุ่ม / เลือกหลายชิ้น | IMPLEMENTED | PASS | ย้ายกลุ่ม 2 ชิ้น |
| แก้ใน Bind Pose แยกจาก Animation | IMPLEMENTED | PASS | |
| เตือนเมื่อ rig อาจเสีย | IMPLEMENTED | NOT TESTED | |

## §4 Open Asset & Attachment
| ความสามารถ | สถานะงาน | ผลทดสอบ | หมายเหตุ |
|---|---|---|---|
| ชนิด asset กำหนดเอง | IMPLEMENTED | NOT TESTED | |
| slot ใหม่ + กระดูกแม่ + กระดูกของตัวเอง | IMPLEMENTED | PASS | หมวกตามหัวคงที่ใน idle/walk/run |
| rigid / mesh | IMPLEMENTED | PASS (rigid) · NOT TESTED (mesh) | |
| แสดงเสมอ / Equipment + ซ่อนชิ้นที่ถูกบัง | IMPLEMENTED | PASS | |
| ใช้กับทิศนี้ / คัดลอกไปทิศอื่น (mirror เมื่อเลือก) | IMPLEMENTED | PASS (ทิศนี้) · NOT TESTED (คัดลอก) | อีก 7 ทิศไม่เปลี่ยน |
| สลับ attachment ตามเวลา (หยิบแก้ว) | EXISTING (key) + IMPLEMENTED (slot ใหม่) | PASS | t=0.2 แก้วบนโต๊ะ · t=0.7 แก้วในมือ |
| asset ใหม่ไม่ทำให้ animation เดิมเสีย | IMPLEMENTED | PASS | ชุดทดสอบเดิมผลตรงกับ commit ก่อนหน้า |
| tint / override ต่อทิศ / compatibility ต่อ asset | PARTIAL | NOT TESTED | tint ผ่านสี; ไม่มีตารางความเข้ากันได้ต่อ asset |

## §5 Asset Library
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| thumbnail · ค้นหา · กรอง · หมวด · แท็ก · เปลี่ยนชื่อ | IMPLEMENTED | PARTIAL (บันทึกพร้อมชื่อ/ชนิด/ทิศ PASS · ค้นหา/กรองไม่ได้ทดสอบ) |
| ทำสำเนา · ลบ (เตือน + where-used) | IMPLEMENTED | NOT TESTED |
| ส่งออก / นำเข้า ZIP | IMPLEMENTED | PASS (หลังแก้บั๊กไฟล์เสีย) |
| คงความละเอียด / เตือนก่อน resample | IMPLEMENTED | PASS (ขนาดตรง) |

## §6 Characters & Templates
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| ตัวละครใหม่จากชิ้นส่วน (Assemble) | IMPLEMENTED | PASS |
| ตัวละครใหม่จาก sheet 8 ทิศ | EXISTING | PASS |
| ทำสำเนา template | IMPLEMENTED | PASS |
| ส่งออก / นำเข้า template + ตรวจความเข้ากันได้ | IMPLEMENTED | PASS (weights ตรงกัน · ปฏิเสธกระดูกที่ไม่มีโดยไม่เปลี่ยนอะไร) |
| เปลี่ยนชื่อ · ลบ · หลายตัวละคร · ใช้ skeleton/animation ร่วม | EXISTING | PASS |
| โปรเจกต์เปล่าไม่มี template เลย | NOT IMPLEMENTED | — (เริ่มจาก PLAYER_01 แล้วสร้างตัวใหม่) |
| retarget animation ข้ามโครงกระดูกต่างกัน | NOT IMPLEMENTED | — (ใช้ skeleton ร่วมกันทั้งโปรเจกต์) |

## §7 Skeleton · §8 Mesh & Weights (มีก่อนแล้ว ไม่ได้แก้ใน FINAL)
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| ลากข้อต่อ · เพิ่ม/ลบ/เปลี่ยนชื่อกระดูก · ล็อกความยาว · แยกทิศ | EXISTING | PASS (ชุดทดสอบเดิม) |
| IK (constraint + mix key) · ปิด IK เป็นช่วง | EXISTING + IMPLEMENTED | PASS |
| Foot lock / hand lock แบบเครื่องมือเฉพาะ | PARTIAL | NOT TESTED (ใช้ key เป้า IK เท้า/มือแทน) |
| ขีดจำกัดการหมุน · pin ในโครงกระดูก | NOT IMPLEMENTED | — |
| Auto mesh · vertex spacing · subdivide · ลด mesh · ตรวจ mesh | EXISTING | PASS (ชุดทดสอบเดิม) |
| Weight paint · normalize · หมุด · มุมมองสีน้ำหนัก | EXISTING | PASS (ชุดทดสอบเดิม) |
| คัดลอก/วาง weights · bend test · local warp | NOT IMPLEMENTED | — |

## §9 Animation Editor
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| clip ใหม่/ทำซ้ำ/ลบ · ความยาว · วนซ้ำ · ความเร็ว · events · transitions | EXISTING | PASS |
| Ping-pong · FPS · นำเข้า/ส่งออก clip JSON | IMPLEMENTED | PASS (ping-pong สมมาตร) · NOT TESTED (นำเข้า clip) |
| ตั้ง key / auto-key / ลบ / easing / curve | EXISTING | PASS |
| key ก่อน/ถัดไป · ทีละเฟรม | IMPLEMENTED | PASS |
| คัดลอก/วาง/ย้าย key หลายตัว | IMPLEMENTED | PASS |
| แทรกเวลา · ลบช่วง · ยืด · ความเร็วเฉพาะช่วง | IMPLEMENTED | PASS |
| คัดลอกท่าทั้งตัว / เฉพาะกระดูก · คลังท่า | EXISTING + IMPLEMENTED | PARTIAL (ทั้งตัว EXISTING PASS · เฉพาะกระดูก NOT TESTED) |
| Onion skin · undo/redo | EXISTING | PASS |
| track กระดูก/IK/attachment/ลำดับวาด/สีหน้า | EXISTING | PASS |
| แก้เฉพาะ SW แล้วอีก 7 ทิศไม่เปลี่ยน | EXISTING + IMPLEMENTED | PASS |
| แก้ key หนึ่งไม่เปลี่ยน key อื่น | EXISTING | PASS |
| Blending ระหว่าง clip (crossfade) | EXISTING | PASS |
| Blend tree / layer animation | NOT IMPLEMENTED | — |

## §10 Preview & Motion Analysis
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| 8 ทิศพร้อมกัน · เดินทดสอบเปลี่ยนทิศระหว่างเดิน · ตารางพื้น · เต็มจอ · stress test | EXISTING | PASS |
| บอกทิศที่ไม่มีภาพ | IMPLEMENTED | PASS (ภาพหน้าจอ) |
| ความเร็วเล่น ×0.25–×2 · onion · เส้นพื้น/root · เส้นทางเท้า/มือ | EXISTING | PASS |
| เปรียบเทียบ 2 clip / 2 ตัวละคร เคียงกัน | PARTIAL | — (มุมมอง "ทุก template" แสดงหลายตัวพร้อมกัน) |
| GIF อ้างอิงซ้อน + ปรับความเร็ว | NOT IMPLEMENTED | — |
| ขนาดจริงในเกม (1:1) | NOT IMPLEMENTED | — |

## §11 8 ทิศ
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| แก้ต่อทิศ · override animation ต่อทิศ · คัดลอก override ไปทิศที่เลือก | EXISTING + IMPLEMENTED | PASS / NOT TESTED (คัดลอก) |
| คัดลอกชิ้นส่วนไปทิศอื่น · mirror เฉพาะเมื่อเลือก | IMPLEMENTED | NOT TESTED |
| ตรวจ asset ที่ขาดต่อทิศ | PARTIAL | PASS (มุมมอง 8 ทิศเขียนกำกับ) |

## §12 Face / Customization
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| สีหน้า · กะพริบตา · ปาก/พูด · ทิศการมอง | EXISTING | PASS |
| เปลี่ยนชุด/อุปกรณ์ด้วยภาพจริง (equipment) | EXISTING + IMPLEMENTED | PASS |
| สีหน้าที่ไม่มีภาพปาก → ใช้ปากปกติ | IMPLEMENTED (แก้บั๊ก) | PASS |
| ศีรษะล้านจากภาพจริง | NOT IMPLEMENTED | — (ไม่มีภาพศีรษะล้านจริง; ไม่ทำด้วยการเปลี่ยนสีผม) |

## §13 Blueprint ในโปรแกรม
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| PNG มีคำอธิบาย · PNG ล้วน · แผ่นรวมชิ้น · PNG แยกทุกชิ้น · manifest · ZIP | IMPLEMENTED | PASS |
| ป้าย measured / estimated / placeholder | IMPLEMENTED | PASS |
| นำ layers/ กลับเข้าเป็นตัวละคร | IMPLEMENTED | PASS (34/34 หลังแก้ชื่อไฟล์) |

## §14 Project Management
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| ใหม่ · เปิด · บันทึก · บันทึกเป็น · ทำสำเนา · ZIP | EXISTING + IMPLEMENTED | PASS |
| บันทึกอัตโนมัติ · กู้คืน | EXISTING | PASS (ชุดทดสอบเดิม) |
| สำรอง 6 ชุด · เปิดโปรเจกต์รุ่นเก่า (สำรองก่อนแปลง) | IMPLEMENTED | PASS (ดู t_oldproject) |
| ตัวบอก "ยังไม่บันทึก" · เตือนก่อนปิด/ก่อนลบ | IMPLEMENTED | PARTIAL (ตัวบอก PASS · เตือนก่อนปิดหน้า NOT TESTED) |
| เปิดแล้วบันทึกซ้ำได้ข้อมูลเดิม | IMPLEMENTED | PASS (0 ภาพต่าง, JSON เท่ากัน) |

## §15 Runtime Export
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| Runtime package มี clip ใหม่ / หมวก / UV / ตัวละครใหม่ · ตัดข้อมูล editor | IMPLEMENTED | PASS |
| runtime เดิมยังเล่นได้ | EXISTING | PASS (t_runtime 38 PASS) |
| ตัวละครที่มีไม่ครบ 8 ทิศ ไม่ล้ม | IMPLEMENTED (แก้บั๊ก) | PASS |

## §16 UI
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| ขั้นตอน 1–10 บนแท็บ · เมนูไทย + ศัพท์อังกฤษ · คำอธิบายเมื่อชี้แท็บ | IMPLEMENTED | PASS (ภาพหน้าจอ) |
| แถบสถานะ · undo/redo/save ง่าย · zoom/pan/fit/เต็มจอ · คีย์ลัด | EXISTING + IMPLEMENTED | PASS |
| สัมผัส (มือถือ) | EXISTING | PASS ใน emulation เท่านั้น (t_mobile) — ไม่ใช่เครื่องจริง |
| Beginner / Advanced | IMPLEMENTED | NOT TESTED |
| ไม่มีปุ่มหลอก | IMPLEMENTED | PARTIAL (ทุกปุ่มที่ทดสอบทำงาน; ไม่ได้กดครบทุกปุ่ม) |

## §17 อุปกรณ์
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| Low-Spec Mode (DPR 1, 30 FPS, ปิด overlay) ไม่ลดความละเอียด asset | IMPLEMENTED | PASS (desktop) |
| ตรวจ WebGL2 | IMPLEMENTED | PASS (desktop) |
| Xiaomi 15 | — | **NOT TESTED** |
| HP Pentium N3710 RAM 4 GB | — | **NOT TESTED** |

## §18 Standalone / Offline
| ความสามารถ | สถานะงาน | ผลทดสอบ |
|---|---|---|
| ไม่มี AI API / key / backend | EXISTING | PASS |
| ไฟล์ HTML เดียว (เปิดจาก file://) | EXISTING (สร้างใหม่) | PASS (desktop headless, 0 network request) |
| ZIP + คู่มือ server ในเครื่อง (ไทย) | EXISTING + IMPLEMENTED | PASS (Linux) · NOT TESTED (Windows .bat, Termux จริง) |
