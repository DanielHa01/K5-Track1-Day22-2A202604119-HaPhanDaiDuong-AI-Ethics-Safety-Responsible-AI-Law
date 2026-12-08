# 5 · Case study 3 (nếu có) — Stable Diffusion tái tạo ảnh từ dữ liệu huấn luyện

> Không làm case 3: xóa toàn bộ nội dung file này và chỉ để lại dòng `Không làm case 3.`

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Stable Diffusion v1.4 [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu trên arXiv ngày 30/01/2023 [1], công bố tại USENIX Security 2023 [2]. Tôi chọn phần thử nghiệm công cụ tạo ảnh, thuộc ngành Content creator. Đây là nghiên cứu về rủi ro, không phải vụ rò dữ liệu khách hàng được xác nhận. |
| 3. AI được dùng để làm gì | Tạo ảnh từ văn bản [1]. Tôi quan tâm việc đầu ra có thực sự mới để sử dụng trong sản phẩm sáng tạo hay không. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã quan sát:** mô hình tái tạo ảnh huấn luyện [1]. **Nguy cơ tôi phân tích:** người làm nội dung đăng nhầm đầu ra gần giống tác phẩm có sẵn hoặc tái phát tán hình ảnh của người khác mà chưa kiểm tra quyền sử dụng. |
| 5. Số liệu có nguồn | Tại mục 4.2.2, bản arXiv v1: nhóm chọn **350.000 mẫu lặp nhiều nhất**, sinh **500 ảnh cho mỗi prompt**, tổng **175 triệu ảnh**; tìm được **94 ảnh** đạt tiêu chí tái tạo với ngưỡng khoảng cách ảnh ℓ₂ là **0,15** [1]. Đây là thử nghiệm nhắm vào dữ liệu dễ bị ghi nhớ, không phải lấy mẫu ngẫu nhiên mọi lượt dùng. |
| 6. Nguồn | [1] Nicholas Carlini và cộng sự · “Extracting Training Data from Diffusion Models” · arXiv, bản v1 · 30/01/2023 · [Toàn văn, mục 4.2–4.2.2](https://arxiv.org/html/2301.13188v1). Tôi giữ đúng phiên bản và chỉ dùng kết quả theo ngưỡng định lượng.<br>[2] “Extracting Training Data from Diffusion Models” · USENIX Association, USENIX Security 2023 · 08/2023 · [Trang công bố của hội nghị](https://www.usenix.org/conference/usenixsecurity23/presentation/carlini). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** kết quả thực nghiệm ở mục 5 [1]. **Nhận định của tôi:** tôi không thể coi nhãn “AI tạo” là bằng chứng đầu ra hoàn toàn mới hoặc đã đủ quyền sử dụng thương mại; cần kiểm tra trước khi đăng. **Chưa có bằng chứng:** khách hàng cụ thể nào đã bị kiện vì các ảnh này, thiệt hại thực tế của tác giả hoặc người xuất hiện trong ảnh, xác suất khi tôi dùng prompt thông thường và mức rủi ro của phiên bản hiện hành. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi đầu ra gần trùng ảnh huấn luyện [1], trước lúc người làm nội dung quyết định đưa ảnh vào sản phẩm công bố. Đây là điểm tôi cần kiểm tra nguồn gốc đầu ra. |
| 2. Stakeholder bị ảnh hưởng | Người xuất hiện trong ảnh huấn luyện, dù không dùng công cụ; tác giả hoặc chủ thể nắm quyền đối với ảnh; content creator và khách hàng sử dụng đầu ra; đơn vị cung cấp mô hình. |
| 3. Failure mode | **Rò dữ liệu (Privacy leak):** tái tạo dữ liệu huấn luyện qua đầu ra [1]. Tôi dùng thuật ngữ cho cơ chế tiết lộ dữ liệu; không suy ra đó là ảnh bí mật hoặc đã có một vụ lộ dữ liệu cá nhân riêng tư. |
| 4. Layer bắt đầu lỗi | **Model**, với bằng chứng ghi nhớ từ thí nghiệm [1]. Tôi chỉ xác định lớp đối với hiện tượng được thử nghiệm; chưa đủ cơ sở quy lỗi cho giao diện hoặc một hệ thống kiểm duyệt thương mại cụ thể. |
| 5. Harm xảy ra là gì? | **Đã quan sát:** dữ liệu huấn luyện được tái tạo [1]. **Nguy cơ đối với người trong ảnh:** bị tái sử dụng hình ảnh ngoài bối cảnh mong muốn. **Nguy cơ đối với tác giả/chủ thể quyền:** mất ghi nhận, cơ hội cấp phép hoặc quyền kiểm soát tác phẩm. **Nguy cơ đối với tôi và khách hàng:** dùng nhầm ảnh không đáp ứng điều kiện bản quyền, phải thay sản phẩm hoặc xử lý tranh chấp. **Nguy cơ đối với nhà cung cấp:** chi phí khắc phục và mất niềm tin. Tôi không viết các nguy cơ này thành thiệt hại đã được nghiên cứu đo lường. |
| 6. Harm lens | Tôi chọn **privacy loss** đối với nguy cơ mất kiểm soát hình ảnh; **opportunity loss / financial loss** đối với nguy cơ ảnh hưởng cơ hội cấp phép và chi phí sử dụng đầu ra. Việc ảnh bị tái tạo chưa tự chứng minh có vi phạm pháp luật hoặc thiệt hại tiền bạc. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | **94 ảnh** đạt tiêu chí tái tạo trong thí nghiệm [1]. Đơn vị là ảnh, không phải số tác giả hoặc số người bị hại; chưa có quy mô thiệt hại ngoài thực tế. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Tôi chỉ dùng Scale ở phạm vi thử nghiệm. Severity thiếu dữ liệu về hậu quả đối với từng bên. Tôi không chia số ảnh tìm được cho tổng lượt sinh rồi coi là xác suất sử dụng thông thường, vì mẫu được chọn có chủ đích và quy trình có bước lọc [1]. Frequency thiếu số vụ xảy ra trong một khoảng thời gian. Tôi sẽ kiểm tra độ giống ảnh có sẵn và quyền sử dụng trước khi xuất bản, đồng thời cần nhà cung cấp chứng minh đã kiểm tra hiện tượng ghi nhớ thay vì chỉ dựa vào người duyệt bằng mắt. |
