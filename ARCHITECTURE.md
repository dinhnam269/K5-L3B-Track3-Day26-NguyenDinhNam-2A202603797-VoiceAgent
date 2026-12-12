# Voice Agent Architecture Record

Tài liệu kiến trúc hệ thống cho bài lab Day 26 Voice Agent (cá nhân: Nguyễn Đình Nam — 2A202603797, lớp L3B).

## 1. System overview

Luồng xử lý âm thanh thời gian thực đi qua pipeline cascade của Pipecat:

```text
Mic ─► WebRTC (SmallWebRTC) ─► Silero VAD ─► STT ─► LLM ◄──► search_knowledge (knowledge/faq.md)
                                                     │
Loa ◄── WebRTC (SmallWebRTC) ◄────────────── TTS ◄───┘
                                                     │
                                             logs/transcript-<session>.jsonl
```

- **Domain đã chọn:** Hỏi đáp Ký túc xá & Đời sống Sinh viên (`knowledge/faq.md`, 17 mục).
- **Người dùng mục tiêu:** Sinh viên nội trú hoặc sinh viên chuẩn bị đăng ký ở ký túc xá.
- **Phạm vi câu hỏi agent được trả lời:** Giờ đóng mở cổng, đăng ký ở KTX, tiền phòng, tiền điện nước, wifi, gửi xe, giặt sấy, nội quy nấu ăn & thiết bị điện cấm, tiếp khách, báo hỏng sửa chữa, mất thẻ từ, nhận hàng ship, chuyển/trả phòng, hỗ trợ y tế, giờ yên tĩnh, giờ làm việc Ban Quản lý. Các câu hỏi ngoài phạm vi này sẽ được từ chối lịch sự.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `STT_LANGUAGE=vi` (`AGENT_LANGUAGE=vi`) | Nhận dạng tiếng Việt tốt, dễ cấu hình cùng một `OPENAI_API_KEY` |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=150` | Phản hồi nhanh, hỗ trợ function calling ổn định, `max_tokens=150` giúp câu trả lời ngắn gọn đúng chuẩn voice |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `TTS_VOICE=marin`, `TTS_SPEED=1.1`, `TTS_INSTRUCTIONS` tiếng Việt | Giọng đọc tự nhiên, tốc độ `1.1` vừa phải không bị lê thê, hỗ trợ streaming giảm thời gian chờ |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.6`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Bật barge-in cho phép ngắt lời tự nhiên; `0.6s` tránh cắt ngang khi sinh viên ngập ngừng |
| Knowledge base | `knowledge/faq.md` (17 mục tự soạn) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm unigram + bigram bỏ dấu tiếng Việt có trọng số IDF, nhẹ và không cần vector DB |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):**
  - Bắt buộc trả lời bằng tiếng Việt, ngắn gọn (tối đa 3 câu ngắn), không dùng markdown, emoji, bảng hay gạch đầu dòng để TTS đọc tự nhiên.
  - Bắt buộc gọi tool `search_knowledge` trước khi trả lời mọi câu hỏi kiến thức và chỉ dùng thông tin từ tool trả về, không tự bịa.
  - Câu chào hỏi, cảm ơn, tạm biệt trả lời tự nhiên không cần gọi tool.
- **Xử lý khi `found=false`:** `search_knowledge` (`src/voice_agent/tools.py`) trả về `{"found": False, "results": []}` khi truy vấn rỗng hoặc điểm thấp hơn `KB_MIN_SCORE`. Prompt quy định LLM nói đúng câu từ chối (*"Xin lỗi, mình chưa có thông tin này trong tài liệu."*) và gợi ý hỏi chủ đề khác.
- **An toàn & dữ liệu log:** API key chỉ lưu trong `.env` (được `.gitignore` loại trừ). Transcript lưu ở `logs/transcript-*.jsonl` chỉ ghi lượt hội thoại `user`/`assistant`, không đưa thông tin nhạy cảm hay API key vào repo.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (đọc TTFB trong log terminal khi chạy `voice-agent run`). Mỗi cấu hình hỏi cùng ≥ 5 câu trong `eval/questions.json`.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`: `VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300`, `TTS_SPEED=1.0`) | 3.03 | 0 | 5/5 | Nghe rõ, trả lời đúng 5/5 câu (kể cả khi STT nghe nhầm nhẹ "xe máy" → "xé máy"). Độ trễ trung bình 3.03s tính từ lúc dứt lời đến lúc bot phát tiếng (bao gồm STT + LLM gọi tool + TTS). |
| 1 | Tăng `VAD_STOP_SECS=0.6` để tránh cắt ngang khi ngập ngừng | 2.61 | 0 | 5/5 | Chờ im lặng lâu hơn giúp không bị ngắt câu khi ngập ngừng; độ trễ sau khi dứt lời trung bình 2.61s (pipecat cảnh báo p99 của SmartTurn tối ưu cho `0.2s`), trả lời đúng 5/5 câu. |
| 2 | Giảm `LLM_MAX_TOKENS=150`, tăng `TTS_SPEED=1.1` (giữ `VAD_STOP_SECS=0.2`) | 2.94 | 0 | 5/5 | Thời gian ra tiếng đầu tiên trung bình 2.94s (tương đương baseline vì `max_tokens=150` không ảnh hưởng nhiều tới TTFB), nhưng tốc độ đọc `1.1` giúp tổng thời gian phát câu trả lời nhanh gọn hơn, không bị cắt lời. |
| 3 | Tăng `KB_MIN_SCORE=0.25` (giữ `VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300`, `TTS_SPEED=1.0`) | 2.60 | 1 | 5/5 | Độ trễ trung bình 2.60s. Câu 1 lượt đầu STT nghe nhầm ("Kíp trực giá") nên `found=False` và từ chối đúng quy tắc; hỏi lại thì trả lời chuẩn. Ngưỡng `0.25` chặt hơn nhưng dễ hụt nếu STT sai từ khóa. |

**Kết luận cấu hình chốt và trade-off:** Chọn kết hợp **`VAD_STOP_SECS=0.6`**, **`LLM_MAX_TOKENS=150`**, **`TTS_SPEED=1.1`** và giữ **`KB_MIN_SCORE=0.2`**.
- **Lý do & trade-off:** `VAD_STOP_SECS=0.6` (thay vì `0.2`) chấp nhận chờ im lặng thêm 0.4s để người dùng không bị cắt lời khi ngập ngừng; `LLM_MAX_TOKENS=150` + `TTS_SPEED=1.1` giữ câu trả lời ngắn gọn và đọc nhanh tự nhiên; giữ `KB_MIN_SCORE=0.2` thay vì `0.25` vì STT tiếng Việt đôi lúc nghe nhầm nhẹ (*"xe máy"* → *"xé máy"*, *"ký túc xá"* → *"kế túc xá"*), ngưỡng `0.2` vẫn bắt đúng mục trong khi câu ngoài phạm vi vẫn bị chặn (`score=0.0`).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự (*"Xin lỗi, mình chưa có thông tin này trong tài liệu."*), gợi ý chủ đề khác | Đã kiểm tra offline (`eval/questions.json`: 4/4 câu `null` đạt 100%); chờ kiểm tra bằng giọng nói |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ (quy tắc 6 trong `prompts.py`) | Chờ kiểm tra bằng giọng nói |
| Người dùng ngắt lời | Dừng phát âm thanh ngay và lắng nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Chờ kiểm tra bằng giọng nói |
| Provider lỗi 401/429/timeout | Kiểm tra sớm qua `voice-agent check --online`; ghi log lỗi rõ ràng nếu mất kết nối API | Chờ kiểm tra thực tế |
| Người dùng im lặng lâu | VAD không kích hoạt gửi audio rỗng lên STT/LLM; hệ thống giữ kết nối WebRTC chờ lượt nói tiếp theo | Chờ kiểm tra thực tế |

## 6. Reproducibility

- **Môi trường:** Python 3.12.7, framework `pipecat-ai` (cài đặt qua `pip install -e ".[dev]"` từ `pyproject.toml`).
- **Model sử dụng:** STT `gpt-4o-transcribe`, LLM `gpt-4.1-mini`, TTS `gpt-realtime-2.1-mini`, VAD Silero.
- **Lệnh kiểm tra & chạy:**
  - Kiểm tra retrieval offline: `PYTHONPATH=src python3 -m voice_agent.cli eval` (hoặc `voice-agent eval`)
  - Kiểm tra kết nối API: `voice-agent check --online`
  - Chạy agent: `voice-agent run` và mở `http://localhost:7860/client` trên Chrome/Edge.
- **Phần cứng / mạng khi đo latency:** macOS (cục bộ, Wi-Fi), sẽ cập nhật chi tiết sau khi đo thực tế.
