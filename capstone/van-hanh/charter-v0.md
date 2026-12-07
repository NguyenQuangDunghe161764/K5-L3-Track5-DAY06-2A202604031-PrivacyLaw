# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Mục tiêu. Bảo đảm nhân viên hỗ trợ có thể liên hệ đúng khách hàng khi xử lý hồ sơ được giao và nhóm có thể truy vết quyết định cấp quyền mà vẫn bảo vệ địa chỉ email.

Quy tắc truy cập đề xuất. Gắn nhãn Hạn chế cho customers.email. Máy chủ chỉ trả email khi người yêu cầu có vai trò hỗ trợ, hồ sơ còn đang xử lý và đang được giao cho chính người đó. Máy chủ xác định khách hàng từ hồ sơ. Khi thiếu thông tin phân công hoặc hồ sơ hết hiệu lực, phản hồi phải loại địa chỉ email. Phạm vi quyền này không bao gồm xuất danh sách địa chỉ hoặc dùng email cho tiếp thị.

| Vai trò | Trách nhiệm và bằng chứng bàn giao |
| --- | --- |
| Data Owner | Duyệt mục đích, phạm vi và thời hạn lưu. Ghi quyết định chấp nhận rủi ro còn lại hoặc yêu cầu sửa trước khi dùng dữ liệu thật. |
| Data Steward | Duy trì mục catalog, định nghĩa “hồ sơ đang xử lý” và điều kiện thu hồi quyền. Liên kết mục catalog với phiên bản DPIA và bằng chứng kiểm thử. |
| Data Custodian / nhóm backend | Thực thi kiểm tra trên máy chủ. Bàn giao tên endpoint, phiên bản mã nguồn, vị trí kiểm tra và cấu hình nhật ký. |
| QA | Chạy các ca A–C bằng dữ liệu giả lập. Lưu kết quả thực tế, phiên bản đã thử và lỗi còn mở. |
| Data Consumer / nhân viên hỗ trợ | Chỉ sử dụng địa chỉ để liên hệ phục vụ hồ sơ được giao. Báo cho Data Steward khi thấy địa chỉ ngoài phạm vi. |

Tiêu chí nghiệm thu. Data Steward tập hợp dòng catalog, bằng chứng kiểm tra quyền trên máy chủ và kết quả A–C. Data Owner ghi ngày, phiên bản, điểm rủi ro còn lại và quyết định. Khi thay đổi cách phân công, trạng thái hồ sơ, nơi hiển thị email hoặc nội dung log, nhóm cập nhật DPIA và kiểm thử lại phần bị ảnh hưởng.

Trạng thái phê duyệt. Bản đề xuất cho capstone. Đã có bằng chứng về yêu cầu quản trị. Việc triển khai, kiểm thử và phê duyệt sử dụng dữ liệu thật đang chờ xác nhận.

[Bản nháp DPIA về quyền xem email](../dpia-nhap.md).

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>
