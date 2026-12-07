# DPIA · FaceCheck và SafeScore · CaseCo

## 1 · Mô tả

- FaceCheck xác minh người nhận chuyến đầu ca và tạm khóa khi không khớp hai lần. SafeScore tính điểm từ dữ liệu lái xe rồi dùng điểm để xếp chuyến, xét thưởng và kỷ luật. Phạm vi là thiết kế 0.9 trước khi triển khai.
- CaseCo là bên kiểm soát. FaceCheck Pte. Ltd. là bên xử lý khi đối sánh theo chỉ dẫn. Nếu dùng dữ liệu cho mô hình của mình, phải đánh giá riêng vai trò và căn cứ. Nhà cung cấp đám mây xử lý sao lưu. Vai trò và vị trí SDK cần được xác minh qua hợp đồng và luồng mạng.
- Quy mô dự kiến là toàn bộ tài xế bật nhận chuyến. Đặc tả chưa có số tài xế hay ngày triển khai. Trưởng vận hành phải cung cấp số tài khoản hoạt động và phạm vi thử điểm trước khi duyệt.

## 2 · Mục đích, loại dữ liệu và luồng

- Đối chiếu [bảng luồng](luong-du-lieu.csv), [bảng mục đích](muc-dich.csv), [sơ đồ](../ket-qua/dpia-tom-tat.md) với đặc tả và cấu hình SDK. Bảng mục đích ghi căn cứ cho thiết kế đang xét. Điều 19(1)(d) chỉ là khả năng cho phương án thiết kế lại khi chứng minh được dữ liệu cần để thực hiện thỏa thuận.
- Máy liệt kê dữ liệu nhạy cảm: `anh_cccd`, `anh_khuon_mat`, `danh_sach_ung_dung`, `toa_do_gps`, `vector_khuon_mat`. Theo danh mục bài lab, căn cước chứa thông tin giấy tờ và ảnh cá nhân, ảnh và vector dùng định danh sinh trắc, danh sách ứng dụng có thể tiết lộ hành vi và GPS tiết lộ vị trí.
- Xếp chuyến, thưởng và kỷ luật cần đánh giá riêng với việc đo an toàn. Việc nhà cung cấp dùng lại ảnh và việc SDK phân tích app cũng là mục đích riêng.

## 3 · Cần thiết và cân xứng

- 41 vụ cho mượn tài khoản cho thấy vấn đề cần giải quyết. Con số này chưa chứng minh quét mỗi ca là tần suất cần thiết. So sánh xác thực khi đổi thiết bị hoặc có hành vi bất thường, đăng nhập tăng cường và xác minh thủ công. Đo tỉ lệ phát hiện, bỏ sót và khóa nhầm trước khi xem xét thí điểm.
- Tránh gửi căn cước mỗi ca. Ưu tiên xác minh ban đầu trong nước, sau đó dùng mã xác thực hoặc chỉ nhận kết quả đối sánh. Loại vector khỏi kho CaseCo nếu chỉ cần kết quả.
- Hạn chế tín hiệu lái xe trong chuyến. Thử tính sự kiện phanh gấp, tăng tốc và quá tốc độ trên thiết bị, gửi số liệu tổng hợp thay cho tọa độ liên tục. Giữ các tín hiệu cần thiết trong thời gian đủ để xử lý khiếu nại.
- Bộ kiểm chỉ ra `anh_cccd`, `danh_ba_dien_thoai`, `danh_sach_ung_dung` và `vector_khuon_mat` không có trong tập trường cần. Tắt thu danh bạ và danh sách ứng dụng, kiểm chứng bằng log mạng. Loại việc gửi lại căn cước mỗi ca và lưu vector tại CaseCo khỏi thiết kế đề xuất.
- Đàm phán bỏ quyền dùng lại ảnh và điều khoản lưu ảnh 90 ngày. Nếu nhà cung cấp không sửa hợp đồng hoặc không chứng minh được xóa, dừng luồng. Ảnh mang nhãn khử nhận dạng cần được kiểm chứng theo Điều 2 và Điều 15 Luật 91/2025.

## 4 · Chuyển ra nước ngoài

- Hai chặng được xác nhận là app gửi ảnh đến API FaceCheck ở Singapore và kho TP.HCM sao lưu sang vùng Singapore. SDK là chặng thứ ba do công cụ đánh dấu dự phòng vì chưa biết nơi lưu. Tạm ngắt SDK cho đến khi xác minh.
- Trước khi mở luồng, hoàn thiện bản đồ trường, nước nhận, nhà thầu phụ, thời hạn lưu, quy trình xóa và hợp đồng. Hồ sơ chuyển theo Điều 20 Luật 91/2025 và Điều 18 Nghị định 356/2025 gồm báo cáo Mẫu 09, đơn theo Mẫu 01a/01b tương ứng và tài liệu liên quan. Gửi cơ quan chuyên trách trong 60 ngày từ ngày đầu tiên chuyển, nếu thuộc diện phải nộp. Chưa có căn cứ xác nhận sao lưu đủ điều kiện miễn theo Điều 20 khoản 6 điểm b.
- Hồ sơ đánh giá tác động xử lý theo Điều 21 Luật 91/2025 và Điều 19 Nghị định 356/2025 gồm báo cáo Mẫu 10, đơn theo Mẫu 02a/02b tương ứng và tài liệu liên quan. Gửi cơ quan chuyên trách trong 60 ngày từ ngày đầu tiên xử lý nếu thuộc diện phải nộp. Trạng thái hiện tại là bản lab, chưa có bằng chứng nộp hồ sơ.

## 5 · Quyền của tài xế

- Thông báo trước về trường dữ liệu, mục đích riêng, cơ sở, tần suất, người nhận và quốc gia, thời hạn lưu, ảnh hưởng đến nhận chuyến và cách thực hiện quyền. Nếu dựa vào đồng ý, phải có phương án từ chối thực sự khả thi.
- Cho khiếu nại trong app hoặc qua tổng đài. Trưởng vận hành tài xế chịu trách nhiệm để một người xem xét chứng cứ, sửa điểm hoặc mở khóa và giải thích kết quả. Trong lúc rà, không dùng kết quả tranh chấp để giáng mức ưu tiên.
- Lịch đề xuất cần phê duyệt: xóa ảnh đầu ca ngay sau đối sánh, tối đa 24 giờ nếu cần xử lý ngoại lệ; không lưu vector ở CaseCo và yêu cầu nhà cung cấp xóa bản dùng một lần ngay sau đối sánh; GPS thô trong chuyến tối đa 7 ngày. Cho phép giữ riêng sự kiện có khiếu nại đang xử lý theo quyết định có căn cứ và hạn cụ thể. Xóa ở hệ thống chính, kiểm chứng xóa nhà cung cấp, để bản sao hết vòng đời và áp lại yêu cầu xóa khi phục hồi.
- Nhận yêu cầu rút đồng ý hoặc phản đối qua cài đặt và kênh bảo vệ dữ liệu. Phản hồi trong 2 ngày làm việc, thực hiện trong 15 ngày hoặc 20 ngày nếu phải yêu cầu bên xử lý hay bên thứ ba cùng ngừng. Điều 5 Nghị định 356/2025 có ngoại lệ tương ứng khi xử lý theo Điều 19. Thông báo FaceCheck theo mã yêu cầu, theo dõi xác nhận ngừng hoặc xóa.
- Khi lộ dữ liệu vị trí hoặc sinh trắc, báo tài xế bị ảnh hưởng trong 72 giờ từ khi phát hiện. Báo cơ quan chuyên trách theo Mẫu 08 theo Điều 28 và lưu hồ sơ ít nhất 5 năm sau khi khắc phục theo Điều 29 Nghị định 356/2025. Hợp đồng yêu cầu FaceCheck báo CaseCo ngay khi phát hiện, cung cấp phạm vi và cập nhật diễn biến; đầu mối CaseCo ghi mốc phát hiện, khoanh vùng và điều phối thông báo.

## 6 · Kết luận

**Kết luận:** DUNG

- Dừng triển khai thiết kế 0.9. Điều kiện trình lại: thử phương án xác thực ít xâm phạm, chứng minh căn cứ từng mục đích, chặn SDK thu thừa, đàm phán lại hợp đồng và xác minh xóa, bỏ quyết định bất lợi chỉ dựa vào điểm, kiểm sai số và hoàn thiện hồ sơ chuyển.
- Rủi ro còn lại cao nhất theo dự báo là 6/9 cho R2 và R3. Dùng lại ảnh khó kiểm chứng, và sai số đối sánh hoặc chấm điểm vẫn có thể làm mất thu nhập. Các điểm sau giả định biện pháp đã thực thi. Trước khi kiểm chứng, giữ điểm ban đầu để ra quyết định.
- Người ký dự kiến: Giám đốc vận hành CaseCo. Nhân sự bảo vệ dữ liệu rà soát trước khi ký. Trạng thái: hồ sơ mô phỏng, chưa ký hoặc triển khai.
