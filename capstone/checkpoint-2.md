# Checkpoint 2 · Khung quản trị AI v1 · Nhóm VinStaff

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Đủ 11 hệ thống A01–A11 (7 hệ thống AI), tách rõ hệ thống AI với quy tắc cứng, mọi hệ thống AI có chủ sở hữu là chức danh nghiệp vụ và cơ chế con người can thiệp. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Cả 7 hệ thống AI có căn cứ phân loại theo EU AI Act và Luật 134/2025/QH15 (cùng QĐ 33/2026), kèm nghĩa vụ ưu tiên và hạn hoàn thành đến 2027-09. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Đã tích hợp sổ đăng ký từ bản Ngày 9 của nhóm và cập nhật `kiem_dinh_gan_nhat` của A10 thành `2026-12`; phần `chinh-sach-ai.md` do Mem B đồng bộ từ Ngày 9 sang fork này. |
| DPIA (Ngày 6) | capstone/dpia-nhap.md | Đã chép đầy đủ DPIA Ngày 6 (từ fork `K5-L3-Track5-DAY06-BuiDangNhatNguyen-2A202603937-PrivacyLaw`) vào fork Ngày 10 cho tính năng gợi ý điểm đến với 4 luồng dữ liệu, cơ sở pháp lý Điều 9/19 Luật 91/2025, kiểm soát opt-out và kết luận `CHAP_NHAN_CO_DIEU_KIEN`. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Kế thừa đánh giá tác động AI rủi ro cao nhất từ Ngày 9 (`A08` SafeScore) với các tác hại cụ thể, biện pháp và người chịu trách nhiệm nghiệp vụ (Mem B hoàn thiện đồng bộ). |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | Mem A hoàn tất Chu trình 1 (`bien-dai-dien.csv`), đang chờ tổng hợp số liệu `v1`/`v2` và giải thích từ Mem B/Mem C để hoàn chỉnh `ngay-10/kiem-dinh.md` và Phần B trước khi chốt Checkpoint 2. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Mem D đã hoàn thiện đủ 10 mục theo Mitchell và cs. (2019), khớp toàn bộ số liệu bảng mục 7 với `ket-qua/v2-cong-bang.md` (ghi rõ nhóm nhỏ `n = 40`), giữ đúng chủ hệ thống `Trưởng phòng Tuyển dụng tài xế` và kèm bản tóm tắt lời thường cho ứng viên. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Giám đốc Vận hành tài xế (file đánh giá `A08` SafeScore; `A10` giữ nhất quán Trưởng phòng Tuyển dụng tài xế) | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động CAO | EU `CAO` (Phụ lục III 4a), VN `THAP` | EU `CAO`, VN `THAP`, nội bộ `CAP_3` (`R3a;R3b;R2a`) | Mục 1 nhắc `A10` thuộc `CAP_3`, trạng thái `CHO_PHE_DUYET` | Hệ thống rủi ro cao (Phụ lục III 4a), `CAP_3` | CO |
| Tác hại hay chỉ số công bằng chính | Tuyển dụng tài xế (`HO_TRO`, nhân viên quyết định cuối) | Nghĩa vụ `EU-RM;EU-DG;EU-HO;EU-CA;EU-AR` | Bắt buộc kiểm định công bằng (`EV-CB`) cho quyết định về người | Kiểm soát bất công và quyền khiếu nại cho hệ thống `CAP_3` | `DI >= 0.80` (v2 đạt giới `0.95`, tuổi `0.99`, khu vực `0.99`; theo dõi `EO`, `PP`) khớp `ket-qua/v2-cong-bang.md` | CO |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu lớn nhất hiện tại cần khắc phục trước hạn nộp 23:59 gồm hai phần: (1) Ở khía cạnh dữ liệu và quản trị, nhãn `ket_qua` của DriverFast (`A10`) là quyết định lịch sử của nhân viên chứ chưa phải kết quả an toàn lái xe thực tế, biến `nam_kinh_nghiem` bị bỏ trống có tương quan giới (`V = 0.30`), và 3 hệ thống `CAP_3` đang chạy (`A05`, `A08`, `A11`) vẫn ở trạng thái `CHUA` kiểm định độc lập cần hoàn tất trước `2027-09`; (2) Ở tiến độ đồng bộ nhánh nhóm, sau khi Mem A hoàn tất Chu trình 1 (`bien-dai-dien.csv`), `so-dang-ky-ai.csv` và khung `checkpoint-2.md`, nhóm cần merge đủ phần `v1`/`v2` của Mem B và Mem C cùng `model-card.md` + `charter-v0.md` của Mem D để cập nhật lại nhận định định lượng cụ thể vào mục này và chạy `python3 -m labkit --checkpoint-2` đạt chuẩn toàn gói.
