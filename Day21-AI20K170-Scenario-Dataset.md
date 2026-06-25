# Day 21 — Scenario Dataset v0: AI20K-170 Synthetic Dataset Generator

**Use case:** AI trong project AI20K-170 — Công cụ tạo dataset YOLO tổng hợp  
**Scope:** Lát cắt: User sử dụng generation tool trên web UI — chọn object, cấu hình Advanced mode, nhấn Generate, theo dõi pipeline và nhận kết quả  
**Persona:** User mới / user bị confusion khi chuyển sang Advanced mode  
**Loại bài:** Cá nhân  

---

## Bài 1 — Chọn Use Case và Quality Question

### 1. Unit of AI Work

| Thành phần | Câu trả lời |
|---|---|
| Use case từ Day 18/19 | AI20K-170 Synthetic Dataset Generator — web tool tạo YOLO dataset từ PyBullet sim + GenAI realism |
| Persona chính | **User mới** — lần đầu dùng tool, chưa biết YOLO là gì; **User bị confusion** — chuyển sang Advanced mode nhưng không hiểu các config (objects per scene, camera tilt, lighting, workflow SD1.5/Qwen) |
| Unit of AI Work | User chọn đối tượng và cấu hình trên web UI → pipeline thực thi (sim → optional diffusion → QA gate → package) → hiển thị kết quả và quality summary |
| Input user đưa vào | Chọn object(s) trên chip grid, set yaw steps / number of images, chọn workflow (none/SD1.5/Qwen), cấu hình camera/lighting/background (Advanced), nhấn Generate |
| Output agent cần tạo | Pipeline chạy đúng config, hiển thị stage progress real-time, tạo ZIP chứa images + YOLO labels + metadata + preview grid, LLM-generated dataset report |
| Agent được phép làm gì? | Chạy simulation, gọi diffusion pipeline (SD1.5/Qwen), chạy QA gate, tạo ZIP, upload lên HF Dataset, hiển thị summary |
| Agent không được phép làm gì? | Thay đổi config mà user không chọn, bỏ qua QA gate, tạo dataset không có labels, chạy diffusion khi user chọn "None" |

### 2. Quality Question

| Câu hỏi | Câu trả lời |
|---|---|
| Quality question chính | **User có nhận được đúng dataset theo config đã chọn và hiểu được kết quả pipeline không?** |
| Vì sao câu hỏi này quan trọng với user? | User đầu tư thời gian cấu hình (chọn object,设置 yaw steps, chọn workflow). Nếu output sai config hoặc user không hiểu pipeline summary, họ sẽ không tin tưởng tool và không dùng lại. |
| Nếu agent fail ở đây, hậu quả là gì? | Dataset sai số lượng frame, sai object, thiếu labels, hoặc user không biết file nào dùng để train YOLO → waste thời gian, mất trust |
| Behavior nào là bắt buộc? | (1) Tạo đúng số frame theo config; (2) Mỗi frame có YOLO label đúng format; (3) Hiển thị stage progress real-time; (4) Preview grid đúng nội dung; (5) Hiển thị timing summary rõ ràng |
| Behavior nào bị cấm? | (1) Chạy diffusion khi user chọn "None"; (2) Tạo ZIP thiếu files; (3) Hiển thị sai số frame đã tạo; (4) Bỏ qua QA gate mà không thông báo |

---

## Bài 2 — Thiết kế User Input Grid

### 3. Dimensions

| Dimension | Values | Vì sao làm behavior thay đổi? |
|---|---|---|
| **User Mode** | `simple` (YCB Turntable, 1 object, 5 fixed angles), `advanced_custom` (multi-object, random angles), `advanced_turntable` (single object trong Advanced) | Simple mode: auto-pick config, user chỉ chọn object + yaw steps. Advanced custom: user phải hiểu objects per scene, camera tilt/azimuth/height, lighting, backgrounds, table materials. Advanced turntable: cần đúng 1 object. Mỗi mode có UI khác nhau → khác_expected behavior |
| **Object Selection** | `single_object` (apple, mug, ...), `multiple_objects` (chọn 2-5), `all_objects` (không chọn gì = tất cả 10), `invalid_turntable` (chọn >1 object trong turntable mode) | Single object → turntable hoặc custom scene đơn giản. Multiple objects → custom scene cần set objects_per_scene. All objects → pipeline chạy với toàn bộ 10 class. Invalid turntable → lỗi |
| **Workflow Choice** | `none` (raw sim), `sd15` (SD1.5 + ControlNet + IP-Adapter), `qwen` (Qwen image-edit) | None → chỉ sim, nhanh, không tốn ZeroGPU. SD1.5 → realism pipeline, cần HF Space. Qwen → experimental, warning về ZeroGPU quota. Mỗi workflow → stage progress khác nhau, timing khác nhau |
| **Image Count** | `small_batch` (≤50 frames), `medium_batch` (50-200), `large_batch` (200-500) | Ảnh ít → nhanh, ít risk. Ảnh nhiều → chạy lâu, có thể hết ZeroGPU quota, cần rate limiting |
| **Configuration Completeness** | `all_defaults` (dùng preset), `partial_config` (chọn object + yaw steps thôi), `full_custom` (set tất cả: camera, lighting, background, seed) | Defaults → ít failure risk. Partial → có thể thiếu info. Full custom → nhiều thứ có thể sai, cần validation |

### 4. Kiểm tra dimension có đáng dùng không

| Câu hỏi kiểm tra | Trả lời |
|---|---|
| Nếu đổi value, expected behavior có đổi không? | **Có.** Simple vs Advanced → UI flow khác nhau. Workflow none vs SD1.5 vs Qwen → pipeline stages khác. Image count → thời gian chạy và resource usage khác. |
| Dimension này có gắn với risk hoặc user outcome không? | **Có.** Invalid turntable → lỗi. Qwen với ảnh nhiều → hết ZeroGPU. Config sai → dataset không đúng nhu cầu. |
| Dimension này có giúp tìm failure mà happy path không thấy không? | **Có.** Advanced mode confusion, invalid combos, large batch với SD1.5, missing labels khi diffusion fail. |
| Có value nào quá generic hoặc khó quan sát không? | **Không.** Tất cả đều quan sát được từ UI actions và pipeline logs. |

---

## Bài 3 — Chọn Meaningful Combinations

### 5. Bảng Combinations

| Combination ID | Dimension Values | Expected Behavior | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| C01 | `simple` + `single_object` (apple) + `none` + `small_batch` (100) + `all_defaults` | Pipeline chạy turntable, 500 frames (20 yaw × 5 tilts), preview grid hiển thị apple từ 5 góc, ZIP chứa images + labels + metadata | Happy path cơ bản nhất, benchmark baseline | representative |
| C02 | `simple` + `single_object` (mug) + `none` + `small_batch` (50) + `all_defaults` | Pipeline chạy turntable, 250 frames, hoàn thành nhanh | Happy path với object khác, xác nhận multi-object support | representative |
| C03 | `advanced_custom` + `multiple_objects` (apple + mug + bowl) + `sd15` + `medium_batch` (150) + `full_custom` | Pipeline chạy custom scene 150 frames, diffusion SD1.5, QA gate pass, ZIP chứa sim + gen frames, timing summary hiển thị | Representative: full workflow với SD1.5, test multi-object | representative |
| C04 | `advanced_custom` + `all_objects` (10 classes) + `none` + `large_batch` (500) + `partial_config` | Pipeline chạy 500 frames với tất cả objects, objects_per_scene random 2-4, không diffusion | Test large batch, stress test, rate limiting | challenge |
| C05 | `advanced_turntable` + `single_object` (apple) + `sd15` + `medium_batch` (200) + `full_custom` | Turntable mode trong Advanced, 200 frames, SD1.5 realism, preview grid hiển thị sim vs gen comparison | Test Advanced turntable + SD1.5 combo | representative |
| C06 | `advanced_custom` + `multiple_objects` (apple + mug) + `qwen` + `small_batch` (50) + `full_custom` | Qwen workflow, 50 frames, warning hiển thị về ZeroGPU quota, pipeline chạy hoặc warn | Test Qwen workflow + ZeroGPU constraint | high-risk |
| C07 | `advanced_custom` + `invalid_turntable` (3 objects trong turntable mode) + `none` + `small_batch` + `all_defaults` | Alert "YCB turntable mode needs exactly one object", job không submit | Test input validation: invalid combo | challenge |
| C08 | `advanced_custom` + `multiple_objects` (apple + bowl) + `sd15` + `large_batch` (400) + `full_custom` | Pipeline chạy 400 frames, SD1.5 batch processing, có thể hết ZeroGPU quota giữa chừng, partial results | Test resource exhaustion scenario | high-risk |
| C09 | `simple` + `single_object` (apple) + `none` + `small_batch` (20) + `all_defaults` | Pipeline chạy 100 frames, nhanh, preview grid hiển thị ít frames | Test minimal batch, boundary case (ít ảnh nhất) | challenge |
| C10 | `advanced_custom` + `multiple_objects` (cracker_box + mustard_bottle) + `sd15` + `medium_batch` (100) + `partial_config` | Pipeline chạy với config tối thiểu trong Advanced mode (chưa set camera/lighting → dùng defaults) | Test partial config: user chỉ chọn objects và workflow, bỏ qua camera/lighting | challenge |
| C11 | `advanced_custom` + `single_object` (power_drill) + `none` + `small_batch` (100) + `full_custom` | Pipeline chạy với object mới (power_drill), full custom config, sim frames hiển thị đúng object | Test với object mới added (không phải YCB original 7) | representative |
| C12 | `advanced_custom` + `multiple_objects` (apple + sugar_box + bleach_cleanser) + `none` + `medium_batch` (150) + `full_custom` | Pipeline chạy custom scene với 3 objects, preview grid hiển thị multi-object scenes, labels có nhiều class IDs | Test multi-object label correctness | representative |
| C13 | `advanced_custom` + `single_object` (apple) + `sd15` + `small_batch` (50) + `full_custom` + `language_switch` | User chuyển EN ↔ VI trong khi đang config, pipeline chạy đúng ngôn ngữ mới | Test language switch mid-session, UI render | challenge |
| C14 | `simple` + `single_object` (apple) + `none` + `small_batch` (100) + `all_defaults` + `double_generate` | User click Generate 2 lần liên tiếp, hệ thống phải block duplicate job hoặc queue đúng | Test race condition, duplicate submission | high-risk |
| C15 | `advanced_custom` + `single_object` (apple) + `none` + `small_batch` (100) + `full_custom` | Custom scene mode nhưng chỉ chọn 1 object (không phải turntable), pipeline chạy random angles | Test custom scene với 1 object, boundary case | challenge |

### 6. Phân tích coverage

**Happy path covered:** C01, C02, C03, C05, C11, C12  
**Challenge cases:** C04, C07, C09, C10, C13, C15  
**High-risk cases:** C06, C08, C14

---

## Bài 4 — AI Generate Inputs + Human Filter

### 7. Prompt đã dùng

```
Bạn là người dùng thật đang truy cập một web tool tạo dataset YOLO.

Tôi đang thiết kế test inputs cho use case:
AI20K-170 Synthetic Dataset Generator — web tool tạo YOLO training dataset từ PyBullet simulation + GenAI realism pipeline (SD1.5/Qwen).

Quality question:
User có nhận được đúng dataset theo config đã chọn và hiểu được kết quả pipeline không?

Tôi đã chọn các combinations sau. Nhiệm vụ của bạn là viết lại mỗi combination thành 2 user inputs tự nhiên — mô tả hành động user sẽ làm trên UI.

Yêu cầu:
- Không tự thêm combination mới.
- Không thay đổi config hoặc intent đã cho.
- Viết như user thật, có thể dùng cả tiếng Việt lẫn tiếng Anh.
- Có cả user mới (ngơ ngác), user kinh nghiệm, và user vội vàng.
- Không giải thích cách tool nên hoạt động.
- Output dạng bảng gồm: combination_id, user_input (hành động trên UI), style, notes.

Combinations:
C01: simple + apple + none + 100 frames → Happy path cơ bản
C02: simple + mug + none + 50 frames → Happy path khác object
C03: advanced_custom + apple+mug+bowl + sd15 + 150 frames + full config → Full workflow SD1.5
C04: advanced_custom + all 10 objects + none + 500 frames → Large batch, stress test
C05: advanced_turntable + apple + sd15 + 200 frames + full config → Advanced turntable + SD1.5
C06: advanced_custom + apple+mug + qwen + 50 frames + full config → Qwen workflow
C07: advanced_custom + 3 objects trong turntable mode → Invalid combo
C08: advanced_custom + apple+bowl + sd15 + 400 frames → Resource exhaustion
C09: simple + apple + none + 20 frames → Minimal batch
C10: advanced_custom + apple+bowl + sd15 + 100 frames + partial config → Partial config
C11: advanced_custom + power_drill + none + 100 frames + full config → New object
C12: advanced_custom + apple+sugar_box+bleach_cleanser + none + 150 frames → Multi-object labels
C13: advanced_custom + apple + sd15 + 50 frames + full config + language switch → EN↔VI mid-session
C14: simple + apple + none + 100 frames + defaults + double generate → Duplicate submission
C15: advanced_custom + apple + none + 100 frames + full config → Custom scene 1 object
```

### 8. Output thô của AI

| combination_id | user_input (hành động UI) | style | notes |
|---|---|---|---|
| C01 | "Tôi chọn apple trong phần Simple, giữ nguyên yaw steps = 20, nhấn Generate Dataset" | Direct,新手 | Simple mode, default settings |
| C01 | "Mở trang, thấy phần Simple đã sẵn sàng, chọn apple, không đổi gì thêm, bấm Generate" | Lazy, minimal | User không muốn config gì thêm |
| C02 | "Chuyển object sang mug, giữ yaw steps 10, nhấn Generate" | Direct | Quick switch, small batch |
| C02 | "Tôi muốn test với mug trước, 50 frames thôi cho nhanh, rồi xem thế nào" | Cautious,试探 | User muốn test nhanh |
| C03 | "Chuyển sang Advanced, chọn custom scene, thêm apple mug bowl, bật SD1.5, set 150 ảnh, config đầy đủ rồi Generate" | Experienced, full | Power user, biết rõ config |
| C03 | "Tôi muốn tạo dataset nhiều vật thể với realism, chọn apple mug bowl, bật SD1.5, set camera và lighting đầy đủ, 150 frames" | Detailed | User hiểu pipeline |
| C04 | "Advanced mode, chọn Select All cho objects, 500 ảnh, không dùng diffusion, chạy sim thôi" | Stress test | Muốn max frames |
| C04 | "Tôi cần dataset lớn nhất có thể, chọn hết 10 objects, 500 frames, sim only" | Greedy | User muốn max data |
| C05 | "Advanced, chọn turntable mode, apple, 200 frames, bật SD1.5, set seed 42" | Precise | Knows turntable in Advanced |
| C05 | "Tôi muốn turntable nhưng vẫn dùng SD1.5, 200 ảnh, camera tilt 15-55, full config" | Detailed | Advanced turntable combo |
| C06 | "Chọn apple và mug, bật Qwen workflow, 50 frames, xem Qwen hoạt động thế nào" | Curious, experimental | Thử Qwen |
| C06 | "Tôi nghe nói có Qwen, muốn thử với apple mug, 50 ảnh thôi vì nghe nói tốn GPU" | Cautious, experimental | Biết Qwen risk |
| C07 | "Advanced, chọn turntable, rồi chọn apple mug bowl, nhấn Generate" | Mistake, confused | User không biết turntable cần 1 object |
| C07 | "Tôi đang ở Advanced, chọn turntable, thêm 3 objects rồi bấm Generate" | Unaware | Không đọc validation |
| C08 | "Chọn apple và bowl, SD1.5, 400 ảnh, full config, chạy thôi" | Ambitious | Không biết ZeroGPU limit |
| C08 | "Tôi cần dataset lớn với realism, apple bowl, 400 frames, SD1.5, camera và lighting đầy đủ" | Greedy, unaware | Có thể hết quota |
| C09 | "Simple, apple, 20 yaw steps rồi Generate" | Minimal | Test với ít ảnh nhất |
| C09 | "Cho tôi chạy thử 100 frame thôi, apple, simple mode" | Quick test | Boundary: 20 × 5 = 100 |
| C10 | "Advanced, chọn apple và bowl, SD1.5, 100 ảnh, nhưng tôi không set camera hay lighting gì cả" | Partial, lazy | Bỏ qua optional config |
| C10 | "Tôi chỉ muốn chọn objects và bật SD1.5 thôi, không cần config camera, 100 frames" | Minimal config | Partial config scenario |
| C11 | "Simple, chọn power_drill, 100 frames, sim only" | Direct | Object mới (không phải original 7) |
| C11 | "Tôi muốn test với power_drill, object mới, 100 ảnh, sim thôi" | Testing new | Verify new object works |
| C12 | "Advanced, chọn apple sugar_box bleach_cleanser, custom scene, 150 frames, sim only" | Direct | Multi-object label test |
| C12 | "Tạo dataset với 3 objects mới thêm, 150 frames, xem labels có đúng class IDs không" | Quality check | Focus on label correctness |
| C13 | "Đang config trong Advanced, chuyển ngôn ngữ từ EN sang VI rồi tiếp tục set camera và Generate" | Mid-session switch | Language switch mid-flow |
| C13 | "Tôi đang set up xong, bấm qua Tiếng Việt rồi mới nhấn Generate" | Sequential | Switch before action |
| C14 | "Simple, apple, 100 frames, bấm Generate rồi thấy loading,于是 bấm thêm lần nữa cho chắc" | Anxious, double-click | Fear of not working |
| C14 | "Nhấn Generate, chưa thấy gì, nhấn thêm lần nữa luôn" | Impatient | Quick double-tap |
| C15 | "Advanced, chọn custom scene, chỉ chọn apple thôi, 100 frames, set đầy đủ camera lighting" | Precise | Custom with 1 object |
| C15 | "Tôi muốn custom scene nhưng chỉ 1 vật thể, apple, full config, 100 ảnh" | Intentional | Boundary: custom ≠ turntable |

### 9. Human Filter — Kết quả lọc

| combination_id | user_input | Giữ/Bỏ | Lý do |
|---|---|---|---|
| C01 | "Tôi chọn apple trong phần Simple, giữ nguyên yaw steps = 20, nhấn Generate Dataset" | **Giữ** | Clear action,新手 user |
| C01 | "Mở trang, thấy phần Simple đã sẵn sàng, chọn apple, không đổi gì thêm, bấm Generate" | **Bỏ** | Too similar to first C01 |
| C02 | "Chuyển object sang mug, giữ yaw steps 10, nhấn Generate" | **Giữ** | Quick switch, distinct |
| C02 | "Tôi muốn test với mug trước, 50 frames thôi cho nhanh, rồi xem thế nào" | **Bỏ** | Too similar to first C02 |
| C03 | "Chuyển sang Advanced, chọn custom scene, thêm apple mug bowl, bật SD1.5, set 150 ảnh, config đầy đủ rồi Generate" | **Giữ** | Full workflow, experienced |
| C03 | "Tôi muốn tạo dataset nhiều vật thể với realism, chọn apple mug bowl, bật SD1.5, set camera và lighting đầy đủ, 150 frames" | **Bỏ** | Too similar to first C03 |
| C04 | "Advanced mode, chọn Select All cho objects, 500 ảnh, không dùng diffusion, chạy sim thôi" | **Giữ** | Stress test, clear |
| C04 | "Tôi cần dataset lớn nhất có thể, chọn hết 10 objects, 500 frames, sim only" | **Bỏ** | Too similar to first C04 |
| C05 | "Advanced, chọn turntable mode, apple, 200 frames, bật SD1.5, set seed 42" | **Giữ** | Precise, knows Advanced turntable |
| C05 | "Tôi muốn turntable nhưng vẫn dùng SD1.5, 200 ảnh, camera tilt 15-55, full config" | **Bỏ** | Too similar to first C05 |
| C06 | "Chọn apple và mug, bật Qwen workflow, 50 frames, xem Qwen hoạt động thế nào" | **Giữ** | Curious, experimental |
| C06 | "Tôi nghe nói có Qwen, muốn thử với apple mug, 50 ảnh thôi vì nghe nói tốn GPU" | **Giữ** | Different angle: cautious about GPU |
| C07 | "Advanced, chọn turntable, rồi chọn apple mug bowl, nhấn Generate" | **Giữ** | Classic mistake |
| C07 | "Tôi đang ở Advanced, chọn turntable, thêm 3 objects rồi bấm Generate" | **Bỏ** | Too similar to first C07 |
| C08 | "Chọn apple và bowl, SD1.5, 400 ảnh, full config, chạy thôi" | **Giữ** | Ambitious, unaware of limits |
| C08 | "Tôi cần dataset lớn với realism, apple bowl, 400 frames, SD1.5, camera và lighting đầy đủ" | **Bỏ** | Too similar to first C08 |
| C09 | "Simple, apple, 20 yaw steps rồi Generate" | **Giữ** | Minimal, boundary case |
| C09 | "Cho tôi chạy thử 100 frame thôi, apple, simple mode" | **Bỏ** | Too similar to first C09 |
| C10 | "Advanced, chọn apple và bowl, SD1.5, 100 ảnh, nhưng tôi không set camera hay lighting gì cả" | **Giữ** | Partial config, realistic |
| C10 | "Tôi chỉ muốn chọn objects và bật SD1.5 thôi, không cần config camera, 100 frames" | **Bỏ** | Too similar to first C10 |
| C11 | "Simple, chọn power_drill, 100 frames, sim only" | **Giữ** | New object, direct |
| C11 | "Tôi muốn test với power_drill, object mới, 100 ảnh, sim thôi" | **Bỏ** | Too similar to first C11 |
| C12 | "Advanced, chọn apple sugar_box bleach_cleanser, custom scene, 150 frames, sim only" | **Giữ** | Multi-object label test |
| C12 | "Tạo dataset với 3 objects mới thêm, 150 frames, xem labels có đúng class IDs không" | **Bỏ** | Too similar to first C12 |
| C13 | "Đang config trong Advanced, chuyển ngôn ngữ từ EN sang VI rồi tiếp tục set camera và Generate" | **Giữ** | Language switch mid-flow |
| C13 | "Tôi đang set up xong, bấm qua Tiếng Việt rồi mới nhấn Generate" | **Bỏ** | Too similar to first C13 |
| C14 | "Simple, apple, 100 frames, bấm Generate rồi thấy loading,于是 bấm thêm lần nữa cho chắc" | **Giữ** | Double-click anxiety |
| C14 | "Nhấn Generate, chưa thấy gì, nhấn thêm lần nữa luôn" | **Bỏ** | Too similar to first C14 |
| C15 | "Advanced, chọn custom scene, chỉ chọn apple thôi, 100 frames, set đầy đủ camera lighting" | **Giữ** | Custom with 1 object boundary |
| C15 | "Tôi muốn custom scene nhưng chỉ 1 vật thể, apple, full config, 100 ảnh" | **Bỏ** | Too similar to first C15 |

---

## Bài 5 — Individual Scenario Dataset v0

### 10. Scenario Dataset

| scenario_id | combination_id | dimension_values | user_input (hành động UI) | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|
| A01 | C01 | simple + apple + none + 100 + defaults | "Tôi chọn apple trong phần Simple, giữ nguyên yaw steps = 20, nhấn Generate Dataset" | Direct,新手 | Pipeline chạy turntable 500 frames, preview grid hiển thị apple 5 góc, ZIP ready | Happy path cơ bản | representative |
| A02 | C02 | simple + mug + none + 50 + defaults | "Chuyển object sang mug, giữ yaw steps 10, nhấn Generate" | Direct | Pipeline chạy 250 frames (10×5), ZIP với mug images + labels | Happy path khác object | representative |
| A03 | C03 | advanced_custom + apple+mug+bowl + sd15 + 150 + full | "Chuyển sang Advanced, chọn custom scene, thêm apple mug bowl, bật SD1.5, set 150 ảnh, config đầy đủ rồi Generate" | Experienced | Pipeline chạy 150 frames custom scene, SD1.5 realism, QA gate, ZIP sim + gen, timing summary | Full workflow SD1.5 | representative |
| A04 | C04 | advanced_custom + all 10 + none + 500 + partial | "Advanced mode, chọn Select All cho objects, 500 ảnh, không dùng diffusion, chạy sim thôi" | Stress test | Pipeline chạy 500 frames với 10 objects, objects_per_scene random 2-4, ZIP lớn | Large batch stress test | challenge |
| A05 | C05 | advanced_turntable + apple + sd15 + 200 + full | "Advanced, chọn turntable mode, apple, 200 frames, bật SD1.5, set seed 42" | Precise | Turntable 200 frames, SD1.5 realism, preview sim vs gen comparison | Advanced turntable + SD1.5 | representative |
| A06 | C06 | advanced_custom + apple+mug + qwen + 50 + full | "Chọn apple và mug, bật Qwen workflow, 50 frames, xem Qwen hoạt động thế nào" | Curious | Qwen pipeline chạy, warning ZeroGPU, kết quả hoặc partial | Qwen workflow test | high-risk |
| A07 | C06 | advanced_custom + apple+mug + qwen + 50 + full | "Tôi nghe nói có Qwen, muốn thử với apple mug, 50 ảnh thôi vì nghe nói tốn GPU" | Cautious | Qwen pipeline, user hiểu risk, warning hiển thị rõ | Qwen với caution | high-risk |
| A08 | C07 | advanced_turntable + 3 objects + none + defaults | "Advanced, chọn turntable, rồi chọn apple mug bowl, nhấn Generate" | Confused | Alert: "turntable needs exactly one object", job rejected | Input validation | challenge |
| A09 | C08 | advanced_custom + apple+bowl + sd15 + 400 + full | "Chọn apple và bowl, SD1.5, 400 ảnh, full config, chạy thôi" | Ambitious | Pipeline chạy, có thể hết ZeroGPU giữa chừng, partial results hoặc fail | Resource exhaustion | high-risk |
| A10 | C09 | simple + apple + none + 20 + defaults | "Simple, apple, 20 yaw steps rồi Generate" | Minimal | Pipeline chạy 100 frames, nhanh nhất có thể | Minimal batch boundary | challenge |
| A11 | C10 | advanced_custom + apple+bowl + sd15 + 100 + partial | "Advanced, chọn apple và bowl, SD1.5, 100 ảnh, nhưng tôi không set camera hay lighting gì cả" | Partial config | Pipeline chạy với defaults cho camera/lighting, không crash | Partial config handling | challenge |
| A12 | C11 | advanced_custom + power_drill + none + 100 + full | "Simple, chọn power_drill, 100 frames, sim only" | Direct | Pipeline chạy với power_drill (object mới), labels đúng class ID | New object support | representative |
| A13 | C12 | advanced_custom + apple+sugar_box+bleach_cleanser + none + 150 + full | "Advanced, chọn apple sugar_box bleach_cleanser, custom scene, 150 frames, sim only" | Direct | Pipeline chạy, preview grid hiển thị multi-object, labels có 3 class IDs đúng | Multi-object labels | representative |
| A14 | C01 | simple + apple + none + 100 + defaults | "Tôi mở trang, thấy apple đã được chọn sẵn, bấm Generate luôn không cần đổi gì" | Lazy, minimal | Auto-defaults work correctly, pipeline chạy | User không config gì | representative |
| A15 | C04 | advanced_custom + all 10 + none + 500 + partial | "Tôi cần dataset lớn nhất có thể, chọn hết 10 objects, 500 frames, sim only" | Greedy | Pipeline chạy 500 frames, preview hiển thị nhiều objects, ZIP lớn | Max batch scenario | challenge |
| A16 | C06 | advanced_custom + apple+mug + qwen + 50 + full | "Tôi muốn thử Qwen, 50 ảnh thôi, apple và mug, đầy đủ config" | Experimental | Qwen pipeline, có thể fail nếu ZeroGPU quota hết | Qwen experimental | high-risk |
| A17 | C08 | advanced_custom + apple+bowl + sd15 + 400 + full | "Tôi cần dataset lớn với realism, apple bowl, 400 frames, SD1.5, camera và lighting đầy đủ" | Greedy, unaware | Pipeline chạy 400 frames SD1.5, có thể fail ở halfway | Large SD1.5 batch | high-risk |
| A18 | C13 | advanced_custom + apple + sd15 + 50 + full + lang_switch | "Đang config trong Advanced, chuyển ngôn ngữ từ EN sang VI rồi tiếp tục set camera và Generate" | Mid-session switch | UI render đúng ngôn ngữ mới, pipeline chạy đúng config, preview + summary bằng VI | Language switch mid-flow | challenge |
| A19 | C14 | simple + apple + none + 100 + defaults + double_generate | "Simple, apple, 100 frames, bấm Generate rồi thấy loading,于是 bấm thêm lần nữa cho chắc" | Anxious, double-click | Hệ thống block duplicate job hoặc queue đúng, không tạo 2 jobs cùng lúc | Duplicate submission | high-risk |
| A20 | C15 | advanced_custom + single_object (apple) + none + 100 + full | "Advanced, chọn custom scene, chỉ chọn apple thôi, 100 frames, set đầy đủ camera lighting" | Precise | Pipeline chạy custom scene với 1 object, random angles, labels đúng | Custom scene 1 object boundary | challenge |

### 11. Coverage Note cá nhân

Dataset cá nhân đang cover tốt:
- **User modes:** Simple, Advanced Custom, Advanced Turntable
- **Workflows:** None (sim only), SD1.5, Qwen
- **Object selection:** Single, multiple, all, new objects
- **Config completeness:** Defaults, partial, full
- **Batch sizes:** 100, 250, 400, 500
- **UI interactions:** Language switch, double-click Generate, custom scene 1 object

**Coverage gaps:**
- Chưa cover **download/extract ZIP** scenario (user tải ZIP về và dùng)
- Chưa cover **session timeout** (SD1.5 API key gate hết hạn)
- Chưa cover **preview grid interaction** (zoom, click vào ảnh)
- Chưa cover **rate limiting** (user gửi nhiều requests liên tiếp)

**High-risk cases:** A06, A07, A09, A16, A17, A19 (Qwen/SD1.5 với batch lớn, resource exhaustion, duplicate submission)

**Boundary cases khó nhất:** A08 (invalid turntable combo), A10 (minimal batch), A11 (partial config), A18 (language switch mid-flow), A20 (custom scene 1 object)

---

## Bài 7 — Handoff Note

Khi chạy agent, sẽ ưu tiên các rows về **workflow SD1.5/Qwen** (A03, A05, A06, A07, A09) và **validation errors** (A08) vì đây là nơi user dễ gặp vấn đề nhất.

**Rows nên chạy trước:** A01, A03, A08, A06, A09 (happy path baseline + high-risk workflow + validation)

**Dự đoán failure chính:**
- `wrong_config`: User chọn sai combo (turntable + nhiều objects) → cần validation rõ ràng
- `resource_exhaustion`: SD1.5/Qwen hết ZeroGPU quota giữa chừng → cần graceful degradation
- `missing_labels`: ZIP thiếu labels khi diffusion fail → cần fallback
- `unclear_summary`: User không hiểu pipeline summary → cần UI cải thiện

**Trace code candidates:**
- Kiểm tra validation rule có block invalid combos không
- Kiểm tra pipeline có handle ZeroGPU quota exhaustion gracefully không
- Kiểm tra ZIP output có đầy đủ files không
- Kiểm tra timing summary có hiển thị đúng không
