---
tags: [khai-niem]
---

# KV cache

Bộ nhớ giữ kết quả tính của token đã đọc để khỏi tính lại. Nó lớn dần theo từng token và thường là chỗ nghẽn khi phục vụ nhiều người.

Thuộc [[Chủ đề - Máy xử lý token]]

## Quan hệ

- **KV cache** bị mất khi sửa phần đầu lúc [[Dọn ngữ cảnh]]
- [[Attention]] cần **KV cache**
- [[Giữ cache ấm]] kéo dài tuổi thọ của **KV cache** giữa các lượt
- [[Nén prompt]] giúp lưu nhiều prompt hơn trong **KV cache**

## Bài báo

- [[PagedAttention (vLLM) (Kwon 2023)]]: Hệ thống cũ chỉ dùng thật 20–38% vùng nhớ KV cache; chia trang giúp phục vụ nhiều gấp 2–4 lần.
- [[Attention Sinks (StreamingLLM) (Xiao 2023)]]: Giữ vài token đầu cùng token gần nhất giúp chạy ổn định tới 4 triệu token. Không làm mô hình nhớ xa hơn.

## Ghi chú của tôi
