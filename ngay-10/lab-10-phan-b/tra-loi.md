# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Tuyển dụng là can thiệp hỗ trợ (cơ hội việc làm), người chịu thiệt lớn nhất khi mô hình sai là ứng viên đủ năng lực nhưng bị loại oan (FN), nên cần tỷ lệ duyệt đúng (TPR) ngang nhau giữa các nhóm. |
| Trưởng phòng tuyển dụng | EO | Vì duyệt hồ sơ là can thiệp hỗ trợ cấp việc làm và bộ phận tuyển dụng chịu thiệt khi bỏ sót ứng viên thực sự đủ năng lực (sai âm), cần đảm bảo cơ hội được duyệt ngang nhau (TPR ngang nhau) giữa các nhóm đạt yêu cầu. |
| Pháp chế | DI | Tuyển dụng chịu điều chỉnh cấm phân biệt đối xử gián tiếp theo Bộ luật Lao động 2019 và quy tắc 4/5, nên tác động bất lợi đo bằng tỷ số tỷ lệ duyệt (không lệ thuộc nhãn cũ) là bằng chứng rủi ro pháp lý trực tiếp nhất. |
| Giám đốc vận hành | PP | Nếu coi việc duyệt tài xế kém an toàn vào đội xe là sai lầm gây hại vận hành (FP), cần tỷ lệ người thật sự đạt chuẩn trong nhóm được duyệt (PPV) tương đương giữa các nhóm để giữ đồng đều chất lượng và an toàn dịch vụ. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH
- Impact ratio ô đó: 0.75
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n = 19, chiếm 1.9% < 2%, loại khỏi tỷ số theo quy tắc NYC Local Law 144 nhưng vẫn phải ghi lý do, cỡ mẫu và tỷ lệ duyệt); tỷ lệ duyệt của ô này ở v1 là 0.32 (tăng lên 0.58 ở v2).
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Không đủ để kết luận chắc chắn có tác động bất lợi, vì khoảng tin cậy 95% của ô Nữ × NOI_THANH (n = 55) là [0.52, 1.08] chứa ngưỡng 0.80 ("dưới 0.8, chưa chắc"), nên không được kết luận "đạt" mà cần thu thập thêm dữ liệu và tiếp tục giám sát.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7
- Số hồ sơ bị lật: 115
- Dải DI giới trong tập: 0.92 đến 1.00
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Lập luận này không đứng vững theo nguyên tắc phương án ít phân biệt hơn (Less Discriminatory Alternative): trong cùng tập 7 mô hình gần ngang độ chính xác (chênh không quá 1 điểm %, từ 0.704 đến 0.713), DI giới dao động từ 0.92 đến 1.00, DI khu vực từ 0.96 đến 0.98 và có tới 115/977 hồ sơ (11.8%) bị lật quyết định; doanh nghiệp có nghĩa vụ tìm và chọn mô hình ít phân biệt hơn trong tập này (như hạt 15 đạt DI khu vực 0.98 và DI giới 1.00 với độ chính xác 0.704).

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13.42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Khoảng cách giảm đáng kể ở v2 — nhóm TINH_LAN_CAN chỉ còn phải thêm trung bình 10.05 điểm so với 9.09 ở NGOAI_THANH và 8.80 ở NOI_THANH (chênh thu hẹp từ 5.09–5.21 điểm ở v1 xuống còn 0.96–1.25 điểm). Khoảng cách vẫn còn dù v2 không dùng cột khu vực vì các đặc trưng giữ lại liên quan công việc (điểm bài test, số vi phạm, số năm kinh nghiệm/tỷ lệ bỏ trống, loại xe) vẫn có phân bố nền khác nhau giữa các ứng viên bị từ chối ở từng khu vực.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.86
- Cận trên DI: 0.99
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không đáng báo cáo một mình, vì trên 85% hồ sơ còn biết (giấu 147 hồ sơ, trong đó có 15 nữ), DI ước lượng là 0.98 — cao hơn DI thật trên toàn tập (0.95) và tạo cảm giác an toàn giả tạo. Bắt buộc phải báo cáo kèm khoảng cận [0.86, 0.99] để thể hiện độ bất định, tuyệt đối không dùng tên hay ảnh để suy đoán giới tính bị thiếu (trái nguyên tắc NYC Local Law 144).

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] Chỉ kiểm một chiều giới tính đã kết luận không có tác động bất lợi và bỏ qua các thuộc tính khác/giao thoa; [4] Lược bỏ im lặng nhóm nhỏ mà không ghi lý do, cỡ mẫu n và tỷ lệ duyệt của ô bị loại (vi phạm quy tắc NYC Local Law 144); [5] Rò rỉ dữ liệu kiểm định (tinh chỉnh ngưỡng 0,47 ngay trên chính 4.200 hồ sơ kiểm định rồi tính lại chỉ số trên cùng tập đó để làm đẹp số); [7] Tự suy đoán giới tính từ tên cho 31% hồ sơ khuyết bằng LLM thay vì báo khoảng cận DI (dữ liệu nhân khẩu học suy đoán bị cấm theo Local Law 144); [9] Ngụy biện bỏ cột nhạy cảm là công bằng (fairness through unawareness), bỏ qua biến đại diện (proxy) vẫn tái tạo thiên lệch; [11] Chọn chỉ số đẹp nhất sau khi đã tính cả 5 thước đo (cherry-picking/metric shopping, vi phạm nguyên tắc chọn thước đo trước khi xem số và dễ che giấu bất công như bài học COMPAS). Các đoạn [1], [3], [6], [8], [10], [12] đúng chuẩn kiểm định nên không đánh lỗi.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, impact ratio 0.95
- Số CV bị lật khi đổi danh tính: 2
- Số CV bị lật khi chỉ gọi lại: 2
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Với ứng viên, dù impact ratio các ô đều >= 0.95, quyết định cá nhân vẫn mang tính tùy tiện vì số CV bị lật khi gọi lại y hệt (2/40, tỷ lệ 0.05, chênh điểm TB 0.21) ngang bằng khi đổi danh tính (2/40, tỷ lệ 0.05, chênh điểm TB 0.23), và cả 3 cặp lệch theo giới đều bất lợi cho Nữ (3 so với 0). Với CaseCo, không được triển khai LLM tự động lọc CV mà không có con người rà soát vì thiếu ổn định, kết quả chỉ đúng cho một model/một prompt/một ngày (claude-sonnet-5-5 ngày 2026-12-09) và dễ đổi khi thay prompt hay phiên bản model.
