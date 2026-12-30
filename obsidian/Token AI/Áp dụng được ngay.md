---
tags: [tong-ket]
---

# Áp dụng được ngay

## Cứ viết tiếng Việt có dấu

Bỏ dấu không tiết kiệm với tokenizer GPT-4o: 1,41 lần so với 1,37 khi có dấu. Nó chỉ có ích với tokenizer cũ.

Xem: [[Tiếng Việt]]

## Chép từ PDF thì chuẩn hóa Unicode

Chữ có dấu dạng tách rời (NFD) nhìn y hệt nhưng tốn 3,77 lần tiếng Anh, thay vì 1,37. Hãy chuyển về dạng NFC.

Xem: [[Tiếng Việt]]

## Đặt điều quan trọng ở đầu hoặc cuối

Tránh chôn yêu cầu chính giữa một tài liệu dài. Với đầu vào dài, bảo AI trích lại bằng chứng rồi mới trả lời.

Xem: [[Quên ở giữa]], [[Dài thì kém]]

## Gửi đúng đoạn cần, không gửi tất cả

Ngữ cảnh ngắn vừa rẻ vừa thường đúng hơn. Hết một việc thì tóm tắt rồi mở cuộc trò chuyện mới.

Xem: [[Dọn ngữ cảnh]], [[Dài thì kém]]

## Giữ phần đầu prompt cố định

Phần chỉ dẫn không đổi đặt trước, dữ liệu thay đổi đặt sau. Sửa phần đầu làm mất cache và phải tính lại.

Xem: [[KV cache]], [[Dọn ngữ cảnh]]

## Nghĩ dài cho việc khó, ngắn cho việc dễ

Việc dễ thì yêu cầu trả lời thẳng. Việc khó thì để AI viết các bước, có thể giới hạn mỗi bước vài từ kèm ví dụ mẫu.

Xem: [[Nghĩ từng bước]], [[Nghĩ quá mức]], [[Ngân sách token]]

## Số dài thì nhóm ba chữ số, hoặc dùng máy tính

Dấu phẩy giúp GPT-3.5 và GPT-4 cộng đúng hơn. Phép tính quan trọng vẫn nên chạy bằng mã.

Xem: [[Con số]]

## Đừng rút gọn mã nguồn để tiết kiệm

Giảm 42% token nhưng sửa được ít lỗi hơn hẳn. Chọn đúng tệp để đọc thì an toàn hơn.

Xem: [[Dọn ngữ cảnh]]
