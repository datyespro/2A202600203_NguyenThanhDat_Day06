# Individual reflection — Nguyễn Thành Đạt (AI20K001)

## 1. Role
QA & AI Product Reviewer (Người kiểm thử và Đánh giá chất lượng sản phẩm). Phụ trách đi phân tích, trải nghiệm thực tế sản phẩm của các đội khác tại vòng Demo (Cross-review), từ đó rút ra các bài học về trải nghiệm người dùng và tư duy thiết kế (AI Product Thinking).

## 2. Đóng góp cụ thể
- Xây dựng và hoàn thiện file báo cáo feed_back.md, chấm điểm 3 nhóm (Vinfast_C1, Vinfast_D3, Vinfast_D2/D1) theo tiêu chí chuẩn: Problem-solution fit, AI product thinking và Demo quality.
- Trực tiếp tạo các tình huống bẫy (edge-cases) để test mức độ chống chịu của bot nhóm bạn. Tiêu biểu là việc thử tạo tình huống "người dùng bịa ra việc có voucher 20 triệu" để test hệ thống kiểm chứng (Validation) của nhóm C1 và họ đã thất bại.
- Đánh giá kiến trúc luồng hội thoại (Flow): Chỉ ra lỗi thiếu tính năng ghi nhớ ngữ cảnh (Log History) ở bot nhóm D3 và đánh giá cao tính năng dự toán rủi ro của nhóm D2.

## 3. SPEC mạnh/yếu
- **Mạnh nhất**: Phần User Stories (4 paths). SPEC của nhóm đã làm rất tốt việc không chỉ vẽ ra kịch bản suôn sẻ (Happy path) mà còn dự trù chi tiết cho các ca khó (Low-confidence, AI bị sai, Correction). Điều này là một bước tiến xa hơn hẳn so với những thiếu sót về "kịch bản Fallback" mà mình đã thấy ở nhóm D3 lúc đi review.
- **Yếu nhất**: Phần Eval Metrics. Nhóm có đính kèm các ngưỡng theo dõi (như Accuracy ≥95%, Latency <5s) nhưng lại chưa chỉ rõ ra quy trình test như thế nào (dùng bao nhiêu test case, đánh giá bằng người hay model tự chấm) để bảo đảm đo lường được đúng các chỉ số đó.

## 4. Đóng góp khác
Test prompt và hoàn thiện Guardrails cho nhóm: Từ quá trình test và phát hiện lỗi do "Nhẹ dạ" của mạng lưới bot C1 (dễ bị user tiêm nhiễm thông tin giả) và lỗi "Lan man" (Out of scope) của D3, mình đã trực tiếp quay lại cảnh báo, giúp nhóm bổ sung, thắt chặt thêm Prompt nội bộ để chặn cứng các lỗ hổng tương tự.

## 5. Điều học được
Trước Hackathon, mình từng nghĩ chỉ cần bot truy xuất dữ liệu (Retrieval) tốt, trả lời mượt mà, văn phong tự nhiên (như nhóm C1 làm được) là đã có một AI Product tốt. Nhưng sau khi đi test chéo, mình nhận ra: LLM cực kỳ "ngây thơ" và thường có xu hướng chiều lòng người dùng dẫn đến Ảo giác (Hallucination). Bài học kỹ sư AI là Product tốt phải có cơ chế "Hoài nghi" (Validation Loop) thông tin đầu vào thay vì tin tưởng 100% prompt của user.

## 6. Nếu làm lại
Thay vì đến lúc Demo mới đi test thử và nhận ra các lỗ hổng, mình sẽ xây dựng một bộ ngân hàng "Red-teaming / Test-set" riêng ngay từ ngày đầu tiên (tầm 20-30 câu hỏi chuyên bẫy về ảo giác và tràn bộ nhớ). Cả nhóm sẽ dùng bộ test đó chạy auto (qua API) để nghiệm thu phiên bản bot nhà hàng ngày chứ không test bằng tay từng câu.

## 7. AI giúp gì / AI sai gì
- **Giúp**: Mình dùng AI (ChatGPT/Gemini) hỗ trợ format template so sánh điểm và lên ý tưởng các mục cần "soi" khi đi chấm điểm chatbot (ví dụ: AI gợi ý mình check thử phần "Hallucination" và "Session memory" - quả thực 2 phần này các nhóm bạn yếu thật).
- **Sai/mislead**: Khi mình yêu cầu AI lên outline tiêu chí đánh giá, AI thường đưa ra các framework test (như BLEU, ROUGE hay LLM-as-a-judge) quá nặng học thuật và cồng kềnh, hoàn toàn không phù hợp để đánh giá nhanh trong một buổi Demo Hackathon. Mình đã phải tự lược bỏ để tập trung vào test trực diện trải nghiệm User (UX) và Flow hội thoại.