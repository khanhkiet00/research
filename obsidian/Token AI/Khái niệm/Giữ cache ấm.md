---
tags: [khai-niem]
---

# Giữ cache ấm

Gửi một yêu cầu trước khi cache hết hạn để đồng hồ chạy lại từ đầu, khỏi phải trả tiền ghi lại toàn bộ ngữ cảnh.

Thuộc [[Chủ đề - Máy xử lý token]]

## Số liệu chính thức

- Phiên chính của Claude Code dùng gói thuê bao: cache sống **1 giờ**. Subagent: 5 phút. Khi vượt hạn mức và chuyển sang usage credits: phiên chính cũng còn **5 phút**. ([Tài liệu](https://code.claude.com/docs/en/prompt-caching))
- Mỗi lần đọc trúng cache thì đồng hồ đặt lại. Thời gian tính từ **lúc bắt đầu** yêu cầu, không phải lúc trả lời xong. ([Tài liệu API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- So với giá đầu vào thường: ghi cache 1 giờ = 2 lần; đọc cache = 0,05 lần (Opus 5.6, Sonnet 5.6), 0,025 lần (Fable 5.2), 0,1 lần (phần lớn mô hình khác).

## Tôi tự tính

Để nguội rồi quay lại tốn 2 phần; mỗi nhịp giữ ấm tốn 0,05 phần. Điểm hòa vốn là (2 − 0,05) ÷ 0,05 = **39 nhịp**, tức khoảng **32 giờ** với nhịp 50 phút (Opus, Sonnet). Tính thêm chừng 500 token trả lời mỗi nhịp ở ngữ cảnh 170.000 token thì còn khoảng 25 giờ.

| Tình huống | Nên làm |
|---|---|
| Phiên đang làm việc liên tục | Không cần nhịp riêng, mỗi lượt đã tự làm mới |
| Nghỉ vài giờ rồi quay lại đúng phiên | Nhịp 50 phút có lợi |
| Nghỉ hơn một ngày | Để nguội |
| Việc mới không cần lịch sử cũ | Mở phiên mới, rẻ nhất |

## Thứ làm mất cache

Đổi mô hình, bật hoặc tắt fast mode, nén hội thoại, có lúc là thêm máy chủ MCP. Với Opus 5.5 trở lên, đổi mức nỗ lực không làm mất cache.

## Quan hệ

- **Giữ cache ấm** dựa trên [[KV cache]]
- [[Dọn ngữ cảnh]] làm mất phần cache phía sau chỗ sửa
- **Giữ cache ấm** ảnh hưởng [[Hạn mức sử dụng]]

## Bài báo

- [[Don't Break the Cache (Lumer 2026)]]
- [[Context Has a Price (Yang 2026)]]

## Ghi chú của tôi
