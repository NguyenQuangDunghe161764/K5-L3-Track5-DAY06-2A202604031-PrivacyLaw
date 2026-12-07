# Lab 6 · Ghi kết quả · CaseCo

## Chu trình 1 · Cơ sở pháp lý

- Việc cần cân nhắc kỹ nhất là H7. Kết quả phân tích cho phép dùng số tổng hợp khi đã khử nhận dạng thực sự theo Điều 2 Luật 91/2025. Mã `LUAT_KHAC` là quy ước cho bảng có bộ mã hữu hạn. Việc dùng dữ liệu gốc để tạo bảng vẫn cần cơ sở và biện pháp bảo vệ. Chưa có ghi nhận thảo luận trên lớp.
- H1 và H5 cùng liên quan dữ liệu chuyến. H1 phục vụ thực hiện chuyến, còn H5 dùng lịch sử cho mục đích định giá bảo hiểm và đề bài mô tả hành vi bán dữ liệu.
- B là màn hình duy nhất đạt đủ năm điều kiện trong mô phỏng. C thất bại về tính tự nguyện vì tài xế từ chối thì mất khả năng nhận chuyến.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn phản hồi / thực hiện | Tình trạng máy in (mốc 08/12/2026) | Đối chiếu |
|---|---|---|---|
| Y02 (xóa) | 09/11 / 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý với phép tính ngày. Mốc hoàn thành 04/12 trong hạn cả bên ngoài. Cần hồ sơ xóa, kể cả bản nhận Excel. |
| Y05 (phản đối dùng để huấn luyện) | 01/12 / 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý theo phạm vi hiện biết. Ngừng lấy dữ liệu từ kho và loại khỏi tập huấn luyện đã xác định; rà bản chụp và mô hình đã tạo. |
| Y06 (rút đồng ý tiếp thị) | 07/12 / 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý tại mốc kiểm. Chặn gọi và đồng bộ việc rút tại hệ thống tiếp thị và bên ngoài. |
| Y08 (xóa) | 02/12 / 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý. Theo dõi việc xóa ở các bản sao và phần giữ bắt buộc, không suy từ ngày phản hồi rằng đã xóa. |

- Lineage có `file_excel_doi_tac`, xuất từ kho phân tích sang đối tác bảo hiểm. Đã đưa vào bản đồ với mục đích khác và chưa xác lập căn cứ. Cần kiểm bên nhận, nơi giữ và bằng chứng xóa.
- Y02 giữ tại `he_thong_ke_toan` đúng phần chứng từ thuộc diện giữ theo khoản 5 Điều 41 Luật Kế toán 88/2015, khi dùng trực tiếp để ghi sổ và lập báo cáo tài chính thì tối thiểu 10 năm. Khoanh quyền truy cập và ngừng dùng cho mục đích khác. Bộ kiểm gắn căn cứ ở cấp hệ thống, còn thao tác thực tế cần phân loại ở cấp hồ sơ.
- Cột cơ sở trong bản đồ mô tả cơ sở chính hoặc khoảng trống. Đồng ý SMS không tự mở rộng sang nền tảng quảng cáo. Phân tích và huấn luyện cần rà căn cứ riêng. Cơ sở và thời hạn sao lưu phụ thuộc dữ liệu gốc, nhu cầu khôi phục và hồ sơ chuyển.

## Chu trình 3 · k-ẩn danh

- Gộp tuổi theo thập niên, giữ quận và giới tính. Máy in 12 dòng, 4 nhóm, k = 3, l = 1, không bỏ dòng.
- Nhóm nữ 30–39 ở Quận 3 có cùng điểm đến Bệnh viện Ung bướu. Người biết tuổi theo khoảng, quận và giới tính vẫn suy ra được điểm đến của người thuộc nhóm.
- Phần mở rộng 300 chuyến là tùy chọn và chưa thực hiện.

## Lab 6 · DPIA

- Máy đánh dấu 3 chặng ra nước ngoài, gồm 2 chặng Singapore đã được đặc tả và 1 chặng SDK chưa rõ nơi lưu được đánh dấu dự phòng. Máy tìm 4 trường thu thừa so với tập trường cần khai báo.
- Điểm còn lại cao nhất theo dự báo là 6/9 ở R2 và R3. Kết luận: DUNG thiết kế hiện tại.
- Câu hỏi cho Pháp chế: Khi thiết kế lại xác thực theo rủi ro, cần bằng chứng gì để chứng minh xử lý sinh trắc thực sự cần cho thỏa thuận với tài xế, và căn cứ nào áp dụng cho từng mục đích SafeScore?

## Nguồn và xác minh

- Kết luận pháp lý H1–H8, A–D, mã căn cứ mục đích DPIA và thời hạn quyền sử dụng đặc tả bài, [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160), [Nghị định 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?docid=216387&pageid=27160) và [Luật Kế toán 88/2015/QH13](https://vanban.chinhphu.vn/?docid=183198&lang=vi&pageid=27160).
- Các rủi ro R1–R7 và biện pháp do trợ lý AI soạn từ [đặc tả](../du-lieu/mo-ta-tinh-nang.md), [danh sách SDK](../du-lieu/sdk-thu-thap.csv), danh mục dữ liệu và thang điểm của lab. Điểm là đánh giá định tính cho tình huống mô phỏng; nhóm cần đối chiếu với slide và văn bản gốc.

**Kết luận:** Ưu tiên theo dõi bản sao phía sau lineage, kiểm nguy cơ suy ra thuộc tính khi công bố, và dừng thiết kế FaceCheck/SafeScore hiện tại cho đến khi kiểm chứng các điều kiện trong DPIA.
