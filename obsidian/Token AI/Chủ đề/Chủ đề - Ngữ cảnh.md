---
tags: [chu-de]
---

# Ngữ cảnh

- [[Quên ở giữa]]: Mô hình dùng tốt thông tin ở đầu và cuối ngữ cảnh, kém nhất với thông tin nằm giữa.
- [[Dài thì kém]]: Ngay cả khi tìm đúng thông tin, mô hình vẫn giải kém hơn nếu đầu vào dài. Chèn khoảng trắng thay cho chữ gây nhiễu cũng vẫn giảm.
- [[Nén prompt]]: Bỏ các token ít thông tin, hoặc huấn luyện mô hình gói cả prompt vào vài token đặc biệt.
- [[Dọn ngữ cảnh]]: Agent gọi công cụ nhiều lần nên lịch sử phình rất nhanh. Giữ phần mới, tóm tắt phần cũ thường vừa rẻ vừa đúng hơn; nhưng sửa phần đầu lịch sử sẽ làm mất cache.
