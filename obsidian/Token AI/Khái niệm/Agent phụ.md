---
tags: [khai-niem]
---

# Agent phụ

Một agent riêng làm phần việc nhỏ rồi chỉ trả về tóm tắt, giúp phiên chính khỏi phình ra.

Thuộc [[Chủ đề - Ngữ cảnh]]

## Khi nào có lợi

[tài liệu tối ưu chi phí của Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) chỉ thấy có lợi ở hai trường hợp:

- Việc lớn hơn một cửa sổ ngữ cảnh: Opus 5.5 kèm agent phụ Sonnet 5.5 rẻ hơn khoảng một phần ba, điểm ngang nhau.
- Việc thường ngày mà thỉnh thoảng có lần chạy rất tốn (đo trên mô hình cũ).

Việc nối tiếp nhau hoặc vừa một phiên: một mô hình ở mức nỗ lực thấp hơn tốt hơn trong mọi phép đo của họ. Thêm agent phụ Haiku 5.5 cho việc lập trình giảm 32% chi phí nhưng mất khoảng 4 điểm phần trăm.

Đội agent trong Claude Code tốn khoảng 7 lần phiên thường khi chạy ở chế độ lập kế hoạch. ([Tài liệu](https://code.claude.com/docs/en/costs))

## Quan hệ

- **Agent phụ** thay cho việc [[Dọn ngữ cảnh]]
- **Agent phụ** vẫn tính vào [[Hạn mức sử dụng]]

## Bài báo

- [[Token Optimization in Multi-Agent Workflows (Shamay 2026)]]

## Ghi chú của tôi
