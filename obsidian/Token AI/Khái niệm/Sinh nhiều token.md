---
tags: [khai-niem]
---

# Sinh nhiều token

Bình thường mô hình sinh từng token một. Có thể để mô hình nhỏ đoán trước vài token rồi mô hình lớn kiểm tra, hoặc huấn luyện mô hình dự đoán nhiều token cùng lúc.

Thuộc [[Chủ đề - Máy xử lý token]]

## Quan hệ

- **Sinh nhiều token** giảm số lượt chạy [[Attention]]

## Bài báo

- [[Speculative Decoding (Leviathan 2022)]]: Mô hình nhỏ đoán, mô hình lớn duyệt: nhanh gấp 2–3 lần mà phân phối đầu ra không đổi.
- [[Multi-token Prediction (Gloeckle 2024)]]: Dự đoán 4 token cùng lúc giúp sinh nhanh tới 3 lần; lợi rõ ở mô hình lớn và bài lập trình.

## Ghi chú của tôi
