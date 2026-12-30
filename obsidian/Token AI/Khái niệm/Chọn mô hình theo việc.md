---
tags: [khai-niem]
---

# Chọn mô hình theo việc

So chi phí cho mỗi việc **làm xong**, đừng so giá mỗi token: mô hình rẻ mà làm sai thì phải trả thêm lần nữa.

Thuộc [[Chủ đề - Hệ quả cho người dùng]]

## Số đo của Anthropic

Theo [tài liệu tối ưu chi phí của Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence), trên một phần SWE-bench Pro:

- Opus 5.5 ở mức low (87,4%) gần ngang Sonnet 5.5 ở mức mặc định (87,6%), chỉ đắt hơn khoảng 7% cho mỗi việc giải được. Vậy hạ nỗ lực của mô hình mạnh cũng là một cách tiết kiệm.
- Opus 5.5 tốn khoảng một phần năm Fable 5.1 cho mỗi việc giải được, điểm ngang nhau.
- Haiku 5.5 hợp việc nhiều, dễ kiểm tra: 85% so với 91% của Opus 5.5 trên bộ câu hỏi khoa học, chi phí khoảng một phần hai mươi.

## Quan hệ

- **Chọn mô hình theo việc** đi cùng [[Mức nỗ lực]]
- Đổi mô hình giữa chừng làm mất cache, xem [[Giữ cache ấm]]

## Bài báo

- [[Timeout Cascades (Zhou 2026)]]
- [[RouteMatrix (Yan 2026)]]
- [[Whose Turn Is It (Parashar 2026)]]

## Ghi chú của tôi
