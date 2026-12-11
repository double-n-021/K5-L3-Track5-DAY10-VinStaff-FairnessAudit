# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có, vì tỷ lệ được duyệt của hai nhóm bằng nhau (Nam 5/10 = 0.50; Nữ 5/10 = 0.50; chênh lệch DP = 0.00 và tỷ số DI = 1.00), nên mô hình đạt tiêu chí tỷ lệ duyệt ngang nhau (demographic parity).
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không, vì trong nhóm thực sự đủ điều kiện sau 3 tháng lái thử, 100% ứng viên Nam đủ điều kiện được duyệt (TPR = 5/5 = 1.00) trong khi chỉ 62.5% ứng viên Nữ đủ điều kiện được duyệt (TPR = 5/8 = 0.63), chênh lệch EO = 0.375 (3 ứng viên Nữ đủ điều kiện là U16, U17, U18 bị từ chối oan). Do tỷ lệ đủ điều kiện thực tế của hai nhóm khác nhau (Nam 50% so với Nữ 80%), cùng một mô hình có thể ngang nhau về tỷ lệ duyệt nhưng vẫn bất công về cơ hội.
