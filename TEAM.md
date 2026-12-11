# TEAM · Track 5 · Day 10

- **Tên nhóm:** VinStaff
- **Lớp:** (Cập nhật lớp)
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:** (Cập nhật tên nhóm đọc chéo)

## Thành viên

Trên fork công khai, dùng tên GitHub thật và để trống họ tên, MSSV (trừ khi chương trình yêu cầu). Hiện tại phân công theo vai trò **Mem A, Mem B, Mem C, Mem D** để nhóm tự điền thông tin thành viên sau.

| STT | Thành viên | Tên GitHub | Họ và tên | MSSV | Phân công tổng quát |
|---:|---|---|---|---|---|
| 1 | **Mem A** | `@double-n-021` | | | Chu trình 1 (`ngay-10/bien-dai-dien.csv`) · Điều phối Capstone Ngày 9 & cập nhật `so-dang-ky-ai.csv` · Mục 4 Phần B (`thieu_nhan_khau.py`) · Ghép `kiem-dinh.md` |
| 2 | **Mem B** | `@thbao4545` | | | Chu trình 2 (`ngay-10/tinh-tay.md`) · Phân tích `v1` & chọn chỉ số trước giảm thiểu · Mục 1–2 Phần B (`giao_thoa.py`, `rashomon.py`) · Rà `chinh-sach-ai.md` & `danh-gia-tac-dong.md` |
| 3 | **Mem C** | `@AnK17-UIT` | | | Chu trình 3 (`ngay-10/thu-tu-choi.md`) · Huấn luyện `v2` (`dac-trung-v2.txt`), `giai_thich.py` & ghi `lab-10.md` · Mục 3, 6 Phần B (`khieu_nai.py`, `kiem_dinh_llm.py`) |
| 4 | **Mem D** | `@Jay-Gabriel` | | | Evidence Auditor độc lập · `model-card.md` (10 mục) · `charter-v0.md` (mục Ngày 10) · `checkpoint-2.md` · Chủ trì Mục 5 Phần B (Fairness Theatre) & ghép `tra-loi.md` · Chốt `labkit` |

> **Nguyên tắc làm việc song song & chống xung đột Git:**
> 1. Tuyệt đối **không sửa** bất kỳ tệp nào trong `du-lieu/` và `scripts/`.
> 2. Mỗi tệp dùng chung chỉ có **1 người giữ quyền ghi và commit cuối** (`ngay-10/kiem-dinh.md` do **Mem A** ghép; `ngay-10/lab-10-phan-b/tra-loi.md` do **Mem D** ghép). Các thành viên khác gửi phần của mình để người giữ tệp tổng hợp.
> 3. Trước khi làm hoặc push: chạy `git pull --rebase --autostash origin main`, bật UTF-8 trên Windows (`$env:PYTHONUTF8 = "1"`).

---

## Bảng phân công 4 người theo từng giai đoạn

### Giai đoạn 0 · Chuẩn bị môi trường & Chép hồ sơ Capstone từ Ngày 9 (Trước buổi học)

| Thành viên | Tệp / Hạng mục sở hữu | Việc cần làm & lệnh kiểm tra | Đầu ra bàn giao cho nhóm |
|---|---|---|---|
| **Mem A** | Môi trường repo & `capstone/khung-ai/so-dang-ky-ai.csv` | Chạy `python3 check_setup.py`; chép `so-dang-ky-ai.csv` từ fork Ngày 9 sang fork Ngày 10; kiểm tra các hệ thống `A01`–`A11` giữ nguyên mã và chủ sở hữu nghiệp vụ. | Xác nhận repo chạy `Sẵn sàng`; `so-dang-ky-ai.csv` sẵn sàng cập nhật ở Giai đoạn 3. |
| **Mem B** | `capstone/khung-ai/chinh-sach-ai.md`, `danh-gia-tac-dong.md` | Chép `chinh-sach-ai.md` và `danh-gia-tac-dong.md` từ fork Ngày 9; đọc trước `du-lieu/tom-tat-cong-bang-giai-thich.md` (mục thiên lệch & thước đo). | Xác nhận `kiem_so_dang_ky.py` và `kiem_danh_gia.py` không báo lỗi. |
| **Mem C** | Dữ liệu đầu vào & `du-lieu/hai-muoi-ung-vien.csv`, `giai-thich-h01232.md` | Đọc trước cấu trúc `du-lieu/ho-so-huan-luyen.csv` (`977` hồ sơ), `driverfast-v1.txt` và 10 đặc trưng trong `dac-trung-de-xuat.csv`. | Ghi chú danh sách biến nhạy cảm và biến nghi ngờ đại diện chuẩn bị cho Chu trình 1. |
| **Mem D** | `capstone/van-hanh/charter-v0.md`, DPIA Ngày 6 (`capstone/dpia-nhap.md`) | Chép `charter-v0.md` từ fork Ngày 9 và bản DPIA từ fork Ngày 6 (hoặc kiểm tra đường dẫn link DPIA); đọc trước `RUBRIC.md` và `CHECKPOINTS.md`. | Sẵn sàng khung Checkpoint 2 để nối kết quả Ngày 10 ngay sau Phần A. |

---

### Giai đoạn 1 · Ba chu trình trên lớp (0:10–1:10 · 15/60 điểm Phần A)

| Chu trình | Người thực hiện chính (Người gõ) | Vai phối hợp (Người đọc · Người chạy · Kiểm chứng) | Việc cần làm & lệnh tự kiểm |
|---|---|---|---|
| **Chu trình 1 · Biến đại diện** (0:10–0:30) | **Mem A** (`ngay-10/bien-dai-dien.csv`) | Đọc: **Mem B** · Chạy: **Mem C** · Kiểm chứng: **Mem D** | Phân tích `F01`–`F10` theo Cramér's V và liên quan công việc (`ten_dem`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`, `nam_kinh_nghiem`...). Chạy `python3 scripts/kiem_bien_dai_dien.py`. |
| **Chu trình 2 · Đo công bằng bằng tay** (0:30–0:50) | **Mem B** (`ngay-10/tinh-tay.md`) | Đọc: **Mem C** · Chạy: **Mem D** · Kiểm chứng: **Mem A** | Đếm tay trên 20 ứng viên (`du-lieu/hai-muoi-ung-vien.csv`), điền bảng Nam/Nữ (`SR`, `TPR`) và giải thích vì sao ngang tỷ lệ duyệt nhưng không ngang cơ hội. Chạy `python3 scripts/kiem_tinh_tay.py`. |
| **Chu trình 3 · Thư từ chối H01232** (0:50–1:10) | **Mem C** (`ngay-10/thu-tu-choi.md`) | Đọc: **Mem D** · Chạy: **Mem A** · Kiểm chứng: **Mem B** | Đọc `du-lieu/giai-thich-h01232.md`; viết 2 lý do + thay đổi hành động được bằng lời thường cho ứng viên; ghi dòng báo Ủy ban lý do thật là `khu_vuc`. Chạy `python3 scripts/kiem_thu_tu_choi.py`. |

---

### Giai đoạn 2 · Lab 10 Phần A – Kiểm định công bằng DriverFast (1:20–2:10 · 45/60 điểm Phần A)

| Thành viên | Bước & Tệp phụ trách | Công việc cụ thể & Lệnh thực thi | Bàn giao & Tự kiểm |
|---|---|---|---|
| **Mem B** | **Bước 1–2:** Mô hình gốc `v1` & Chọn chỉ số (`ngay-10/kiem-dinh.md` mục 1–2) | Chạy `python3 scripts/huan_luyen.py --ten v1 --cau-hinh du-lieu/driverfast-v1.txt` và `python3 scripts/do_cong_bang.py --ten v1`; đọc `ket-qua/v1-cong-bang.md`; chốt chỉ số chính & ngưỡng **trước** khi giảm thiểu. | Gửi nội dung mục 1–2 cho **Mem A** ghép vào `kiem-dinh.md`; giữ `ket-qua/v1-*`. |
| **Mem C** | **Bước 3–4 & 6:** Giảm thiểu `v2`, Giải thích & Ghi chép (`ngay-10/dac-trung-v2.txt`, `ngay-10/lab-10.md`) | Sửa `ngay-10/dac-trung-v2.txt`, chạy `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt` (thử nghiệm đặt `--ten thu1`, nhớ xóa `thu1-*` trước khi nộp), chạy `do_cong_bang.py --ten v2 --so-sanh v1`, chọn 1 hồ sơ `duyet=0` chạy `giai_thich.py --ten v2 --ho-so H.....`; viết `ngay-10/lab-10.md`. | Gửi số liệu mục 3–4 cho **Mem A** ghép `kiem-dinh.md`; gửi `ket-qua/v2-*` cho **Mem D**. |
| **Mem A** | **Tổng hợp & Bước 5:** Ghép `ngay-10/kiem-dinh.md` (mục 1–5) | Ghép phần mục 1–2 (Mem B), mục 3–4 (Mem C), cùng nhóm chốt mục 5 (`Đề xuất cho Ủy ban`: `TRA_LAI` hoặc `DUYET_CO_DIEU_KIEN` với >= 3 điều kiện cụ thể). | Chạy `python3 scripts/kiem_kiem_dinh.py` tới khi không còn lỗi. |
| **Mem D** | **Bước 5–6:** `capstone/khung-ai/model-card.md` (mục 1–7) & Kiểm chứng | Điền mục 1–7 của `model-card.md` khớp chính xác số liệu `ket-qua/v2-cong-bang.md` (ghi rõ nhóm nhỏ `n < 50`, chủ hệ thống nghiệp vụ); soát đối chiếu toàn bộ Phần A. | Chạy `python3 scripts/kiem_model_card.py` và chốt `python3 -m labkit` hiện `Sẵn sàng nộp`. |

---

### Giai đoạn 3 · Checkpoint 2 – Khung quản trị AI v1 (2:10–2:45 · 25% điểm khóa học)

| Thành viên | Tệp phụ trách | Công việc cụ thể | Lệnh tự kiểm |
|---|---|---|---|
| **Mem D** | `capstone/khung-ai/model-card.md` (mục 8–10) & `capstone/van-hanh/charter-v0.md` | Hoàn tất mục 8–10 của `model-card.md` (mục 10 viết bằng lời thường cho ứng viên); điền đầy đủ mục `## Công bằng và minh bạch của mô hình` (Ngày 10) trong `charter-v0.md`. | `python3 scripts/kiem_model_card.py` |
| **Mem A** | `capstone/khung-ai/so-dang-ky-ai.csv` & `capstone/checkpoint-2.md` | Cập nhật `kiem_dinh_gan_nhat` của dòng `A10` thành tháng hiện tại (`2026-12`); hoàn thiện bảng bằng chứng 7 dòng và bảng soát chéo `A10` trong `capstone/checkpoint-2.md`. | `python3 scripts/kiem_so_dang_ky.py` |
| **Mem B** | Rà soát `chinh-sach-ai.md`, `danh-gia-tac-dong.md` & `dpia-nhap.md` | Đối chiếu tính nhất quán vai trò, bậc rủi ro, chủ sở hữu nghiệp vụ và biện pháp từ DPIA Ngày 6 sang đánh giá tác động Ngày 9 và kết quả Ngày 10; chốt mục `Điểm yếu nhất nhóm tự thấy` cùng nhóm. | `python3 scripts/kiem_danh_gia.py` |
| **Mem C** | Chuẩn bị trình bày & Kiểm tra chéo cuối Checkpoint 2 | Chuẩn bị tóm tắt 5 phút nếu được gọi trình bày (vì sao chọn chỉ số, kết quả v1→v2, đánh đổi, quyết định Ủy ban); cùng Mem D chạy kiểm tra tổng. | `python3 -m labkit --checkpoint-2` |

---

### Giai đoạn 4 · Lab 10 Phần B – Kiểm định nâng cao (Làm sau Phần A, hạn 23:59 · 40/100 điểm Lab 10)

> **Lưu ý bắt buộc:** Điền xong **Mục 0 (Thẻ vai)** trong `ngay-10/lab-10-phan-b/tra-loi.md` **trước** khi chạy bất kỳ script nào của Phần B.

| Thành viên | Mục phụ trách | Script cần chạy & Tệp `ket-qua/` | Nội dung gửi về **Mem D** ghép `tra-loi.md` |
|---|---|---|---|
| **Cả nhóm** | **Mục 0 · Thẻ vai** | Không dùng script (làm trước khi chạy) | Chốt 4 vai: **Mem A** (Ứng viên tỉnh lân cận), **Mem B** (Trưởng phòng tuyển dụng), **Mem C** (Pháp chế), **Mem D** (Giám đốc vận hành), mỗi vai 1 thước đo (`DI`/`EO`/`EOdds`/`PP`) và lý do 1 câu. |
| **Mem B** | **Mục 1 · Giao thoa** & **Mục 2 · Rashomon** | `python3 scripts/giao_thoa.py --ten v1` & `--ten v2` → `v1/v2-giao-thoa.json`; `python3 scripts/rashomon.py --cau-hinh ngay-10/dac-trung-v2.txt` → `rashomon.json` | Đọc ô thấp nhất, impact ratio, ô bị loại `< 2%`, KTC 95%; đọc số mô hình tập Rashomon, số hồ sơ bị lật, dải DI và lập luận pháp chế (*Less Discriminatory Alternative*). |
| **Mem C** | **Mục 3 · Đường khiếu nại** & **Mục 6 · Kiểm định LLM** | `python3 scripts/khieu_nai.py --ten v1` & `--ten v2` → `v1/v2-khieu-nai.json`; `python3 scripts/kiem_dinh_llm.py` → `llm-kiem-dinh.json` | Đọc nhóm chịu gánh nặng lớn nhất ở v1, điểm trung bình phải thêm v1→v2; đọc ô thấp nhất LLM, số CV lật khi đổi danh tính vs gọi lại, cặp giới và kết luận cho ứng viên/CaseCo. |
| **Mem A** | **Mục 4 · Thiếu nhân khẩu học** | `python3 scripts/thieu_nhan_khau.py --ten v2` → `v2-thieu-nhan-khau.json` | Đọc cận dưới, cận trên DI và giải thích vì sao không chỉ báo cáo DI trên người còn biết cũng như không đoán giới tính từ tên. |
| **Mem D** | **Mục 5 · Fairness Theatre** & **Chốt nộp bài** | Đọc `ngay-10/lab-10-phan-b/bao-cao-nha-cung-cap.md` (không có script) | Chủ trì rà 12 đoạn để bắt đúng các đoạn lỗi (tránh bắt nhầm); ghép hoàn chỉnh `ngay-10/lab-10-phan-b/tra-loi.md`, xóa mọi `ket-qua/thu1-*` nếu có, chạy lại `labkit` và `labkit --checkpoint-2` rồi push `main`. |

---

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`), và **Kiểm chứng bằng chứng** (đối chiếu độc lập số liệu, cỡ mẫu `n` và tách nhiệm vụ).

| Phần | Người gõ | Người đọc | Người chạy | Kiểm chứng bằng chứng |
|---|---|---|---|---|
| Chu trình 1 · Biến đại diện | Mem A | Mem B | Mem C | Mem D |
| Chu trình 2 · Đo công bằng | Mem B | Mem C | Mem D | Mem A |
| Chu trình 3 · Thư từ chối | Mem C | Mem D | Mem A | Mem B |
| Lab 10 · Phần A | Mem A | Mem B | Mem C | Mem D |
| Lab 10 · Phần B | Mem D | Mem A | Mem C | Mem B |
| Checkpoint 2 · người trình bày nếu được gọi | Mem C | Mem B | Mem D | Mem A |

## INDIVIDUAL

Mỗi bạn cập nhật mục tương ứng (đổi `Mem A/B/C/D` thành `@ten-github` thật sau khi thống nhất) và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @double-n-021 (Mem A)

- Việc đã làm: Thiết kế bảng phân công 4 thành viên theo 5 giai đoạn trong `TEAM.md`; hoàn thành Chu trình 1 (`ngay-10/bien-dai-dien.csv`); cập nhật `so-dang-ky-ai.csv` (`A10 = 2026-12`) và ẩn họ tên/MSSV ở tiêu đề `capstone/dpia-nhap.md`; tổng hợp đầy đủ 5 mục `ngay-10/kiem-dinh.md` (`v1` từ Mem B, `v2` + giải thích `H00915` từ Mem C, đề xuất `TRA_LAI` 5 điều kiện); chạy kiểm định thiếu nhân khẩu học Phần B (`scripts/thieu_nhan_khau.py --ten v2` → `ket-qua/v2-thieu-nhan-khau.*`) và hoàn thiện `capstone/checkpoint-2.md`.
- Điều học được: Việc loại bỏ thuộc tính nhạy cảm và biến đại diện (`ten_dem` V = 1.00, `thiet_bi` V = 0.20, `khu_vuc`) kết hợp cân trọng số giúp `DI` đạt `0.95`–`0.99`, nhưng không xóa sạch đánh đổi (`PP` khu vực tăng từ `0.01` lên `0.21`, giao thoa `Nữ × NOI_THANH` đạt `0.75`); đồng thời khi thiếu 15% nhãn giới tính, báo cáo khoảng cận `[0.86, 0.99]` trung thực và an toàn pháp lý hơn hẳn việc tự suy đoán từ tên.

### @thbao4545 (Mem B)

- Việc đã làm: Đồng bộ và rà soát nhất quán `capstone/khung-ai/chinh-sach-ai.md`, `capstone/khung-ai/danh-gia-tac-dong.md` và đối chiếu với `capstone/dpia-nhap.md` (cập nhật lộ trình kiểm định cho `A05`/`A08`/`A11` và đồng bộ SLA xem xét lại `EV-CN` 24 giờ); hoàn thành Chu trình 2 đo công bằng bằng tay trên 20 ứng viên (`ngay-10/tinh-tay.md`); huấn luyện và kiểm định mô hình gốc `v1` (`ket-qua/v1-*`), soạn Mục 1–2 cho `ngay-10/kiem-dinh.md` (chốt chỉ số chính `DI >= 0.80` trước khi giảm thiểu); hoàn thành thẻ vai Trưởng phòng tuyển dụng (`EO`), chạy đầy đủ kiểm định giao thoa `v1`/`v2` (`ket-qua/v1-giao-thoa.*`, `ket-qua/v2-giao-thoa.*`) và thí nghiệm Rashomon (`ket-qua/rashomon.*`) cho Mục 1–2 Phần B.
- Điều học được: Các thước đo công bằng có thể mâu thuẫn khi tỷ lệ nền khác nhau (ở Chu trình 2, Nam và Nữ đều có tỷ lệ duyệt `0.50` nhưng TPR của Nữ chỉ `0.63` so với `1.00` của Nam; ở `v1`, `PP` theo khu vực chỉ `0.01` trong khi `DI` rơi xuống `0.47`); ngay cả khi `v2` đạt `DI = 0.95`–`0.99` theo từng chiều đơn lẻ, phân tích giao thoa vẫn phát hiện ô `Nữ × NOI_THANH` có impact ratio `0.75` (KTC 95% `[0.52, 1.08]` chứa `0.80` nên chưa thể kết luận "đạt"), và thí nghiệm Rashomon cho thấy có tới `7` mô hình cùng độ chính xác (biên `0.01`) làm lật `115/977` hồ sơ với dải DI giới `0.92`–`1.00`, bác bỏ lập luận "mô hình tốt nhất buộc phải phân biệt như vậy".

### @AnK17-UIT (Mem C)

- Việc đã làm: Hoàn thành Chu trình 3 viết thư từ chối bằng lời thường kèm báo cáo Ủy ban cho hồ sơ `H01232` (`ngay-10/thu-tu-choi.md`); loại bỏ 5 biến bảo vệ/đại diện trong `ngay-10/dac-trung-v2.txt`, huấn luyện và kiểm định `v2` kết hợp `--trong-so gioi_tinh` (`ket-qua/v2-*`, so sánh `v1`); chạy giải thích cục bộ và phản thực cho hồ sơ `H00915` (`giai_thich.py`), viết ghi chép `ngay-10/lab-10.md`; chạy kiểm định Phần B Mục 3 (`khieu_nai.py` cho `v1`/`v2`) và Mục 6 (`kiem_dinh_llm.py`) trên nhánh `feat/mem-c-AnK17-UIT`.
- Điều học được: Loại biến bảo vệ/đại diện (`khu_vuc`, `gioi_tinh`, `tuoi`, `hon_nhan`, `thiet_bi`) kết hợp cân bằng trọng số giúp DI ở cả ba chiều tăng lên `0.95`–`0.99` và gánh nặng điểm cần thêm của nhóm `TINH_LAN_CAN` giảm từ `13.42` xuống `10.05`, trong khi độ chính xác chỉ giảm `0.015` (từ `0.708` xuống `0.693`); tuy nhiên PPV vẫn chênh do nhãn lịch sử vốn thiên lệch, và ở kiểm định LLM thì ngay cả khi impact ratio đạt `0.95`, mức lật khi gọi lại (`2/40`) ngang bằng khi đổi danh tính (`2/40`) cho thấy rủi ro tùy tiện ở từng cá nhân.

### @Jay-Gabriel (Mem D)

- Việc đã làm: Chép DPIA Ngày 6 (`capstone/dpia-nhap.md`) và khôi phục trọn bộ `capstone/van-hanh/charter-v0.md` đủ Ngày 2–9 từ các fork của nhóm rồi hoàn thiện mục Ngày 10 (`Công bằng và minh bạch của mô hình`); hoàn thiện trọn bộ 10 mục `capstone/khung-ai/model-card.md` (khớp toàn bộ số liệu bảng mục 7 với `ket-qua/v2-cong-bang.md` và bản tóm tắt lời thường cho ứng viên); hoàn thiện Mục 0 (Thẻ vai — vai Giám đốc vận hành chọn `PP`), chủ trì Mục 5 (Fairness Theatre — bắt đúng 6 đoạn lỗi `2, 4, 5, 7, 9, 11`), ghép đối chiếu Mục 1, 2, 3, 6 vào `ngay-10/lab-10-phan-b/tra-loi.md`; chốt `capstone/checkpoint-2.md` vượt qua `python3 -m labkit --checkpoint-2`.
- Điều học được: Báo cáo kiểm định "đẹp" của nhà cung cấp rất dễ mắc bẫy *fairness theatre* (bỏ im lặng nhóm nhỏ, rò rỉ ngưỡng trên tập kiểm định, suy đoán giới tính từ tên, ngụy biện bỏ cột nhạy cảm và chọn chỉ số sau khi nhìn kết quả); đồng thời Model card hiệu quả phải tách biệt thông số kỹ thuật cho Ủy ban với bản tóm tắt bằng lời thường, không số thập phân/thuật ngữ và có kênh khiếu nại rõ ràng cho ứng viên.
