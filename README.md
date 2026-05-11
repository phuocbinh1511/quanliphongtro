      QUẢN LÝ CHO THUÊ PHÒNG TRỌ

1. Phân tích đề tài
1.1 Giới thiệu đề tài
●Tên đề tài: Xây dựng hệ thống Website Quản lý cho thuê phòng trọ (Phòng Trọ VN).
●Mô tả tổng quan: Đây là một hệ thống web toàn diện, kết hợp liền mạch giữa hai phân hệ chính: trang web Front-end phục vụ khách hàng (User) và trang quản trị Back-end dành cho ban quản lý (Admin). Giao diện được thiết kế chú trọng vào tính thẩm mỹ hiện đại, điều hướng thân thiện giúp tối ưu hóa trải nghiệm người dùng.
●Mục tiêu: Số hóa và tự động hóa toàn bộ quy trình vận hành của mô hình kinh doanh phòng trọ, từ khâu tiếp thị phòng trống, quản lý hợp đồng lưu trú, cho đến việc theo dõi chỉ số điện nước, phát hành hóa đơn và giải quyết yêu cầu bảo trì.

1.2 Xác định vấn đề thực tế
Đề tài giải quyết các "nỗi đau" (pain points) thực tế đang tồn tại ở nhiều mô hình cho thuê phòng trọ truyền thống:
●Đối với khách hàng: Khó khăn trong việc tìm kiếm thông tin phòng trống minh bạch. Không nắm rõ chi tiết các khoản phí dịch vụ hàng tháng. Gặp khó khăn, chậm trễ khi báo cáo sự cố hư hỏng cơ sở vật chất (điện, nước) qua tin nhắn thông thường.
●Đối với nhân viên/quản lý: Quản lý hợp đồng giấy tờ dễ thất lạc. Mất nhiều thời gian trong việc chốt số lượng điện nước từng phòng và tính toán thủ công, dễ dẫn đến sai sót.
●Đối với chủ trọ: Khó khăn trong việc kiểm soát dòng tiền, nợ đọng của khách. Thiếu các báo cáo thống kê trực quan về doanh thu và tỷ lệ lấp đầy để đưa ra quyết định kinh doanh kịp thời.

1.3 Đối tượng sử dụng
●Hệ thống được thiết kế để phục vụ 3 nhóm đối tượng chính:
○Người tìm phòng (Guest): Những người truy cập trang web để xem danh sách phòng, lọc tìm kiếm, xem chi tiết tiện ích và đặt lịch xem phòng trực tiếp.
○Khách đang thuê (User): Người đăng nhập vào Portal để xem hợp đồng điện tử cá nhân, đối soát hóa đơn thanh toán hàng tháng và tạo các Ticket yêu cầu bảo trì.
○Chủ trọ / Quản trị viên (Admin): Người có quyền truy cập cao nhất vào Dashboard để quản lý toàn bộ danh mục phòng, khách hàng, hợp đồng, tài chính và phân quyền hệ thống.

2. Phân chia task thành viên
Thành Viên	Công việc phụ trách
Phạm Ngọc Phi	- Phân tích đề tài quản lý cho thuê phòng trọ.
- Xác định chức năng hệ thống, đối tượng sử dụng.
- Thiết kế & Xây dựng các màn hình Giao diện Front-end (User) bao gồm: Tìm kiếm phòng, Chi tiết phòng và Cài đặt hồ sơ cá nhân.
- Tổng hợp tài liệu và hoàn thiện báo cáo cuối kì.
Hà Phước Bình	- Thiết kế & Xây dựng giao diện Front-end (User): Bảng điều khiển cá nhân (Dashboard), Thông tin hợp đồng.
- Thiết kế & Xây dựng giao diện Back-end (Admin): Bảng điều khiển tổng quan, Quản lý phòng trọ, Quản lý khách thuê và Quản lý hợp đồng.
- Xây dựng chức năng Phân quyền và Quản lý tài khoản (Admin).
Trương Văn Quang	- Thiết kế Cơ sở dữ liệu, vẽ sơ đồ ERD (Entity Relationship Diagram) cho các bảng cốt lõi.
- Xây dựng Module Tài chính: Tính toán hóa đơn, Quản lý thanh toán (Admin) và Lịch sử thanh toán (User).
- Xây dựng Module Báo cáo thống kê: Biểu đồ doanh thu, tỷ lệ lấp đầy.
- Xây dựng Module Dịch vụ: Quản lý Yêu cầu sửa chữa (cả luồng Admin & User).
