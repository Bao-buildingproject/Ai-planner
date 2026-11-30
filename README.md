# Ai Planner (bản web tĩnh)

Nhánh này chứa trang web chạy trên GitHub Pages: https://bao-buildingproject.github.io/Ai-planner/

- **Nhiều tài khoản trên một máy:** tạo tài khoản, đăng nhập, đăng xuất, đổi mật khẩu, xóa tài khoản. Mỗi tài khoản có kế hoạch riêng.
- **Xem theo tuần hoặc theo ngày:** chế độ Ngày có dòng thời gian 24 giờ trong một khung vừa màn hình, tự cuộn tới giờ hiện tại, đặt sát phía trên để thấy các giờ sắp tới (hôm nay), tới việc đầu tiên (ngày khác) hoặc 08:00 (ngày trống) và đi theo giờ khi bạn chưa tự cuộn; nút "Bây giờ" để quay lại. Bấm vào một khung giờ trống để thêm việc vào giờ đó. Kéo khối việc lên/xuống để dời giờ, kéo mép dưới để kéo dài (bước 15 phút, có Hoàn tác, Esc để hủy; trên điện thoại kéo bằng tay nắm ⠿). Nút ↑/↓ 3 giờ để nhảy nhanh. Khung kéo tiếp qua nửa đêm tới 06:00 sáng hôm sau. Khối việc có giờ bắt đầu và kết thúc, việc trùng giờ xếp cạnh nhau, giờ đã qua được tô mờ.
- **Nhắc nhở:** mỗi việc có giờ bắt đầu có thể nhắc trước 0, 5, 10, 15, 30 hoặc 60 phút. Thẻ nhắc hiện trên trang (Đã xong, Báo lại 5 phút, Đóng), thêm thông báo trình duyệt khi đang ở tab khác nếu bạn cho phép. Chỉ nhắc khi trang đang mở (kể cả tab nền); đóng trình duyệt thì không nhắc.
- **Ghi nhớ đăng nhập:** chọn thì giữ đăng nhập 30 ngày trên máy đó; không chọn thì thoát khi đóng tab.
- Tài khoản và kế hoạch lưu trong trình duyệt của từng máy, không gửi đi đâu, nên điện thoại và máy tính không tự đồng bộ. Mật khẩu chỉ ngăn người dùng chung máy mở nhầm, không mã hóa dữ liệu, và không khôi phục được khi quên.
- Nút "Tải bản sao lưu" và "Nhập từ file" dùng để chuyển dữ liệu sang máy khác hoặc sang bản có máy chủ.
- Bản có máy chủ thật (đồng bộ giữa các thiết bị, Next.js + PostgreSQL) nằm ở nhánh `claude/ai-planner-v2`.
