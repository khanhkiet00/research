---
tags: [khai-niem]
---

# Attention

Mỗi token được so với các token khác, nên phép tính tăng theo bình phương độ dài: O(n²·d). Đây là gốc rễ khiến ngữ cảnh dài tốn kém.

Thuộc [[Chủ đề - Máy xử lý token]]

## Quan hệ

- **Attention** cần [[KV cache]]
- **Attention** tốn theo độ dài nên thúc đẩy [[Nén prompt]]
- [[Bỏ tokenizer]] làm chuỗi dài, tăng việc cho **Attention**
- [[Sinh nhiều token]] giảm số lượt chạy **Attention**

## Bài báo

- [[Attention Is All You Need (Vaswani 2017)]]: Giới thiệu Transformer, kiến trúc nền của các mô hình ngôn ngữ hiện nay.

## Ghi chú của tôi
