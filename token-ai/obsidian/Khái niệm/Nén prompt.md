---
tags: [khai-niem]
---

# Nén prompt

Bỏ các token ít thông tin, hoặc huấn luyện mô hình gói cả prompt vào vài token đặc biệt.

Thuộc [[Chủ đề - Ngữ cảnh]]

## Quan hệ

- **Nén prompt** giúp lưu nhiều prompt hơn trong [[KV cache]]
- **Nén prompt** là một cách để [[Dọn ngữ cảnh]]
- [[Attention]] tốn theo độ dài nên thúc đẩy **Nén prompt**

## Bài báo

- [[LLMLingua (Jiang 2023)]]: Nén prompt tới 20 lần, giảm khoảng 1,5 điểm; hỏng rõ khi nén 25–30 lần.
- [[Gist Tokens (Mu 2023)]]: Gói prompt nhỏ lại tới 26 lần, nhưng mất sắc thái và thời gian thực chỉ nhanh hơn 4,2%.

## Ghi chú của tôi
