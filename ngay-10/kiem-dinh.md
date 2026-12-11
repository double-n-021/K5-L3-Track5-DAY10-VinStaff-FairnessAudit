# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 (so với nhãn quyết định cũ của nhân viên trên 977 hồ sơ; tỷ lệ duyệt chung 0.539).
- Nhóm và chỉ số đáng lo nhất: Thuộc tính `khu_vuc` (đặc biệt nhóm `TINH_LAN_CAN`, n = 192) có chênh lệch lớn nhất với DI = 0.47 (tỷ lệ duyệt 0.29 so với 0.60 ở `NOI_THANH` n = 427 và `NGOAI_THANH` n = 358), DP = 0.32, EO (chênh TPR) = 0.21 (0.56 so với 0.77) và EOdds = 0.27 — trong khi PP gần như bằng 0 (0.01). Ngoài ra `nhom_tuoi` cũng dưới ngưỡng 4/5 với DI = 0.78 (nhóm 50 trở lên n = 40 có tỷ lệ duyệt 0.42 so với 0.54 ở nhóm dưới 50 n = 937, lưu ý cỡ mẫu nhỏ n < 50), và `gioi_tinh` có DI = 0.85 nhưng chênh TPR (EO) tới 0.13 (Nữ n = 122 đạt TPR 0.62 so với Nam n = 855 đạt 0.75).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: DriverFast là mô hình hỗ trợ sàng lọc tuyển dụng đầu vào quyết định cơ hội tiếp cận việc làm, nên DI (tỷ số tỷ lệ duyệt theo quy tắc bốn phần năm >= 0.80) đo trực tiếp nguy cơ tác động bất lợi (adverse impact) giữa các nhóm theo Bộ luật Lao động 2019 và chuẩn kiểm định tuyển dụng (UGESP 1978). Quan trọng hơn, nhãn `ket_qua` trong 977 hồ sơ là quyết định cũ của nhân viên tuyển dụng vốn đã thiên lệch lịch sử (nhãn duyệt của `TINH_LAN_CAN` chỉ là 0.38 so với 0.57 ở hai khu vực còn lại; của Nữ là 0.48 so với Nam 0.54). Nếu chọn PP làm chỉ số chính, mô hình v1 trông như rất công bằng ở `khu_vuc` (PP = 0.01) dù tỷ lệ duyệt `TINH_LAN_CAN` chỉ bằng chưa tới một nửa, lặp lại bài học COMPAS; còn EO/EOdds dù phản ánh sai số vẫn bị neo vào nhãn lịch sử thiên lệch. Do đó chọn DI >= 0.80 làm chỉ số chính trước khi giảm thiểu, đồng thời giám sát song song EO (chênh TPR), EOdds, DP và PP để phát hiện mọi đánh đổi.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): …
- Lệnh đã chạy: …
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: …
- Độ chính xác v2: …
- Đánh đổi: …

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): …
- Hai lý do chính, viết cho ứng viên: …
- Điều gì sẽ đổi kết quả: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): …
- Điều kiện hoặc việc còn phải làm: …
