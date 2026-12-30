---
tags: [tong-ket]
---

# Tối ưu hạn mức sử dụng

Cập nhật 30/12/2026. Nguồn chính là tài liệu của Anthropic và hai bài báo; phần nào tôi tự tính thì ghi rõ.

## Hạn mức hoạt động thế nào

- Gói trả phí có hai hạn mức: phiên 5 giờ (tính từ tin nhắn đầu) và tuần (đặt lại vào giờ cố định của tài khoản). Claude trên web, ứng dụng và Claude Code dùng chung. ([Trung tâm trợ giúp](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work))
- Mức dùng phụ thuộc độ dài cuộc trò chuyện, tính năng, mô hình và mức nỗ lực.
- Mỗi lượt gửi lại toàn bộ cuộc trò chuyện. Một câu hỏi ngắn trong phiên mở cả ngày vẫn tốn cho cả lịch sử. ([Tài liệu Claude Code](https://code.claude.com/docs/en/costs))

## Việc nên làm, xếp theo thứ tự

1. **Xong việc thì mở phiên mới** (`/clear`). Trung tâm trợ giúp gọi đây là đòn bẩy hiệu quả nhất.
2. **Chọn mô hình theo việc:** Opus cho việc khó, Sonnet cho việc vừa, Haiku cho việc vặt. Chọn từ đầu phiên, vì đổi giữa chừng làm mất cache.
3. **Hạ mức nỗ lực** cho việc thường.
4. **Chỉ đường dẫn tệp** thay vì dán cả tệp; lọc kết quả dài trước khi đưa vào.
5. **`/compact` lúc cache còn ấm**, ở chỗ nghỉ tự nhiên. Nén sau khi cache đã nguội là lúc tốn nhất.
6. **CLAUDE.md dưới 200 dòng**; quy trình riêng chuyển thành skill.
7. **Yêu cầu cụ thể**, có tiêu chí kiểm tra, để khỏi làm lại.
8. Xem `/usage` để biết thứ gì đang tốn.

## Có nên nhắn 50 phút một lần để giữ cache?

Xem [[Giữ cache ấm]]. Tóm lại: có lợi nếu sẽ quay lại **đúng phiên đó** trong khoảng một ngày; không cần nếu phiên đang làm việc; lãng phí nếu có thể mở phiên mới.

## Đào sâu

- [[Mức nỗ lực]]: bắt đầu thấp, chỉ nâng khi sai
- [[Chọn mô hình theo việc]]: so chi phí mỗi việc làm xong
- [[Agent phụ]]: chỉ có lợi trong hai trường hợp
- [[Agent tốn token vào đâu]]: chủ yếu là đọc lại ngữ cảnh

## Thận trọng

- Anthropic không công bố cách quy đổi token sang phần trăm hạn mức. Các phép tính ở đây dùng bảng giá API làm thước đo, có thể lệch với hạn mức thật.
- Xóa bớt kết quả cũ để "tiết kiệm token" có thể tốn hơn, xem [[Context Has a Price (Yang 2026)]].

Liên quan: [[Hạn mức sử dụng]], [[KV cache]], [[Dọn ngữ cảnh]], [[Áp dụng được ngay]]
