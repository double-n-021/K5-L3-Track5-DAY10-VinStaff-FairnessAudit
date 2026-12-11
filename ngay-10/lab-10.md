# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Sau khi loại 5 biến bảo vệ/đại diện (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`) và cân bằng trọng số theo `gioi_tinh`, độ chính xác giảm nhẹ từ `0.708` (v1) xuống `0.693` (v2), tức giảm `0.015` (1,5 điểm phần trăm). Tuy nhiên, "độ chính xác" này không phải thước đo trung lập vì nhãn gốc dùng để tính là quyết định duyệt/từ chối lịch sử của nhân viên tuyển dụng chứ không phải hiệu suất lái xe an toàn thực tế sau khi nhận việc. Do nhân viên cũ từng duyệt nhóm `TINH_LAN_CAN` thấp hơn nhiều (`0.38` so với `0.57` ở nội/ngoại thành) và duyệt nữ thấp hơn nam (`0.48` so với `0.54`), một mô hình sửa bớt thiên lệch đó tất yếu sẽ "khớp nhãn cũ" kém hơn một chút.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Dù `v2` đã đưa DI đạt cao ở cả ba chiều (`0.95` theo giới tính, `0.99` theo nhóm tuổi và `0.99` theo khu vực) và đưa EO giới tính (`0.09`), khu vực (`0.09`) xuống dưới `0.10`, chênh lệch PPV (PP) vẫn còn cao ở khu vực (`0.21`: `TINH_LAN_CAN` `0.54` so với `NOI_THANH` `0.75`) và giới tính (`0.13`: Nữ `0.58` so với Nam `0.72`), đồng thời EO ở nhóm tuổi là `0.15`. Điều này phản ánh trực tiếp tỷ lệ nhãn duyệt lịch sử vốn đã thấp hơn ở các nhóm yếu thế chứ không phải do mô hình còn dùng biến khu vực hay giới tính. Nhóm đề nghị chuyển nhãn huấn luyện sang kết quả vận hành thực tế sau 6 tháng (tỷ lệ an toàn, không tai nạn/vi phạm) thay vì quyết định cảm tính cũ của nhân viên, chuẩn hóa bắt buộc việc khai báo `nam_kinh_nghiem` (giảm bỏ trống khác biệt giữa các nhóm), và áp dụng kiểm duyệt thủ công với hồ sơ gần ngưỡng.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Với cỡ mẫu nhỏ `n = 40` (chiếm khoảng 4,1% trong 977 hồ sơ), nhóm chỉ có thể ghi nhận xu hướng ban đầu để theo dõi: ở `v2`, tỷ lệ duyệt của nhóm từ 50 tuổi tăng từ `0.42` lên `0.55` (DI đạt `0.99`), nhưng TPR đạt `0.88` (EO = `0.15`) vì chỉ cần 1–2 hồ sơ đổi kết quả là các tỷ số đã dao động mạnh. Do sai số lấy mẫu lớn, nhóm không được phép kết luận chắc chắn rằng mô hình đã "đạt chuẩn công bằng" hay "thiên vị ngược" theo độ tuổi, mà phải gắn nhãn cỡ mẫu nhỏ (`n < 50`), báo cáo kèm khoảng tin cậy và yêu cầu thu thập thêm dữ liệu ở giai đoạn chạy thử nghiệm song song (shadow mode).

## Nguồn đã kiểm lại

- `ket-qua/v1-mo-hinh.json`, `ket-qua/v1-cong-bang.md`, `ket-qua/v1-du-doan.csv` (mô hình gốc 9 đặc trưng, độ chính xác `0.708`, tỷ lệ duyệt `0.539`).
- `ngay-10/dac-trung-v2.txt`, `ket-qua/v2-mo-hinh.json`, `ket-qua/v2-cong-bang.md`, `ket-qua/v2-du-doan.csv` (mô hình sau giảm thiểu 4 đặc trưng `diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem`, `loai_xe` + `--trong-so gioi_tinh`, độ chính xác `0.693`, tỷ lệ duyệt `0.555`).
- Đầu ra `python3 scripts/giai_thich.py --ten v2 --ho-so H00915` (giải thích cục bộ và phản thực cho hồ sơ bị `v2` từ chối) và `du-lieu/giai-thich-h01232.md` (Chu trình 3).
- `ngay-10/bien-dai-dien.csv` (kết quả phân tích biến đại diện của Chu trình 1) và `ket-qua/v1-khieu-nai.json`, `ket-qua/v2-khieu-nai.json`, `ket-qua/llm-kiem-dinh.json` (Phần B).

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
