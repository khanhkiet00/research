---
tags: [chu-de]
---

# Máy xử lý token

- [[Attention]]: Mỗi token được so với các token khác, nên phép tính tăng theo bình phương độ dài: O(n²·d). Đây là gốc rễ khiến ngữ cảnh dài tốn kém.
- [[KV cache]]: Bộ nhớ giữ kết quả tính của token đã đọc để khỏi tính lại. Nó lớn dần theo từng token và thường là chỗ nghẽn khi phục vụ nhiều người.
- [[Sinh nhiều token]]: Bình thường mô hình sinh từng token một. Có thể để mô hình nhỏ đoán trước vài token rồi mô hình lớn kiểm tra, hoặc huấn luyện mô hình dự đoán nhiều token cùng lúc.
- [[Token huấn luyện]]: Với một ngân sách tính toán, nên chia bao nhiêu cho mô hình lớn hơn và bao nhiêu cho nhiều token dữ liệu hơn.
