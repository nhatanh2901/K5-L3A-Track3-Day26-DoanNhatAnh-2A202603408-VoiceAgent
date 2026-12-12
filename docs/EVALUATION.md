# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

## 1. Retrieval offline

Kết quả chạy `voice-agent eval` trên 18 câu hỏi (`eval/questions.json`) với 18 mục trong `knowledge/faq.md`:

```text
Retrieval accuracy: 94% (17/18)
```

Ghi chú: 14/14 câu trong phạm vi khớp đúng mục; 3/4 câu ngoài phạm vi trả về `None` (1 câu `"điểm chuẩn ngành công nghệ thông tin năm ngoái bao nhiêu"` khớp nhầm với mục `"Cách khôi phục mật khẩu tài khoản cổng sinh viên và email trường"` ở mức điểm `0.24` do trùng từ khoá `"công nghệ thông tin"`).

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | bao giờ thì mở đăng ký môn học vậy | — | — | — | — |
| 2 | lỡ đăng ký nhầm môn thì hủy thế nào | — | — | — | — |
| 3 | đóng tiền học trễ có được xin gia hạn không | — | — | — | — |
| 4 | điều kiện nhận học bổng cần GPA bao nhiêu | — | — | — | — |
| 5 | em muốn nghỉ học tạm thời một kỳ thì làm sao | — | — | — | — |
| 6 | bị điểm D có được đăng ký học lại nâng điểm không | — | — | — | — |
| 7 | nghỉ quá bao nhiêu buổi thì bị cấm thi cuối kỳ | — | — | — | — |
| 8 | hôm thi bị ốm phải nằm viện thì xin thi bù được không | — | — | — | — |
| 9 | mất thẻ sinh viên thì làm lại ở đâu | — | — | — | — |
| 10 | xin bảng điểm tiếng Anh để nộp học bổng mất mấy ngày | — | — | — | — |
| 11 | giá phòng ký túc xá một tháng bao nhiêu tiền | — | — | — | — |
| 12 | ra trường cần bằng tiếng Anh IELTS hay TOEIC mấy chấm | — | — | — | — |
| 13 | quên mật khẩu email trường với cổng sinh viên | — | — | — | — |
| 14 | phòng Đào tạo mấy giờ đóng cửa | — | — | — | — |
| 15 | giá vé xe buýt tháng cho sinh viên Hà Nội bao nhiêu | — | — | — | ngoài phạm vi |
| 16 | căn tin trường hôm nay bán món gì | — | — | — | ngoài phạm vi |
| 17 | điểm chuẩn ngành công nghệ thông tin năm ngoái bao nhiêu | — | — | — | ngoài phạm vi |
| 18 | thời tiết cuối tuần này có mưa không | — | — | — | ngoài phạm vi |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | — |
| Từ chối đúng (ngoài phạm vi) | — |
| Câu bịa thông tin | — |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | — |
| Latency trung bình (s) | — |

## 4. Phân tích lỗi

Ghi nhận các lỗi đáng chú ý kèm STT nghe được, kết quả retrieval, phản hồi bot, nguyên nhân (STT/retrieval/prompt/TTS) và thay đổi xử lý khi có dữ liệu phiên chạy tương ứng.
