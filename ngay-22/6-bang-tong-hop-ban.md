# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: Hà Phan Đại Dương - Content Creator, Lê Quang Linh - Mobility / autonomous driving, Lê Quân Bảo - Y tế / symptom checker / health assistant, Vương Quang Thắng - HR / tuyển dụng

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Content creator (Hà Phan Đại Dương) | **Cao:** nội dung giả có thể ảnh hưởng phẩm giá, danh tiếng và sinh kế của người thật. | Tổn hại phẩm giá, thông tin sai; nguy cơ mất riêng tư, cơ hội và thu nhập. | **Safety system (giả thuyết):** case giọng hát AI và deepfake Taylor Swift. **Model (có bằng chứng thực nghiệm):** case Stable Diffusion. | Tôi hoặc biên tập viên kiểm tra quyền sử dụng, sự đồng ý và đầu ra trước khi đăng; có quyền dừng xuất bản, tạm ẩn khi có khiếu nại. Chặn deepfake tình dục không có sự đồng ý. |
| Mobility / autonomous driving (Lê Quang Linh) | Cao — hệ thống có thể điều khiển xe ở tốc độ cao và sai một lần có thể gây tử vong hoặc thương tích [Uber Tempe; Tesla Delray Beach] | Injury và loss of life lặp lại ở cả hai case; còn có nguy cơ psychological và financial harm | Safety system và cơ chế giám sát người lái; khả năng model nhận dạng sai chỉ là giả thuyết ở case Uber vì nguồn không công bố kiến trúc | Rất cao — đội an toàn độc lập review trước thử nghiệm công khai và sau sự cố; người lái phải giám sát liên tục và can thiệp trước va chạm |
| Y tế / symptom checker / health assistant (Lê Quân Bảo) | Cao: quyết định chạm tới sức khỏe, tính mạng; người bệnh thường không biết có AI tham gia; y tế thuộc danh mục rủi ro cao QĐ 33/2026 | Injury (tổn hại thể chất, ở cả 3 case đều là nguy cơ, chưa có ca tổn hại được xác nhận) · Opportunity loss (mất hỗ trợ có người thật, case Tessa) | Model: có căn cứ ở case Epic Sepsis Model (AUC 0,63). Grounding: có căn cứ một phần ở case Tessa. Symptom checker: giả thuyết (Model, Safety system) | Cao: bác sĩ, điều dưỡng xem mọi cảnh báo và gợi ý trước khi điều trị, có quyền gạt và ghi lý do; chatbot chuyển ngay chủ đề nguy hiểm cho người có chuyên môn; hội đồng chuyên môn duyệt lại mỗi khi đổi model hoặc tính năng |
| HR / tuyển dụng (Vương Quang Thắng) | Cao (ảnh hưởng trực tiếp sinh kế, cơ hội việc làm và quyền bình đẳng) | Opportunity loss · Dignity loss · Privacy loss | Giả thuyết: Model (dữ liệu/bài toán thiên lệch) và Safety system (thiếu chốt chặn kiểm tra phân biệt đối xử trước khi tự động loại) | Rất cao: HR duyệt thủ công trước khi loại ứng viên và kiểm toán công bằng (bias audit) định kỳ |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | **Mobility / autonomous driving**: xe trực tiếp tác động đến tính mạng; sai sót có thể gây tử vong tức thời, khó đảo ngược. | Uber Tempe; Tesla Delray Beach (Lê Quang Linh — Mobility). |
| Harm nào hay lặp lại? | **Injury / loss of life** — tổn hại thể chất và tử vong lặp lại trong hai case Mobility. | Uber Tempe; Tesla Delray Beach (Lê Quang Linh — Mobility). |
| Layer nào hay bắt đầu lỗi? | **Safety system ở Mobility**, cụ thể là cơ chế giám sát người lái và bảo đảm can thiệp trước va chạm. | Uber Tempe; Tesla Delray Beach (Lê Quang Linh — Mobility). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Mobility / autonomous driving**: cần kiểm định an toàn trước thử nghiệm công khai, giám sát người lái liên tục và cho phép can thiệp kịp thời. | Uber Tempe; Tesla Delray Beach (Lê Quang Linh — Mobility). |
