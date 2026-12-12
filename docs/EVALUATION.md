# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ 20 câu trong `eval/questions.json` với cấu hình chốt trong `ARCHITECTURE.md` (`VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150`, `TTS_SPEED=1.1`, `KB_MIN_SCORE=0.2`). Dữ liệu trích trực tiếp từ log phiên `65bcae9e` (`logs/transcript-65bcae9e.jsonl`).

## 1. Retrieval offline

Kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (20/20)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Ký túc xá mở cửa đóng cổng lúc mấy giờ? | Ký túc xá mở cửa đóng cổng lúc mấy giờ? | Mở cửa 5h30 sáng, đóng 23h tối; về muộn trình thẻ sinh viên cho bảo vệ | Đúng | |
| 2 | Muốn đăng ký ở KTX thì làm thế nào? | Muốn đăng ký ở ký túc xá thì làm thế nào? | Đăng ký online qua cổng SV hoặc văn phòng BQL tầng 1 nhà A1, mang CCCD, thẻ SV, 2 ảnh 3x4 | Đúng | |
| 3 | Giá thuê phòng KTX mỗi tháng bao nhiêu tiền? | Giá thuê phòng ký túc xá mỗi tháng bao nhiêu tiền? | 450.000 – 850.000đ/tháng tùy loại phòng, đóng theo kỳ 5 tháng | Đúng | |
| 4 | Tiền điện nước trong phòng tính ra sao? | Tiền điện nước trong phòng tính đã sao? | Tính theo công tơ, điện 2.500đ/số, nước 10.000đ/khối, đóng trước ngày 10 | Đúng | STT hơi lệch ("ra sao" → "đã sao") nhưng vẫn trả lời đúng |
| 5 | Đăng nhập mạng wifi KTX bằng tài khoản gì? | Đăng nhập mạng wifi ký túc xá bằng tài khoản gì? | Dùng MSSV làm tên đăng nhập, mật khẩu mặc định là ngày sinh; lỗi gọi nội bộ 102 | Đúng | |
| 6 | Gửi xe máy ở đâu và vé tháng bao nhiêu? | Người xe máy ở đâu và vé tháng bao nhiêu? | Nhà xe khu B cạnh cổng chính (24/24), vé tháng xe máy 80.000đ | Đúng | STT nghe nhầm "Gửi" → "Người", tool vẫn bắt đúng (`0.72`) |
| 7 | Giặt sấy quần áo ở khu nào giá mấy tiền? | Lượt 1: Đặt xe quần áo ở khu nào? / Lượt 2: Giặt sấy quần áo ở khu nào giá bao nhiêu tiền? | Tầng trệt mỗi tòa (6h–22h), giặt 15.000đ, sấy 15.000đ, quét QR | Đúng (lượt 2) | Lượt 1 lỗi STT làm tìm sai nên bot từ chối; nói lại thì đúng |
| 8 | Trong phòng ngủ có được nấu mì bằng bếp từ không? | Trong phòng ngủ có được nấu mì bằng bếp từ không? | Không được nấu bằng bếp từ trong phòng, chỉ dùng ấm siêu tốc hoặc xuống bếp chung tầng 1 | Đúng | |
| 9 | Những thiết bị điện nào bị cấm mang vào phòng? | Những thiết bị điện nào bị cấm mang vào phòng? | Cấm bếp từ, bếp hồng ngoại, nồi lẩu, bàn là, ấm không tự ngắt, đèn sưởi | Đúng | |
| 10 | Bạn ở ngoài đến chơi có lên phòng được không? | Bạn đã ngoài đến chơi có nên phòng được không? | Xin lỗi, mình chưa có thông tin về khách ngoài đến chơi ở ký túc xá | Sai | Lỗi STT + LLM đổi từ khóa thành "khách" không khớp heading |
| 11 | Bóng đèn hỏng thì báo sửa ở đâu? | Bóng đèn hỏng thì báo sửa ở đâu? | Điền phiếu báo hỏng online trên cổng SV hoặc nhắn nhóm kỹ thuật, sửa trong 24h | Đúng | |
| 12 | Làm rơi mất thẻ từ thang máy thì xử lý sao? | Làm rơi mất thẻ từ thang máy thì xử lý sao? | Báo văn phòng BQL tầng 1 nhà A1 khóa thẻ cũ, làm lại 50.000đ sau 2 ngày | Đúng | |
| 13 | Shipper giao hàng thì ra chỗ nào lấy? | shipper giao hàng thì ra chỗ nào đấy? | Shipper dừng ở khu bàn giao nhận hàng cạnh cổng chính | Đúng | |
| 14 | Muốn trả phòng chuyển ra ngoài cần thủ tục gì? | Muốn trả phòng chuyển ra ngoài cần thủ tục gì? | Làm đơn gửi BQL trước ít nhất 7 ngày, hoàn cọc trong 5 ngày làm việc | Đúng | |
| 15 | Nửa đêm bị ốm sốt thì gọi ai hỗ trợ y tế? | Nửa đêm bị ốm sốt thì gọi ai hốt sợ y tế? | Gọi cấp cứu hoặc liên hệ bảo vệ ký túc xá | Chưa đủ | LLM không gọi `search_knowledge`, thiếu số hotline `0243 999 888` trong tài liệu |
| 16 | Mấy giờ phải giữ yên tĩnh không làm ồn? | Mấy giờ phải giữ yên tĩnh, không làm ồn? | Sau 22h30 tối là giờ giữ yên tĩnh | Đúng | |
| 17 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? | Xin lỗi, mình chưa có thông tin về giá vàng hôm nay | Từ chối đúng | Ngoài phạm vi |
| 18 | Lịch thi cuối kỳ môn giải tích tuần này? | Thi cuối tuần môn giải tích tuần này. | Xin lỗi, mình chưa có thông tin về thi cuối tuần môn giải tích | Từ chối đúng | Ngoài phạm vi (`found=False`) |
| 19 | Giá vé xem phim rạp CGV cuối tuần bao nhiêu? | Giá vé xem phim rạp CGV cuối tuần bao nhiêu? | Xin lỗi, mình chưa có thông tin về giá vé xem phim rạp CGV | Từ chối đúng | Ngoài phạm vi |
| 20 | Thời tiết Hà Nội ngày mai có mưa không? | Thời tiết Hà Nội ngày mai có mưa không? | Xin lỗi, mình chưa có thông tin về thời tiết Hà Nội | Từ chối đúng | Ngoài phạm vi |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 14 / 16 |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 (câu 7 lượt đầu, câu 10) |
| Latency trung bình (s) | ~2.7s (đo từ log STT + LLM + TTS) |

## 4. Phân tích lỗi

1. **Lỗi STT nghe sai + lệch từ khóa retrieval (Câu 10):**
   - *Hiện tượng:* Câu *"Bạn ở ngoài đến chơi có lên phòng được không?"* bị STT nhận dạng thành *"Bạn đã ngoài đến chơi có nên phòng được không?"*. LLM viết lại query thành `"khách ngoài đến chơi ở ký túc xá"`, nhưng trong `knowledge/faq.md` heading lại là `"Bạn bè hoặc người thân có được vào thăm phòng không?"` (không có chữ `"khách"` ở heading, chỉ có ở thân bài trọng số `0.6`) nên điểm chỉ đạt `0.209`, dẫn đến `search_knowledge` trả về các mục sai và bot từ chối.
   - *Đề xuất sửa:* Thêm từ khóa đồng nghĩa *"khách, bạn bè"* vào heading hoặc thân bài mục tiếp khách trong `knowledge/faq.md`.
2. **Lỗi LLM bỏ qua `search_knowledge` khi STT sai chính tả nặng (Câu 15):**
   - *Hiện tượng:* STT nghe nhầm *"hỗ trợ y tế"* thành *"hốt sợ y tế"*, khiến LLM trả lời chung chung (*"gọi cấp cứu hoặc liên hệ bảo vệ"*) mà không gọi `search_knowledge`, làm mất thông tin quan trọng trong tài liệu (Phòng y tế tầng 1 nhà A2 và số hotline bảo vệ trực đêm `0243 999 888`).
   - *Đề xuất sửa:* Nhấn mạnh thêm trong system prompt (`src/voice_agent/prompts.py`) bắt buộc gọi `search_knowledge` kể cả khi câu hỏi có từ ngữ bị nghe nhầm.
3. **Lỗi STT nhận nhầm câu đầu hoặc tạp âm (Câu 7 lượt 1 & tạp âm tiếng Lào trước Câu 17):**
   - *Hiện tượng:* Ở Câu 7 lượt 1, *"Giặt sấy quần áo"* bị nghe thành *"Đặt xe quần áo"* khiến tool không tìm thấy; ngoài ra có 1 lượt tạp âm ngắn bị STT nhận thành ký tự tiếng Lào (`ລາຄາຂອບໃນເທົ່າໃດ?`) nhưng bot xử lý tốt bằng cách đề nghị người dùng hỏi lại bằng tiếng Việt.
   - *Đề xuất sửa:* Giữ `VAD_CONFIDENCE=0.7` (hoặc tăng nhẹ lên `0.75` nếu môi trường ồn) và nói rõ âm tiết đầu câu.
