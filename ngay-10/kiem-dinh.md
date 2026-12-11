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

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN;TRONG_SO
- Lệnh đã chạy: `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt --trong-so gioi_tinh` rồi `python3 scripts/do_cong_bang.py --ten v2 --so-sanh v1`
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: `gioi_tinh`: DI từ 0.85 lên 0.95 (Nam n = 855, Nữ n = 122); `nhom_tuoi`: DI từ 0.78 lên 0.99 (nhóm 50 trở lên n = 40 là nhóm nhỏ, dưới 50 n = 937); `khu_vuc`: DI từ 0.47 lên 0.99 (`NOI_THANH` n = 427, `NGOAI_THANH` n = 358, `TINH_LAN_CAN` n = 192). Cả ba chiều bảo vệ đều vượt ngưỡng 0.80.
- Độ chính xác v2: 0.693 (tỷ lệ duyệt chung 0.555)
- Đánh đổi: Độ chính xác so với nhãn quyết định cũ giảm 0.015 (từ 0.708 xuống 0.693) do mô hình không còn lặp lại thiên lệch vùng miền và giới tính trong nhãn lịch sử. Dù EO cải thiện rõ ở `gioi_tinh` (0.13 xuống 0.09) và `khu_vuc` (0.21 xuống 0.09), nhiều chỉ số phụ xấu đi: (1) chênh PPV (PP) theo `khu_vuc` tăng từ 0.01 lên 0.21 (`TINH_LAN_CAN` PPV 0.54 vs `NOI_THANH` 0.75, FPR `TINH_LAN_CAN` tăng từ 0.12 lên 0.41); (2) chênh PPV theo `gioi_tinh` tăng từ 0.10 lên 0.13 (Nữ PPV 0.58 vs Nam 0.72, FPR Nữ tăng từ 0.33 lên 0.42); (3) EO theo `nhom_tuoi` tăng từ 0.03 lên 0.15 (nhóm 50+ TPR 0.88 vs dưới 50 TPR 0.73, cỡ mẫu n = 40 nhỏ nên dao động mạnh); và (4) ở giao thoa `v2`, ô `Nữ × NOI_THANH` (n = 55) chỉ đạt impact ratio 0.75 (KTC 95% [0.52, 1.08]).

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00915
- Hai lý do chính, viết cho ứng viên: Thứ nhất, hồ sơ hiện ghi nhận số năm kinh nghiệm lái xe bằng không, khiến tiêu chí thâm niên lái xe kéo giảm điểm đánh giá đáng kể. Thứ hai, đối với loại phương tiện đăng ký là xe máy, tổng điểm từ bài kiểm tra kỹ năng và lịch sử lái xe an toàn hiện tại vẫn chưa đủ cao để bù đắp phần thiếu kinh nghiệm lái xe (mặc dù hồ sơ hoàn toàn không có vi phạm giao thông nào).
- Điều gì sẽ đổi kết quả: Kết quả có thể chuyển sang được duyệt nếu bạn bổ sung minh chứng có thêm ít nhất một năm kinh nghiệm lái xe (trong trường hợp thực tế đã từng lái xe trước đó), hoặc ôn tập để nâng điểm bài kiểm tra lái xe và luật giao thông cao hơn ít nhất một điểm ở lần đánh giá lại; ngoài ra bạn luôn có quyền yêu cầu nhân viên tuyển dụng xem xét lại hồ sơ trực tiếp.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): TRA_LAI
- Điều kiện hoặc việc còn phải làm: Đề xuất trả lại hồ sơ DriverFast v2, chưa cho phép vận hành tự động đại trà cho tới khi hoàn thành đủ 5 điều kiện: (1) Chuẩn hóa thu thập dữ liệu `nam_kinh_nghiem` (giảm bỏ trống và ghi nhận đầy đủ kinh nghiệm thực tế vì đây là biến chi phối lớn quyết định từ chối); (2) Thu thập và thay thế dần nhãn quyết định cũ của nhân viên bằng nhãn hiệu suất/an toàn lái xe thực tế sau tuyển dụng; (3) Kiểm định độc lập Tuyến 2 định kỳ kèm tăng cỡ mẫu cho nhóm từ 50 tuổi trở lên (hiện mới n = 40) và theo dõi ô giao thoa `Nữ × NOI_THANH` (impact ratio 0.75); (4) Bảo đảm nhân viên tuyển dụng giữ quyền quyết định cuối cùng với toàn quyền đảo ngược gợi ý mô hình; (5) Vận hành quy trình thông báo lý do từ chối bằng lời thường và kênh tiếp nhận khiếu nại có thời hạn phản hồi rõ ràng.
