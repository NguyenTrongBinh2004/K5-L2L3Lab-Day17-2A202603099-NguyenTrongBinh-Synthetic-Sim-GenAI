# Ảnh sinh bằng AI

- **Model / công cụ:** Mô hình sinh ảnh AI tạo sinh (xuất ảnh tỷ lệ 16:9, độ phân giải 1376×768 px; tuân thủ giấy phép CreativeML OpenRAIL-M nếu sử dụng nhánh Stable Diffusion).
- **Prompt (ghi các prompt đã dùng):**
  - **G1 – Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01.png` – `g1_05.png`):**
    `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic daytime lighting, wide angle`
  - **G2 – Đêm mưa, người băng qua đường (`g2_01.png` – `g2_05.png`):**
    `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, headlights glare`
  - **G3 – Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01.png` – `g3_05.png`):**
    `dashcam photo, narrow Vietnamese alley, parked cars, motorbikes, people walking, daytime, realistic urban clutter`
  - **G4 – Sương mù hoặc ngược sáng (`g4_01.png` – `g4_05.png`):**
    `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, low visibility`
  - **G5 – Giờ tan tầm đông đúc (`g5_01.png` – `g5_05.png`):**
    `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, motorbikes, pedestrians crossing`
- **Số ảnh sinh ra:** 25 ảnh (sau khi loại bỏ các lượt sinh thử bị lỗi biến dạng) — **Số ảnh giữ lại:** 25 ảnh (5 ảnh/nhóm, phủ đủ 5 nhóm kịch bản từ G1 đến G5).
- **Lỗi thường gặp ở ảnh AI:**
  - **Biến dạng chi tiết nhỏ ở khoảng cách xa:** Khuôn mặt, tay chân người đi bộ hoặc kết cấu người lái xe máy ở hậu cảnh (đặc biệt ở nhóm G3, G5 đông đúc) đôi khi bị nhòe hoặc dính liền chi tiết.
  - **Ký tự nhỏ và biển số xe thiếu nhất quán:** Các biển hiệu lớn (như xe buýt nội đô, bảng hiệu cửa hàng) hiển thị khá tự nhiên nhưng chữ nhỏ ở xa và ký tự trên biển số xe thường bị méo.
  - **Sai lệch vật lý ánh sáng và độ mờ:** Ở cảnh đêm mưa (G2), vệt phản chiếu đèn xe trên mặt đường ướt đôi khi chưa khớp hoàn toàn với nguồn sáng; ở cảnh sương mù (G4), mật độ sương giảm chưa đồng đều theo chiều sâu không gian.
  - **Xuất hiện viền taplo/nắp capo xe chủ:** Nhiều khung hình tự sinh phần viền kính lái hoặc bảng taplo của xe gắn camera ở cạnh dưới ảnh.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Điểm hơn của ảnh AI:**
    - **Sát thực tế giao thông Việt Nam:** Tái hiện chân thực bối cảnh đường phố Việt Nam với mật độ xe máy cao, ngõ hẹp, vỉa hè nhiều vật cản, dây điện, cây xanh và xe buýt đặc trưng—những yếu tố mà bản đồ mặc định (Town03) của CARLA không có.
    - **Tốc độ mở rộng kịch bản nhanh:** Dễ dàng tạo đa dạng điều kiện thời tiết, ánh sáng và tình huống giao thông phức tạp chỉ qua mô tả văn bản mà không cần dựng mô hình 3D.
  - **Điểm kém của ảnh AI:**
    - **Không có nhãn tự động (Ground Truth):** Phải tự chạy mô hình nhận diện hỗ trợ và hậu kiểm gán nhãn thủ công (`boxes.xml`), không tự sinh được nhãn tọa độ chuẩn xác 100%, segmentation mask hay dữ liệu chiều sâu (depth) như CARLA.
    - **Thiếu tính nhất quán theo chuỗi thời gian (Temporal Consistency):** Các ảnh được tạo rời rạc nên không ghép thành chuỗi video liên tục theo từng frame để huấn luyện bài toán theo dõi đối tượng (tracking).
    - **Khó kiểm soát định lượng tham số:** Không thể thiết lập chính xác khoảng cách mét, góc đặt camera hay cường độ mưa/sương theo thông số vật lý cố định như trong môi trường mô phỏng.