# DPIA capstone — Quyền xem email trong hồ sơ hỗ trợ

## 1 · Mô tả

Tính năng được đánh giá: Nhân viên hỗ trợ tra cứu email khách hàng để liên hệ khi xử lý hồ sơ được giao. Ngày đánh giá: 07/12/2026. Trạng thái: Đánh giá ở giai đoạn thiết kế.

## 2 · Luồng dữ liệu

Luồng đề xuất. Nhân viên mở một hồ sơ. Máy chủ xác định nhân viên từ phiên đăng nhập, đọc trạng thái và người được giao hồ sơ, sau đó mới quyết định có trả về email của khách hàng gắn với hồ sơ hay không. Màn hình chỉ hiển thị địa chỉ khi nhân viên cần liên hệ. Nếu hồ sơ đã đóng hoặc chuyển giao, quyền xem theo phân công cũ hết hiệu lực.

Mục 4 của Báo cáo triển khai và quản trị dữ liệu đơn hàng đề xuất nhãn Hạn chế cho customers.email và ghi “Nhân viên hỗ trợ được xem trong phạm vi hồ sơ đang xử lý.” Báo cáo dùng trường khách hàng giả định để thiết kế chính sách. Dòng này xác lập yêu cầu nghiệp vụ. Bằng chứng về màn hình, API và vị trí kiểm tra quyền trong mã nguồn vẫn còn thiếu.

## 3 · Mục đích và cơ sở pháp lý

Mục đích được nêu trong bản dự thảo là liên hệ khách hàng khi xử lý hồ sơ được giao. Căn cứ sử dụng email đang chờ Data Owner xác nhận.

## 4 · Cần thiết

Tính cần thiết và giới hạn. Người chịu tác động là khách hàng có hồ sơ hỗ trợ. Địa chỉ đầy đủ cần cho bước liên hệ trực tiếp. Danh sách hồ sơ và báo cáo tổng hợp chỉ cần mã hồ sơ, trạng thái hoặc số liệu tổng hợp. Phạm vi đánh giá kết thúc khi địa chỉ hiển thị cho nhân viên. Trước khi dùng dữ liệu thật, Data Owner cần xác nhận căn cứ sử dụng email, thông tin đã cung cấp cho khách hàng, đầu mối tiếp nhận yêu cầu liên quan đến dữ liệu và thời hạn giữ hồ sơ, nhật ký.

## 5 · Rủi ro cho người có dữ liệu

Thang điểm đề xuất dùng khả năng xảy ra (K) và mức tác động (T), mỗi yếu tố từ 1 đến 3 tương ứng thấp, vừa, cao. Điểm bằng K × T. Các điểm dưới đây là ước lượng trước kiểm soát dựa trên giả định thiết kế.

| Tình huống và hậu quả | K × T | Biện pháp đề xuất |
| --- | --- | --- |
| Nhân viên xem email ngoài hồ sơ được giao. Khách hàng có thể bị liên hệ ngoài mong muốn, đồng thời lộ việc họ có hồ sơ hỗ trợ. | 2 × 3 = 6. Nhân viên có quyền vào chức năng và địa chỉ cho phép liên hệ trực tiếp. | Máy chủ kiểm tra vai trò, phân công hiện tại, trạng thái hồ sơ và liên kết hồ sơ–khách hàng trước khi trả email. |
| Email được chép vào log khi mở hồ sơ. Người đọc log có thể nhận diện khách hàng sau khi hồ sơ đã đóng. | 2 × 2 = 4. Log có thể được nhiều người vận hành đọc lại. | Nhật ký chỉ ghi mã nhân viên, mã hồ sơ, thời điểm và quyết định. Giới hạn quyền đọc log và áp dụng thời hạn lưu được duyệt. |

### Kiểm chứng

Dùng cùng một tài khoản nhân viên và hai hồ sơ giả lập đang mở, mỗi hồ sơ có một địa chỉ thử riêng. Lưu tên màn hình, phương thức và đường dẫn API, phiên bản mã nguồn cùng tệp và dòng thực thi quyết định quyền. Các kết quả dưới đây là tiêu chí đạt.

| Ca kiểm chứng | Kết quả cần quan sát | Bằng chứng cần lưu |
| --- | --- | --- |
| A. Mở hồ sơ được giao cho tài khoản thử | Phản hồi trả đúng email của khách hàng thuộc hồ sơ. Màn hình hiển thị đúng địa chỉ đó. | Phản hồi API và ảnh màn hình dùng dữ liệu giả lập. |
| B. Mở hồ sơ giao cho nhân viên khác | Phản hồi từ chối hoặc loại email. Địa chỉ thử vắng mặt trong cả phản hồi và màn hình. | Phản hồi API và ảnh màn hình cùng phiên bản với ca A. |
| C. Kiểm tra nhật ký của A và B | Tra được hai quyết định cấp hoặc từ chối quyền. Cả hai địa chỉ thử đều vắng mặt trong log. | Trích đoạn nhật ký tương ứng với hai yêu cầu. |

## 6 · Kết luận

Kết luận hiện tại. Chưa có kết quả chạy cho A, B hoặc C nên chưa chấm điểm sau biện pháp. QA ghi nhận kết quả thực tế. Nếu ca B trả về email hoặc ca C ghi email vào log, nhóm sửa kiểm soát liên quan rồi kiểm thử lại. Data Owner xem bằng chứng, chấm lại từng rủi ro và ghi quyết định trước khi cho phép sử dụng dữ liệu thật.
