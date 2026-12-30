---
tags: [khai-niem]
---

# BPE

Bắt đầu từ từng ký tự, rồi liên tục gộp cặp đứng cạnh nhau xuất hiện nhiều nhất. Từ phổ biến thành một token, từ hiếm bị chia thành nhiều mảnh. Đây là cách cắt chữ thông dụng nhất hiện nay.

Thuộc [[Chủ đề - Cắt chữ thành token]]

## Quan hệ

- **BPE** tạo ra và quyết định [[Cỡ từ vựng]]
- **BPE** thiên về dữ liệu nhiều nên gây ra [[Lệch ngôn ngữ]]
- **BPE** cắt không thẳng hàng [[Con số]]
- [[Bỏ tokenizer]] muốn thay thế **BPE**
- [[Cắt nhiều kiểu]] thêm tính ngẫu nhiên cho **BPE**

## Bài báo

- [[Neural MT of Rare Words with Subword Units (Sennrich 2015)]]: Đưa BPE vào dịch máy, giúp dịch được từ hiếm và từ chưa từng gặp.
- [[SentencePiece (Kudo 2018)]]: Học cách cắt trực tiếp từ câu thô, không cần tách từ riêng cho từng ngôn ngữ.
- [[SuperBPE (Liu 2025)]]: Cho token vượt qua dấu cách: ít hơn tới 33% token, điểm trung bình trên 30 tác vụ tăng 4,0 điểm.
- [[Tokenization Is More Than Compression (Schmidt 2024)]]: Huấn luyện 64 mô hình: ít token hơn không tự động cho kết quả tốt hơn. Chỉ thử tiếng Anh.
- [[Stop Taking Tokenizers for Granted (Alqahtani 2026)]]: Bài quan điểm: nên thiết kế tokenizer cùng mô hình. Không có thí nghiệm mới.

## Ghi chú của tôi
