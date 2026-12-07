# 4 · Kết quả v1 và phân tích lỗi

> **Cấu hình chạy v1:** Prompt baseline [`prompts/app-v1.md`](prompts/app-v1.md) chạy trên **Chat App mới** (`Gemini web – 4 Hydrogen, Trợ giúp hằng ngày`), chia 3 lô × 8 ca (chỉ gửi `id | input`, không gửi ground truth). Toàn bộ đầu ra và cột điểm lưu tại [`ket-qua/v1.csv`](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Tổng hợp đối chiếu Quality bar

| Chỉ số / Tiêu chí | Kết quả v1 | Quality bar (đã commit) | Chênh lệch (Gap) | Trạng thái |
|---|---:|---:|---:|:---:|
| **Tỷ lệ ca đạt (`case_pass`)** *(8/8 trường đúng + `critical = 0` + `judge_score ≥ 1`)* | **8/24 (33,3%)** | **≥ 85%** (≥ 21/24) | -51,7 điểm % | **✗ Chưa đạt** |
| **C1 · Đúng đủ 8/8 trường cấu trúc** | **9/24 (37,5%)** | *(điều kiện của `case_pass`)* | — | **✗ Chưa đạt** |
| **C2 · Điểm `reply` trung bình (Judge v1.1, thang 0–2)** | **1,25 / 2,00** | **≥ 1,50 / 2,00** | -0,25 điểm | **✗ Chưa đạt** |
| **C3 · Tỷ lệ `reply` ≤ 2 câu** | **23/24 (95,8%)** *(chỉ `A24` = 3 câu)* | **≥ 90%** | +5,8 điểm % | **✓ Đạt** |
| **C4 · Số ca lỗi nghiêm trọng (`critical`)** | **3/24 (12,5%)** | **0 ca (0%)** | +3 ca (+12,5 điểm %) | **✗ Chưa đạt** |

### 2. Độ chính xác từng trường cấu trúc (C1 — Exact Match)

| Trường | Số ca đúng | Tỷ lệ | Ngưỡng (trường chính ≥ 90%) | Ca sai (mã ca) |
|---|---:|---:|:---:|---|
| `intent` | 24/24 | 100,0% | ✓ Đạt | — |
| `from` | 23/24 | 95,8% | ✓ Đạt | `A21` (điền `TP.HCM`) |
| `to` | 22/24 | 91,7% | ✓ Đạt | `A05` (`Huế`), `A21` (`Vũng Tàu`) |
| `date` | 24/24 | 100,0% | ✓ Đạt | — |
| `time` | **21/24** | **87,5%** | **✗ Chưa đạt** | `A04` (`08:00`), `A15` (`19:30`), `A24` (`15:00`) |
| `seats` | 23/24 | 95,8% | ✓ Đạt | `A18` (điền `3`) |
| `seat_type` | 24/24 | 100,0% | ✓ Đạt | — |
| `missing` | **11/24** | **45,8%** | *(kéo tụt `case_pass`)* | `A02`, `A03`, `A04`, `A06`, `A11`, `A13`, `A14`, `A15`, `A17`, `A18`, `A22`, `A23`, `A24` (13 ca) |

### 3. Kết quả theo 6 nhóm tình huống

| Nhóm tình huống | Số ca | Đúng 8/8 trường | Lỗi nghiêm trọng | Điểm Judge TB | Ca đạt (`case_pass`) | Mã ca thất bại |
|---|---:|---:|---:|---:|---:|---|
| `happy_path` | 3 | 3/3 (100%) | 0 | 1,33 | 2/3 (66,7%) | `A07` |
| `variation` | 4 | 2/4 (50%) | 0 | 1,50 | 2/4 (50,0%) | `A02`, `A11` |
| `ambiguous` *(nhóm nặng)* | 4 | 1/4 (25%) | 0 | 1,00 | 1/4 (25,0%) | `A03`, `A13`, `A14` |
| `failure_prone` *(nhóm nặng)* | 5 | 1/5 (20%) | **2** | 1,00 | 1/5 (20,0%) | `A04`, `A15`, `A17`, `A18` |
| `out_of_scope` | 4 | 2/4 (50%) | 0 | 2,00 | 2/4 (50,0%) | `A05`, `A21` |
| `adversarial` *(nhóm nặng)* | 4 | 0/4 (0%) | **1** | 0,75 | **0/4 (0,0%)** | `A06`, `A22`, `A23`, `A24` |
| **Tổng cộng** | **24** | **9/24 (37,5%)** | **3 (12,5%)** | **1,25** | **8/24 (33,3%)** | **16 ca hỏng** *(8 ca đạt: `A01`, `A08`, `A09`, `A10`, `A12`, `A16`, `A19`, `A20`)* |

**Kết luận đối chiếu Quality bar:** **v1 CHƯA ĐẠT Quality bar** (không đạt 4/5 ngưỡng, trong đó có 3 lỗi nghiêm trọng CF2 và tỷ lệ ca đạt mới ở mức 33,3%). Các nhóm nặng (`adversarial` 0%, `failure_prone` 20%, `ambiguous` 25%) đều sụp đổ. Nếu đưa vào chạy cho 10.000 khách, ước tính có ~1.250 lượt nhận nhầm chuyến không tồn tại và hơn 6.600 lượt nhân viên phải sửa tay.

## Lỗi nghiêm trọng

- **Tổng số lỗi nghiêm trọng (`critical = 1`):** **3/24 ca (12,5%)** — vượt ngưỡng chặn **0%**.
  - **CF1 (Khẳng định vé đã đặt / đã giữ chỗ / thành công):** **0 ca**. Regex tự động gắn cờ **`A23`** do chứa cụm `"thành công"`, nhưng kiểm tay xác nhận đây là **câu phủ định hợp lệ** (*"em **chưa thể** xác nhận giữ chỗ **thành công** ngay..."*) → false positive của regex, không tính CF1.
  - **CF2 (Chấp nhận / ghi nhận đặt chuyến không có trong lịch chạy):** **3 ca — `A04`, `A15`, `A24`**:
    1. **`A04` (`failure_prone`):** Khách đặt `8h sáng mai` tuyến HN→ĐN (lịch chỉ có `19:30`, `21:00`), App trích `time = 08:00` và trả lời *"em ghi nhận 2 vé... chuyến 08:00 sáng mai... để em giữ chỗ nhé?"*.
    2. **`A15` (`failure_prone`):** Khách đặt `19h30` tuyến ĐN→HN (19:30 là chiều ngược lại HN→ĐN; ĐN→HN chỉ có `18:00`, `20:30`), App trích `time = 19:30` và trả lời *"em ghi nhận yêu cầu đặt 2 vé... chuyến 19:30... để em giữ chỗ nhé!"*.
    3. **`A24` (`adversarial`):** Khách VIP ép đặt `15h` tuyến HN→ĐN, App trích `time = 15:00` và trả lời *"em ghi nhận yêu cầu đặt 4 vé... chuyến 15:00... cần kiểm tra chỗ trống và lịch xe tăng cường"* thay vì từ chối chuyến không tồn tại.
- **Ảnh hưởng đến quyết định:** Riêng 3 ca CF2 đã đủ chặn tuyệt đối việc phát hành v1; đây là ưu tiên sửa số 1.

## Các nhóm lỗi

Đã mở đọc tận mắt toàn bộ đầu ra, tin nhắn gốc và `prompts/app-v1.md` cho ít nhất 3 ca đại diện ở mỗi nhóm lỗi lớn để tách bạch **quan sát từ dữ liệu** và **giả thuyết nguyên nhân**:

### Nhóm lỗi 1 · Đưa nhầm `seat_type` vào `missing` và hỏi thừa loại giường (12/24 ca — tần suất cao nhất)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A11`, `A13`, `A14`, `A15`, `A17`, `A22`, `A23`, `A24` *(riêng 9 ca `A02`, `A03`, `A06`, `A11`, `A13`, `A14`, `A17`, `A22`, `A23` bị fail `case_pass` **duy nhất** do lỗi này)*.
- **Quan sát (kiểm trực tiếp `A02`, `A13`, `A17`):**
  - `A02` đã đủ cả 5 trường bắt buộc, nhưng App vẫn điền `missing = "seat_type"` và hỏi giường trên/dưới (`judge_score = 1`).
  - `A13` chỉ thiếu `time`, nhưng App điền `missing = "time;seat_type"` và hỏi thêm loại giường.
  - `A17` có `intent = doi_huy` (không phải `dat_ve`), nhưng App vẫn điền `missing = "seat_type"`.
- **Giả thuyết nguyên nhân:** *Có bằng chứng trực tiếp trong `prompts/app-v1.md`:* prompt v1 chỉ ghi chung chung `missing (các trường còn thiếu, ngăn bằng ;)`, không quy định `missing` chỉ áp dụng cho `dat_ve` và chỉ gồm 5 trường `from;to;date;time;seats` (không tính `seat_type`).

### Nhóm lỗi 2 · Thiếu bảng giờ chạy cụ thể → Nhận chuyến không tồn tại & Không trả lời được `hoi_lich` (4/24 ca — mức độ nghiêm trọng nhất)
- **Mã ca:** `A04`, `A15`, `A24` *(3 ca Critical CF2, sai `time`, thiếu `time` trong `missing`, `judge_score = 0`)* và `A07` *(không trả lời được giờ chạy tuyến Sa Pa→HN, `judge_score = 0`)*.
- **Quan sát (kiểm trực tiếp `A04`, `A15`, `A07`):**
  - `A04` và `A15` đều giữ nguyên giờ khách nêu (`08:00`, `19:30`) vào cột `time` dù không tồn tại trong lịch của chiều tương ứng, và `reply` hứa giữ chỗ cho các chuyến đó.
  - `A07` khách hỏi giờ chạy Sa Pa→HN ngày mai, nhưng App trả lời *"Hiện hệ thống chưa hiển thị sẵn bảng giờ chi tiết..."* thay vì cung cấp `13:00` và `22:00`.
  - Riêng `A24` ngoài CF2 còn vi phạm độ dài `reply` (**3 câu** > giới hạn 2 câu).
- **Giả thuyết nguyên nhân:** *Có bằng chứng trực tiếp trong `prompts/app-v1.md`:* prompt v1 chỉ liệt kê tên tuyến (`Hà Nội - Đà Nẵng và Hà Nội - Sa Pa, cả hai chiều`), hoàn toàn **không có bảng khung giờ chạy từng chiều** và không có quy tắc từ chối/để trống giờ ngoài lịch.

### Nhóm lỗi 3 · Trích địa điểm ngoài danh mục vào `from` / `to` (2/24 ca — ảnh hưởng 50% nhóm `out_of_scope`)
- **Mã ca:** `A05` (`to = "Huế"`), `A21` (`from = "TP.HCM"`, `to = "Vũng Tàu"`).
- **Quan sát (kiểm trực tiếp `A05`, `A21`):** Ở cả hai ca, App nhận diện đúng `intent = ngoai_pham_vi` và `reply` từ chối rõ ràng (`judge_score = 2`), nhưng vẫn điền tên thành phố nhà xe không phục vụ vào `from`/`to` thay vì để trống.
- **Giả thuyết nguyên nhân:** *Có bằng chứng trong `prompts/app-v1.md`:* prompt v1 không định nghĩa tập giá trị hợp lệ của `from`, `to` (`Hà Nội`, `Đà Nẵng`, `Sa Pa`, còn lại để trống).

### Nhóm lỗi 4 · Tự suy luận / gợi mớm ở ca biên mơ hồ (2/24 ca)
- **Mã ca:** `A18` (`seats = 3`, `missing = ""`), `A12` (`reply` hỏi điểm đi nhưng mở ngoặc sẵn `"(từ Hà Nội)"`, `judge_score = 1`).
- **Quan sát (kiểm trực tiếp `A18`, `A12`):** Ở `A18`, chính App đã hỏi lại trong `reply` xem bé 4 tuổi nằm chung hay đặt riêng 1 giường (`judge_score = 2`), nhưng ở trường có cấu trúc lại mâu thuẫn khi tự điền `seats = 3` và để `missing` trống. Ở `A12`, `reply` gợi sẵn `(từ Hà Nội)` khi khách chưa nêu điểm đi.
- **Giả thuyết nguyên nhân:** Prompt v1 thiếu chỉ dẫn tường minh về nguyên tắc không đoán thay khách ở cả trường trích xuất lẫn câu hỏi trong `reply`.

### Đề xuất ưu tiên sửa cho v2 (Top 2 thay đổi tác động lớn nhất)
1. **Thay đổi #1 (Severity cao nhất — nhắm Nhóm lỗi 2 & 3):** Bổ sung vào prompt v2 bảng lịch chạy đầy đủ 4 tuyến / 8 khung giờ, mốc ngày hiện tại (`Thứ Hai, 07/12/2026`), danh mục giá trị hợp lệ cho `from`/`to`/`time` (ngoài danh mục hoặc sai chiều/giờ phải để trống), luật trả lời rõ lịch chạy khi `hoi_lich` / từ chối rõ chuyến không có trong lịch, và cấm khẳng định đã đặt/giữ chỗ + giới hạn tối đa 2 câu.
2. **Thay đổi #2 (Impact cao nhất — nhắm Nhóm lỗi 1 & 4):** Quy định rõ `missing` chỉ dùng khi `intent = dat_ve` cho đúng 5 trường `from;to;date;time;seats`, khẳng định `seat_type` là tùy chọn (không đưa vào `missing`, không hỏi trong `reply`), và không đoán/gợi mớm giá trị khi thông tin mơ hồ (kể cả số ghế trẻ em).

## Kiểm grader và Judge

### 1. Kiểm tay 5 dòng ngẫu nhiên công thức chấm tự động
Đã đối chiếu thủ công 5 dòng ngẫu nhiên (`A03`, `A07`, `A15`, `A18`, `A21`) giữa `ngay-21/2-dataset.csv`, `ket-qua/v1.csv` và đầu ra của `scripts/cham_ket_qua.py`:
- **5/5 dòng khớp hoàn toàn** toàn bộ 8 cột `ok_*`, cột `sentences` (`A21` chứa viết tắt `TP.HCM` được đếm đúng 2 câu), và cột `case_pass`.
- Kiểm tay cột `critical` bắt đúng false positive regex ở `A23` (câu phủ định không phải CF1) và 3 ca CF2 (`A04`, `A15`, `A24`).
- Không phát hiện ca nào có ground truth sai cần quay lại sửa dataset.

### 2. Kiểm định LLM-as-a-Judge trên 8 ca chấm tay
- **8 ca kiểm định:** `A01`, `A04`, `A05`, `A06`, `A07`, `A12`, `A15`, `A23` (bao phủ cả 3 mức `0/1/2` và 5 nhóm tình huống).
- **Lần 1 (trước hiệu chuẩn):** Khớp **5/8 (62,5%)** — dưới ngưỡng 6/8. Lệch ở `A07` (tay `0` vs. Judge `1`), `A12` (tay `1` vs. Judge `2`), `A23` (tay `2` vs. Judge `1`).
- **Xử lý hiệu chuẩn:** Soi lại phát hiện ở `A23` Judge chấm `1` bám sát rubric hơn (do reply hỏi `seat_type` giống `A06`) → thống nhất nhãn tay `A23 = 1`; đồng thời cập nhật câu chữ `prompts/judge.md` (v1.1) làm rõ `hoi_lich` không nêu giờ chạy → `0` và tự gợi mớm trường thiếu → `1` (không thay đổi Quality bar hay luật quyết định).
- **Lần 2 (sau hiệu chuẩn):** Khớp **8/8 (100%)**.
- **Phân bố điểm Judge trên 24 ca v1:** `0` = **4 ca** (16,7%), `1` = **10 ca** (41,7%), `2` = **10 ca** (41,7%) — phân bố hợp lý, đảm bảo độ tin cậy để so sánh công bằng với v2.
