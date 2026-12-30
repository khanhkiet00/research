---
tags: [khai-niem]
---

# Bỏ tokenizer

Đọc thẳng byte thay vì token. Chịu lỗi chính tả tốt và xử lý được mọi ngôn ngữ, đổi lại chuỗi dài hơn nhiều. BLT gom byte thành cụm để bù lại.

Thuộc [[Chủ đề - Cắt chữ thành token]]

## Quan hệ

- **Bỏ tokenizer** muốn thay thế [[BPE]]
- **Bỏ tokenizer** làm chuỗi dài, tăng việc cho [[Attention]]

## Bài báo

- [[ByT5 (Xue 2021)]]: Mô hình đọc byte cạnh tranh được với mô hình dùng token và chịu nhiễu tốt hơn rõ rệt.
- [[Byte Latent Transformer (Pagnoni 2024)]]: Gom byte theo độ khó đoán, ngang Llama 3 ở cỡ 8B; có thể giảm tới 50% phép tính nếu chấp nhận giảm nhẹ điểm.

## Ghi chú của tôi
