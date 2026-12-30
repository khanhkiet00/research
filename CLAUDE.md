# Quy tắc dùng token cho Claude

Rút ra từ 36 bài báo trong `token-ai/index.html`.

## Đọc
- Tìm trước, chỉ đọc đoạn liên quan; không nạp cả tệp dài nếu không cần (2307.03172, 2510.05381).
- Với tài liệu dài, ghi lại bằng chứng liên quan trước rồi mới kết luận (2510.05381).
- Kết quả công cụ dài thì lọc trước khi đưa vào ngữ cảnh (2606.10209).
- Không rút gọn mã nguồn để tiết kiệm token: mất 12 điểm phần trăm số lỗi sửa được (2606.01326).

## Suy nghĩ và trả lời
- Việc dễ: trả lời thẳng (2412.21187). Việc khó: làm từng bước (2201.11903).
- Phép tính quan trọng: chạy bằng mã, không tính nhẩm (2402.14903).
- Tiếng Việt viết có dấu, dạng Unicode NFC.

## Nghiên cứu bài báo
- Lấy LaTeX hoặc HTML nếu có, không thì PDF toàn văn; không kết luận chỉ từ tóm tắt.
- Mỗi con số phải tra lại trong thân bài và ghi kèm điều kiện thí nghiệm, hạn chế.
- Nói rõ phần nào đã đọc, phần nào chưa; tách số tự đo với số của bài báo.
- Nếu arxiv.org bị chặn, tải PDF từ `storage.googleapis.com/arxiv-dataset/arxiv/arxiv/pdf/<YYMM>/<id>v<n>.pdf`.
