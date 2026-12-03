# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, thư viện `diffusers`) chạy trên Google Colab TPU (`torch_xla`, `bfloat16`), kích thước `768×432`, `num_inference_steps=30`, `guidance_scale=7.5`, `BASE_SEED=1729` (xem notebook [generate_ai_images.ipynb](../generate_ai_images.ipynb)). Giấy phép model: CreativeML OpenRAIL-M.

- **Prompt (ghi các prompt đã dùng):**
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):**
    `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, daytime, realistic photography`
  - **G2 (Đêm mưa, người băng qua đường):**
    `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, headlights, realistic photography`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):**
    `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic photography`
  - **G4 (Sương mù hoặc ngược sáng):**
    `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, low visibility, realistic photography`
  - **G5 (Giờ tan tầm đông đúc):**
    `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic photography`
  - **Negative prompt dùng chung:**
    `cartoon, anime, illustration, painting, 3d render, blurry, deformed, extra limbs, watermark, text, logo, dashboard overlay, timestamp, distorted car, distorted person`

- **Số ảnh sinh ra:** 25 ảnh (5 ảnh/nhóm) · **Số ảnh giữ lại:** 24 ảnh (G1: 5, G2: 5, G3: 5, G4: 5, G5: 4; loại 1 ảnh `g5_01.png` do góc nhìn từ trên cao không phải góc nhìn dashcam). Tổng cộng đã gán **110 bounding box** (`person`, `car`, `bus`) trong `ai_images/boxes.xml` (đã kiểm tra hợp lệ bằng `scripts/label_ai.py --resume ai_images/boxes.xml`).

- **Lỗi thường gặp ở ảnh AI:**
  1. **Không tuân thủ đủ toàn bộ chi tiết trong prompt (prompt adherence):** Ở nhóm G1 (`g1_03`, `g1_04`) model bỏ sót xe buýt; ở nhóm G3 (`g3_01`–`g3_05`) ngõ hẹp rất chân thực nhưng hầu như không có ô tô đỗ; ở nhóm G4 (`g4_01`, `g4_03`, `g4_04`) sương mù dày nhưng mặt đường trống, thiếu xe buýt/ô tô phía trước.
  2. **Sai góc nhìn camera:** Với cảnh đông đúc (G5), model có xu hướng sinh góc nhìn từ trên cao/cầu vượt (`g5_01` đã loại, `g5_02` hơi cao) thay vì ngang tầm kính lái dashcam.
  3. **Biến dạng vật thể nhỏ và biển số/chữ:** Người đi bộ và xe máy ở xa (như trong G5, G2) bị nhòe nét, tỷ lệ cơ thể hoặc bánh xe đôi khi méo nhẹ; xe buýt ở G1 (`g1_01`, `g1_02`) có kiểu dáng cổ/nhỏ hơn xe buýt đô thị hiện đại.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA:**
    - **Bối cảnh và ánh sáng chân thực, đa dạng hơn nhiều:** Thể hiện rõ đặc trưng đường phố Việt Nam (nhà ống, dây điện, ngõ hẹp lát đá, biển hiệu đèn neon phản chiếu trên mặt đường ướt ban đêm ở G2, sương mù dày làm mờ hậu cảnh ở G4, mật độ xe máy/người dày đặc giờ tan tầm ở G5) — khắc phục hoàn toàn tình trạng 30/30 ảnh CARLA lặp lại cùng một mẫu xe buýt chắn ngang trên bản đồ Town03.
    - **Sinh dữ liệu nhanh, chi phí thấp:** Chỉ cần đổi prompt là có thể tạo thêm hàng loạt điều kiện thời tiết và địa hình mới mà không cần dựng lại bản đồ 3D hay viết script mô phỏng.
  - **Ảnh AI kém CARLA:**
    - **Không có nhãn tự động chính xác:** CARLA xuất sẵn bounding box 2D, semantic/instance segmentation và chỉ số `visibility` theo từng pixel; trong khi ảnh AI bắt buộc phải gán nhãn lại (thủ công hoặc bán tự động + kiểm duyệt), tốn công sức và dễ sai sót với vật thể nhỏ/che khuất.
    - **Khó kiểm soát chính xác hình học & kịch bản vật lý:** Không thể đặt chính xác khoảng cách xe buýt 10–12 m hay góc camera FOV 90° như CARLA, và vẫn tồn tại rủi ro sinh sai góc nhìn hoặc biến dạng vật thể nếu không lọc kỹ.
