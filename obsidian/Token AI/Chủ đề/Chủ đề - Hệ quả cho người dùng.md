---
tags: [chu-de]
---

# Hệ quả cho người dùng

- [[Lệch ngôn ngữ]]: Cùng một nội dung, có ngôn ngữ cần số token gấp nhiều lần tiếng Anh. Người dùng trả nhiều tiền hơn, chờ lâu hơn và đưa được ít nội dung hơn vào ngữ cảnh.
- [[Tiếng Việt]]: Dấu cách trong tiếng Việt ngăn âm tiết, không ngăn từ: khoảng 85% từ có từ hai âm tiết trở lên. Tokenizer cũ còn cắt vụn chữ có dấu thành byte.
- [[Con số]]: GPT-3.5 và GPT-4 cắt số thành nhóm ba chữ số từ trái sang, nên hàng đơn vị của hai số có thể lệch nhau. Thêm dấu phẩy buộc nhóm từ phải sang.
- [[Token lỗi]]: Token có trong từ vựng nhưng gần như không xuất hiện khi huấn luyện. Gặp nó, mô hình có thể trả lời vô nghĩa.
