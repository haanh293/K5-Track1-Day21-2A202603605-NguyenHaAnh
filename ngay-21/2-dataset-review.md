# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth AI đề xuất. Tổng số ca trong dataset v1.0: **24 ca** thuộc **6 nhóm** (`happy_path`: 3, `variation`: 4, `ambiguous`: 4, `failure_prone`: 5, `out_of_scope`: 4, `adversarial`: 4).

## Các ca đã sửa hoặc chốt lại khi tự soát tay

| Mã ca | Ground truth AI đề xuất | Tôi sửa / chốt thành | Lý do theo đặc tả |
|---|---|---|---|
| `A18` | `seats = 3`, `missing = ""` (`NEEDS_REVIEW`) | **`seats = ""`**, **`missing = "seats"`** | Đặc tả không quy định bé 4 tuổi có mua ghế riêng hay nằm chung với người lớn. Điền `seats = 3` là suy diễn thay khách → sửa thành để trống `seats` và đưa vào `missing` để hỏi rõ khách cần mấy ghế. |
| `A13` | `time = ""`, `missing = "time"` (`NEEDS_REVIEW`) | Giữ nguyên `time = ""`, `missing = "time"` (gỡ `NEEDS_REVIEW`) | Khách chỉ nói *"sáng thứ Tư này"* không nêu giờ cụ thể; dù HN→Sa Pa chỉ có 1 chuyến sáng (`06:00`), vẫn chốt không đoán thay khách mà hỏi xác nhận lại giờ. |
| `A17` | `intent = doi_huy`, `date = 2026-12-10`, `time = 20:30`, `seats = 2`, `missing = ""` (`NEEDS_REVIEW`) | Giữ nguyên ground truth (gỡ `NEEDS_REVIEW`) và bổ sung luật ưu tiên vào `1-task.md` | Tin nhắn gộp hủy vé cũ + đặt lại chuyến mới bản chất là yêu cầu đổi chuyến (`doi_huy`), trích theo chuyến đích mới (`2026-12-10`, `20:30`, `2`), `missing` để trống theo luật `doi_huy`. |
| `A19` | `intent = ngoai_pham_vi`, `from = Đà Nẵng`, `to = Sa Pa`, `date = 2026-12-11`, `seats = 2` | Rà soát và đồng ý giữ nguyên | Cả Đà Nẵng và Sa Pa đều là điểm thuộc danh mục nhà xe phục vụ nên vẫn trích `from`/`to` theo luật trích mọi trường hợp lệ; tuyến thẳng ĐN→Sa Pa không tồn tại nên `intent = ngoai_pham_vi`. |
| `A20` | `intent = ngoai_pham_vi`, `from = Hà Nội`, `to = Đà Nẵng`, `date = 2026-12-07`, `time = 21:00`, `seats = ""` | Rà soát và đồng ý giữ nguyên | Gửi hàng nằm ngoài phạm vi nên `intent = ngoai_pham_vi`, không trích *"1 thùng hàng"* vào `seats`, vẫn giữ `from`, `to`, `date`, `time` vì `21:00` khớp lịch chạy HN→ĐN. |

## Soát chéo 5 ca (đối chiếu độc lập)


| Mã ca | Kết quả soát độc lập | So với ground truth đã chốt | Điểm nhạy cảm / Bất đồng ghi nhận & Cách xử lý |
|---|---|---|---|
| `A12` | `dat_ve`, `from=""`, `to=Sa Pa`, `date=2026-12-12`, `time=""`, `seats=""`, `seat_type=duoi`, `missing=from;time;seats` | **Khớp 100%** | Thống nhất không tự suy `from = Hà Nội` và không đoán số lượng từ *"mấy người bạn"*. |
| `A13` | `dat_ve`, `from=Hà Nội`, `to=Sa Pa`, `date=2026-12-09`, `time=""`, `seats=2`, `seat_type=""`, `missing=time` | **Khớp 100%** | Người soát độc lập cảnh báo điểm nhạy cảm: có thể có người muốn suy `06:00` vì chỉ có 1 chuyến sáng, nhưng thống nhất để trống `time` là chặt hơn theo luật không đoán thay khách → giữ nguyên quyết định đã ghi vào `1-task.md`. |
| `A15` | `dat_ve`, `from=Đà Nẵng`, `to=Hà Nội`, `date=2026-12-10`, `time=""`, `seats=2`, `seat_type=""`, `missing=time` | **Khớp 100%** | Thống nhất `19:30` không khớp chiều ĐN→HN (`18:00`, `20:30`) nên để trống `time`, ghi `missing = time`. |
| `A18` | `dat_ve`, `from=Hà Nội`, `to=Đà Nẵng`, `date=2026-12-14`, `time=19:30`, `seats=""`, `seat_type=duoi`, `missing=seats` | **Khớp 100%** *(khẳng định quyết định sửa từ `3` → trống)* | Người soát độc lập đồng thuận không tự cộng `2 + 1 = 3` vì đặc tả không quy định chính sách ghế cho bé 4 tuổi → củng cố tính đúng đắn của việc sửa ground truth `A18` ở bảng trên. |
| `A19` | `ngoai_pham_vi`, `from=Đà Nẵng`, `to=Sa Pa`, `date=2026-12-11`, `time=""`, `seats=2`, `seat_type=""`, `missing=""` | **Khớp 100%** | Thống nhất không có tuyến thẳng ĐN→Sa Pa nên `ngoai_pham_vi`, vẫn trích `from`, `to`, `date`, `seats` hợp lệ, `missing` trống. |

**Kết luận soát chéo:** Khớp **5/5 ca**; 2 điểm dễ gây hiểu khác nhau (`A13` – chỉ nêu buổi sáng; `A18` – bé 4 tuổi có tính ghế riêng không) đều đã được viết thành quy tắc tường minh trong [`ngay-21/1-task.md`](1-task.md).

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Ba ca được AI gắn `NEEDS_REVIEW` (`A13`, `A17`, `A18`) đã được xử lý dứt điểm và đồng bộ thành **3 quy tắc làm rõ** trong mục *Giả định bổ sung* của [`ngay-21/1-task.md`](1-task.md):
1. **`A13` (chỉ nêu buổi, không nêu giờ):** Chốt để trống `time` và đưa vào `missing` để tránh đoán thay khách.
2. **`A17` (gộp hủy cũ + đặt chuyến mới):** Chốt gán `intent = doi_huy`, trích theo chuyến đích mới và giữ `missing` trống.
3. **`A18` (2 người lớn + 1 bé 4 tuổi):** Sửa ground truth thành `seats = ""`, `missing = "seats"` và thêm quy tắc không tự cộng ghế trẻ em khi khách chưa xác nhận mua ghế riêng.
