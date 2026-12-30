---
tags: [khai-niem]
---

# Mức nỗ lực

Nút chỉnh xem mô hình nghĩ, gọi công cụ và tự kiểm tra nhiều tới đâu (low, medium, high, xhigh, max).

Thuộc [[Chủ đề - Suy luận]]

## Số đo của Anthropic

Opus 5.5 trên một phần SWE-bench Pro, theo [tài liệu tối ưu chi phí của Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence):

| Mức | Giải được | Chi phí mỗi việc |
|---|---|---|
| low | 87,4% | 0,11 USD |
| medium (mặc định) | 92,8% | 0,21 USD |
| high | 95,3% | 0,29 USD |
| xhigh | 96,7% (chạy một lần) | 0,74 USD |
| low, việc sai thì làm lại ở high | khoảng 97% | khoảng 0,17 USD |

Đây là số nội bộ của Anthropic, trên Opus 5.5 chứ không phải bản mới hơn, và chỉ là việc lập trình.

## Cách dùng

- Việc kiểm tra được đúng sai: bắt đầu thấp, chỉ nâng khi sai.
- Việc không kiểm tra được: để mức mặc định.
- Từ high lên xhigh tốn hơn khoảng 2,5 lần để thêm khoảng 1,4 điểm, nên chỉ dùng cho việc thật khó.

## Quan hệ

- **Mức nỗ lực** cao dễ gây [[Nghĩ quá mức]]
- **Mức nỗ lực** quyết định một phần [[Hạn mức sử dụng]]

## Bài báo

- [[What Effort Level Should I Choose (Sun 2026)]]

## Ghi chú của tôi
