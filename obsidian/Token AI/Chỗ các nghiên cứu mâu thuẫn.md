---
tags: [tong-ket]
---

# Chỗ các nghiên cứu mâu thuẫn

## Ít token hơn có tốt hơn không?

SuperBPE ít token hơn và điểm cao hơn. Schmidt và cộng sự thử 64 mô hình thì không thấy liên hệ rõ. Cắt ở đâu có vẻ quan trọng hơn số lượng.

Xem: [[SuperBPE (Liu 2025)]], [[Tokenization Is More Than Compression (Schmidt 2024)]]

## Nên phóng to mô hình hay thêm dữ liệu?

Kaplan khuyên mô hình rất lớn với dữ liệu vừa phải. Hai năm sau, Chinchilla cho thấy nên tăng cả hai ngang nhau.

Xem: [[Scaling Laws for Neural LMs (Kaplan 2020)]], [[Chinchilla (Hoffmann 2022)]]

## Nghĩ nhiều hơn có đúng hơn không?

s1 ép nghĩ thêm thì điểm toán thi tăng. Bài về nghĩ quá mức cho thấy với câu dễ, phần nghĩ thêm gần như vô ích. Độ khó quyết định.

Xem: [[s1 Simple Test-time Scaling (Muennighoff 2025)]], [[Overthinking of o1-Like LLMs (Chen 2024)]]

## Nghĩ ngắn gọn có đủ không?

Chain of Draft gần ngang nghĩ dài khi có ví dụ mẫu. Không có ví dụ, Claude 3.5 Sonnet chỉ đạt 65,5% so với 90,4% của cách nghĩ dài trên toán GSM8K.

Xem: [[Chain of Draft (Xu 2025)]], [[Chain-of-Thought Prompting (Wei 2022)]]

## Cắt ngữ cảnh có luôn rẻ hơn không?

Lodha và cộng sự cắt mạnh và thắng cả hai mặt. TokenPilot chỉ ra cắt sai chỗ làm hỏng cache, nên ít token hơn chưa chắc rẻ hơn.

Xem: [[Less Context, Better Agents (Lodha 2026)]], [[TokenPilot (Xu 2026)]]

## Có nên bỏ hết thông tin nhiễu?

Du và cộng sự thấy đầu vào dài tự nó đã làm mô hình kém đi. Shamay lại thấy trộn vài mục kém liên quan giúp mô hình chấm độ liên quan tốt hơn, nhưng dữ liệu còn nhỏ.

Xem: [[Context Length Alone Hurts (Du 2025)]], [[Token Optimization in Multi-Agent Workflows (Shamay 2026)]]
