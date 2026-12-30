---
tags: [chu-de]
---

# Cắt chữ thành token

- [[BPE]]: Bắt đầu từ từng ký tự, rồi liên tục gộp cặp đứng cạnh nhau xuất hiện nhiều nhất. Từ phổ biến thành một token, từ hiếm bị chia thành nhiều mảnh. Đây là cách cắt chữ thông dụng nhất hiện nay.
- [[Cắt nhiều kiểu]]: Một câu có thể cắt thành token theo nhiều cách. Cho mô hình thấy nhiều cách cắt khi huấn luyện giúp nó bền hơn, rõ nhất khi ít dữ liệu.
- [[Cỡ từ vựng]]: Từ vựng lớn thì câu ngắn hơn, nhưng mỗi token được học ít hơn. Mức tối ưu tăng theo ngân sách tính toán.
- [[Bỏ tokenizer]]: Đọc thẳng byte thay vì token. Chịu lỗi chính tả tốt và xử lý được mọi ngôn ngữ, đổi lại chuỗi dài hơn nhiều. BLT gom byte thành cụm để bù lại.
