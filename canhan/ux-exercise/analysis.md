# Phân tích UX – Chatbot NEO – Vietnam Airlines
**Mã dự án:** 2A202600011  
**Đề tài:** Vietnam Airlines – Chatbot NEO
**Ngày test:** 08/04/2026  

---

## A. Phân tích 4 Paths (dựa trên test case thực tế)

---

### 1. Đúng (Correct Path)
> User hỏi rõ ràng → NEO trả lời chính xác, chi tiết và hữu ích.

**Câu hỏi test:**
> *"Cách check-in online cho chuyến bay Vietnam Airlines như thế nào?"*

**Phản hồi của NEO:**
- Liệt kê đúng 6 bước cụ thể
- Có link trực tiếp đến trang làm thủ tục
- Nêu rõ thời gian áp dụng: **24h đến 1h trước giờ bay**
- Phạm vi áp dụng: Vietnam Airlines, Pacific Airlines, Vasco
- Có link hướng dẫn hình ảnh đính kèm

**Đánh giá:**  
Trả lời chuẩn, đầy đủ, có link click được. Đây là path hoạt động tốt nhất hiện tại.  
Điểm yếu nhỏ: Không có quick-action button (chỉ text + link), không có confidence indicator.

---

### 2. Không chắc (Uncertain Path)
> User hỏi mơ hồ hoặc thiếu ngữ cảnh → NEO không đoán mò mà chủ động hỏi lại.

**Câu hỏi test 1:**
> *"Vé của tôi thế nào?"*

→ NEO nhầm sang luồng check-in, đưa hướng dẫn, sau đó mới hỏi lại:  
*"Quý khách vui lòng cho biết thông tin nào trên vé cần được hỗ trợ kiểm tra ạ?"*

**Câu hỏi test 2:**
> *"Chuyến bay VN456 ngày mai từ Đà Nẵng đi Hà Nội có delay không?"*

→ NEO xác nhận số hiệu + ngày bay, sau đó yêu cầu mã đặt chỗ (PNR) để kiểm tra chi tiết.

**Đánh giá:**  
NEO an toàn, không đưa thông tin sai.  
Điểm yếu: Phải qua nhiều lượt hỏi lại → user mất kiên nhẫn. Thiếu quick reply buttons để user chọn nhanh.

---

### 3. Sai (Wrong Path)
> NEO trả lời không đúng hoặc không đủ — và không xử lý được khi user chỉ ra lỗi.

**Câu hỏi test 1:**
> *"Hành lý ký gửi miễn phí cho vé Economy class là bao nhiêu kg?"*

→ NEO đưa thông tin chung (23kg nội địa), nhưng sau đó lại yêu cầu mã đặt chỗ dù đây là câu hỏi thông tin chung — không cần PNR.

**Câu hỏi test 2 (phản hồi của user sau khi NEO sai):**
> *"Bạn trả lời sai rồi, không tìm được nguồn, không giúp được vấn đề tôi gặp phải."*

→ NEO **lặp lại y nguyên câu trả lời cũ**, không xin lỗi, không sửa, không đưa phương án khác.

**Đánh giá:**  
Không có cơ chế xử lý feedback tiêu cực.  
Không có nút "Sửa nhanh" hay "Undo".  
User cảm thấy máy móc và bị bỏ qua.

---

### 4. Mất tin (Loss of Trust Path)
> NEO sai hoặc không hỗ trợ được → user bắt đầu mất lòng tin.

**Câu hỏi test:**
> *"Thời tiết tại sân bay Nội Bài hôm nay thế nào?"*

→ NEO thừa nhận giới hạn:  
*"NEO hiện chưa có thông tin về thời tiết tại sân bay Nội Bài hôm nay..."*  
→ Đưa số điện thoại hỗ trợ + nút "Gặp tư vấn viên".

**Khi user tiếp tục phản hồi tiêu cực:**  
→ NEO lặp lại **y hệt câu trả lời cũ**. Không có phản hồi cảm xúc, không có fallback thông minh.

**Đánh giá:**  
Có nút "Gặp tư vấn viên" — đây là điểm tốt.  
Không có xử lý cảm xúc khi user bực ("Tôi xin lỗi vì chưa giúp được bạn...").  
Không có pop-up fallback chủ động: "Bạn có muốn gặp nhân viên không?".  
Không có nút tắt/thoát rõ ràng — user dễ bỏ chat.

---

## B. Sketch As-is → To-be

---

### As-is (Trạng thái hiện tại)

**Giao diện:**
- Khung chat trắng, logo Vietnam Airlines, lời chào thân thiện từ NEO
- Phản hồi: text thuần + bullet points + link
- Luôn hỏi lại xác nhận / yêu cầu mã PNR
- Khi out-of-scope hoặc bị phản hồi tiêu cực: lặp lại câu trả lời cũ + nút "Gặp tư vấn viên"
- Disclaimer nhỏ ở dưới: *"NEO may make mistakes, please check important information"*

**Điểm yếu chính:**
- Không có quick reply buttons
- Không có confidence indicator
- Không có nút "Sửa nhanh / Undo"
- Không xử lý được feedback tiêu cực từ user

---

### To-be (Phiên bản cải thiện đề xuất)

#### Correct path 
- Giữ chất lượng trả lời tốt
- Thêm **confidence indicator màu xanh** (ví dụ: ✔ Độ chắc chắn cao)
- Thêm **quick-action buttons** thay vì chỉ text: `Mở website` | `Xem hướng dẫn chi tiết` | `Hỏi thêm`

#### Uncertain path 🟡
- Thay vì chỉ hỏi lại bằng text, hiển thị **4 nút gợi ý nhanh**:  
  `Trạng thái vé` | `Check-in` | `Hoàn đổi vé` | `Hành lý`
- Thêm **indicator màu vàng**: NEO đang cần xác định rõ hơn

#### Wrong path 
- Tách thông tin chung ra trước, không hỏi PNR ngay
- Khi user chỉ ra lỗi: hiển thị nút nổi **"Sai rồi, sửa giúp"** + **"Tôi xin lỗi, thử lại nhé"**
- Thêm gợi ý danh mục thay thế (1 chạm)

#### Loss of trust path 
- NEO chủ động pop-up khi phát hiện feedback tiêu cực:
  > *"Bạn có vẻ chưa hài lòng. Bạn muốn:"*  
  > `Gặp tư vấn viên ngay` | `Thử hỏi lại` | `Kết thúc chat`
- Thêm **indicator màu đỏ**
- Không lặp lại câu trả lời cũ
- Khi chuyển tư vấn viên: kéo theo toàn bộ lịch sử chat

---

### Bảng so sánh As-is vs To-be

| Path | As-is (Hiện tại) | To-be (Đề xuất) |
|---|---|---|
| **Correct** | Text + link, không có button | Confidence indicator xanh + quick-action buttons |
| **Uncertain** | Hỏi lại nhiều lần bằng text | 4 nút gợi ý nhanh + indicator vàng |
| **Wrong** | Lặp lại câu cũ, không sửa | Nút "Sửa nhanh" + xin lỗi + gợi ý thay thế |
| **Loss of trust** | Lặp lại + chỉ có nút "Gặp tư vấn viên" | Pop-up 3 lựa chọn + indicator đỏ + không lặp lại |

---

## C. Tóm tắt cải thiện chính

1. **Giảm friction**: Bớt số lần yêu cầu PNR cho các câu hỏi thông tin chung
2. **Quick reply buttons**: Hiển thị ngay khi mở chat và khi NEO không chắc
3. **Xử lý feedback tiêu cực thông minh**: Không lặp lại câu cũ, có phản hồi cảm xúc
4. **Confidence indicator**: Xanh / Vàng / Đỏ tùy mức độ chắc chắn
5. **Fallback chủ động**: Pop-up tự động khi phát hiện user bực, không chờ user tự tìm nút thoát