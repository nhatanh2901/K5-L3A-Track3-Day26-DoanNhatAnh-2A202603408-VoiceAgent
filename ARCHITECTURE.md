# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. Các mục chưa đo phải ghi rõ trạng thái thay vì tạo số liệu giả.

## 1. System overview

Hệ thống sử dụng **Pipecat** kết hợp **Gemini Live API** (`GeminiLiveLLMService`, kiến trúc *speech-to-speech* realtime — Bài nâng cao E) để xử lý hội thoại tiếng Việt theo thời gian thực qua WebRTC (`http://localhost:7860/client`).

```text
Mic ─► WebRTC ─► VAD (Silero) ─► GeminiLiveLLMService (Audio In/Out + LLM) ◄──► search_knowledge
                                          │                                         (knowledge/faq.md)
Loa ◄── WebRTC ◄──────────────────────────┘
                                          └─► Assistant Aggregator ─► logs/transcript-<session>.jsonl
```

(Ngoài ra pipeline vẫn hỗ trợ chế độ cascade `STT → LLM → TTS` qua `LLM_PROVIDER=openai|anthropic`, `STT_PROVIDER=openai|deepgram`, `TTS_PROVIDER=openai|cartesia` trong `.env`.)

- **Domain đã chọn:** Trung tâm Hỗ trợ Sinh viên & Quy chế Học vụ (18 mục FAQ trong `knowledge/faq.md`).
- **Người dùng mục tiêu:** Sinh viên đại học cần tra cứu nhanh quy chế học vụ, đăng ký tín chỉ, học phí, học bổng, bảo lưu, thi cử, ký túc xá và dịch vụ sinh viên bằng giọng nói.
- **Phạm vi câu hỏi:** Chỉ trả lời các câu hỏi nằm trong 18 mục của `knowledge/faq.md`; các câu ngoài phạm vi (thời tiết, giá vé xe buýt, điểm chuẩn, thực đơn căn tin…) được từ chối lịch sự.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT + LLM + TTS (Speech-to-speech) | `gemini_live` / `gemini-2.5-flash-native-audio-latest` | `temperature=0.3`, `max_tokens=300`, `voice=Aoede`, `language=vi` | Xử lý âm thanh đầu vào/đầu ra trực tiếp bằng một kết nối `GEMINI_API_KEY`, giảm độ trễ so với cascade 3 chặng và hỗ trợ function calling `search_knowledge`. |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.4`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Cân bằng giữa tốc độ phản hồi và tránh cắt lời khi người dùng ngập ngừng tiếng Việt; cho phép barge-in tự nhiên. |
| Knowledge base | `knowledge/faq.md` (18 mục tự biên soạn) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm từ khoá có trọng số IDF và bỏ dấu tiếng Việt (`src/voice_agent/knowledge.py`), đạt 94% (17/18) trên `eval/questions.json`. |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc trả lời bằng tiếng Việt, tối đa 3 câu ngắn, không dùng markdown/emoji/bảng để đọc tự nhiên qua TTS.
- **Gọi tool bắt buộc:** Với mọi câu hỏi kiến thức, LLM phải gọi `search_knowledge` trước khi trả lời và chỉ sử dụng nội dung tool trả về.
- **Xử lý `found=false`:** Khi điểm khớp nhỏ hơn `KB_MIN_SCORE` (`0.2`), tool trả về `found=false` và bot phải trả lời đúng mẫu từ chối (`"Xin lỗi, mình chưa có thông tin này trong tài liệu."`) rồi gợi ý chủ đề khác, không tự suy đoán.
- **An toàn & bảo mật:** Không lưu API key vào code/repo (`.env` nằm trong `.gitignore`, kiểm tra tự động trong `tests/test_release_safety.py`). Transcript chỉ lưu `role`, `text`, timestamp và cờ `interrupted`/`greeting` tại `logs/transcript-<session>.jsonl`.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`VAD_STOP_SECS=0.2`, `Aoede`) | — | — | — | Cấu hình cài đặt mặc định của đề bài |
| 1 | `VAD_STOP_SECS=0.4` | — | — | — | Cấu hình đang dùng |
| 2 | `VAD_STOP_SECS=0.8` | — | — | — | Thử nghiệm tăng thời gian chờ im lặng |
| 3 | `ALLOW_INTERRUPTIONS=false` hoặc đổi `TTS_VOICE=Charon` | — | — | — | Thử nghiệm ngắt lời hoặc giọng đọc |

Kết luận cấu hình chốt và trade-off: Cấu hình đang dùng là `VAD_STOP_SECS=0.4`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` và giọng `Aoede`. Thời gian chờ 0.4 giây được chọn để cân bằng phản hồi nhanh với việc người dùng ngập ngừng; bật ngắt lời cho phép hội thoại tự nhiên hơn.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự (`found=false`), gợi ý chủ đề khác | Đã kiểm tra offline (`voice-agent eval`: 3/4 ngoài phạm vi) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ | Đã cấu hình trong system prompt (quy tắc 6) |
| Người dùng ngắt lời | Dừng phát âm thanh ngay và nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Đã bật cấu hình |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo rõ mã lỗi HTTP 401/403/429 trước khi chạy | Đã kiểm tra (`cli.py:ping_provider`) |
| Người dùng im lặng lâu | Không tự ngắt phiên, chờ lượt nói tiếp theo | Mặc định của pipeline |

## 6. Reproducibility

- **OS & Python:** Windows, Python `3.13.5`
- **Thư viện chính:** `pipecat-ai==1.18.0`, `google-genai==3.9.0`, `onnxruntime==1.32.0`, `python-dotenv==1.2.4`
- **Model:** `gemini-2.5-flash-native-audio-latest` (Gemini Live API)
- **Lệnh kiểm tra & chạy:**
  - `ruff check . && pytest -q`
  - `voice-agent check --online`
  - `voice-agent eval`
  - `voice-agent run` (mở `http://localhost:7860/client`)
