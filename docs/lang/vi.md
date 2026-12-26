<p align="center" dir="ltr"><a href="../../README.md">English</a> · <a href="../../docs/lang/zh-Hans.md">简体中文</a> · <a href="../../docs/lang/zh-Hant.md">繁體中文</a> · <a href="../../docs/lang/ja.md">日本語</a> · <a href="../../docs/lang/ko.md">한국어</a> · <a href="../../docs/lang/ru.md">Русский</a> · <a href="../../docs/lang/tr.md">Türkçe</a> · <strong>Tiếng Việt</strong> · <a href="../../docs/lang/ar.md">العربية</a> · <a href="../../docs/lang/fa.md">فارسی</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../branding/xtrim-dark.png">
    <img src="../../branding/xtrim-light.png" width="112" height="112" alt="Xtrim Pro">
  </picture>
</p>

<h1 align="center">Xtrim Pro</h1>

<p align="center">Chuyển giữa proxy và VPN trên máy Mac, theo dõi lưu lượng theo thời gian thực và tìm điểm nghẽn mạng.</p>

<p align="center">
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest/download/Xtrim-macOS.dmg"><strong>Tải cho Mac (DMG)</strong></a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/releases/latest">Ghi chú phát hành và mã kiểm tra</a> ·
  <a href="https://github.com/Zichao-xu/Xtrim-Pro/issues">Báo lỗi</a>
</p>

<p align="center">Máy Mac dùng chip Apple · macOS 14 trở lên</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../docs/images/hud-dark.png">
  <img src="../../docs/images/hud-light.png" alt="Tốc độ gửi nhận, các lần bắt tay và khôi phục kết nối trong 30 giây qua">
</picture>

<p align="center"><a href="../../docs/images/hud-motion.mp4">Xem bản minh họa 10 giây</a> · Dữ liệu mô phỏng</p>

## Bắt đầu

> **Trước khi cài đặt** — Bản này chưa được ký bằng Apple Developer ID và chưa được Apple công chứng. Giao diện điều khiển cục bộ không xác thực bên gọi. Người dùng hoặc tiến trình khác trên máy Mac có thể điều khiển kết nối. Chỉ sử dụng trên máy Mac cá nhân mà bạn tin cậy.

1. Mở tệp DMG và kéo **Xtrim.app** vào thư mục Ứng dụng. Khi mở lần đầu, hãy cho phép cài đặt dịch vụ nền.
2. Chọn cách kết nối bên dưới. Bạn cần có sẵn cấu hình proxy hoặc mạng AXIS.
3. Kết nối trong mục VPN rồi thử truy cập trang web hoặc thiết bị bạn cần. Khi đã kết nối thành công, bạn có thể bật kết nối tự động.

| Bạn đang có | Cách kết nối |
| --- | --- |
| Bộ định tuyến chạy mihomo, OpenClash hoặc Nikki | Vào Bảng điều khiển → Cài đặt → Bộ định tuyến để đồng bộ cấu hình qua SSH. Sau đó chọn mihomo trong mục VPN. |
| Đường hầm AXIS đã ghép đôi | Nhập tệp `.conf` trong Hồ sơ, rồi chọn AXIS trong mục VPN. |
| Mạng lưới AXIS (thử nghiệm) | Cài phần mở rộng nhân tương thích rồi mở VPN → AXIS. Bạn có thể truy cập các thiết bị trong mạng hoặc chọn một thiết bị làm cổng ra Internet. |

Chỉ có thể bật AXIS hoặc mihomo tại một thời điểm. Cổng ra của mạng AXIS xử lý IPv4 và DNS hệ thống. IPv6 vẫn dùng kết nối mạng cục bộ.

<details>
<summary>Cần cài gì để dùng mạng lưới AXIS trên v60?</summary>

v60 đã tích hợp AXIS v27. Mạng lưới còn cần [phần mở rộng nhân dành cho chip Apple](https://github.com/Zichao-xu/Xtrim-Pro/releases/tag/v56). Bạn phải hạ mức bảo mật của máy Mac để cài đặt, vì vậy hãy đọc hướng dẫn đi kèm trước. Nếu chỉ dùng mihomo thì không cần phần mở rộng này.

</details>

## Tính năng chính

| Công cụ | Công dụng |
| --- | --- |
| Sân khấu liên kết | Xem lưu lượng, các lần bắt tay và khôi phục kết nối trong 30 giây qua. Bấm vào đồ thị để ghim một giá trị. |
| Bảng điều khiển | Chuyển nút proxy, xem nhóm chính sách, gói đăng ký và quy tắc tên miền. |
| Đo tốc độ | Chạy thử từ máy Mac, bộ định tuyến hoặc máy chủ SSH. Dùng iperf3 để so sánh thông lượng giữa hai thiết bị. |
| Bảo vệ | Giữ trạng thái ngắt kết nối trên mạng tin cậy và tự động kết nối theo cài đặt khi rời mạng đó. |
| Purity | Khi không có cổng ra, chỉ cho phép lưu lượng đến mạng cục bộ, các dải IP của Trung Quốc và danh sách cho phép. Chế độ bảo vệ có thể vẫn ở trạng thái chờ nếu phát hiện proxy trong suốt tại cổng mạng. |
| Truyền tệp | Trao đổi tệp với thiết bị tương thích LocalSend. Cần xác nhận trước khi nhận tệp. |

## Câu hỏi thường gặp

<details>
<summary>Vì sao kết nối vẫn hoạt động sau khi thoát ứng dụng?</summary>

Dịch vụ nền chạy độc lập. Để ngắt kết nối và tắt bảo vệ, bấm Dừng trước khi thoát. Kiểm tra trạng thái kết nối trong Xtrim.

</details>

<details>
<summary>Làm sao để cập nhật hoặc gỡ cài đặt?</summary>

- **Cập nhật** — Bấm Dừng rồi thoát ứng dụng. Thay Xtrim.app trong thư mục Ứng dụng bằng bản mới. Mở lại và làm theo hướng dẫn để cập nhật dịch vụ nền.
- **Gỡ cài đặt** — Ngắt kết nối, chọn Cài đặt → Dịch vụ nền → Gỡ cài đặt rồi xóa ứng dụng. Cấu hình và tệp đã nhận vẫn được giữ lại.

</details>

<details>
<summary>Dữ liệu nào được gửi ra ngoài máy Mac?</summary>

Cấu hình được lưu trên máy Mac. Xtrim truy cập máy chủ và bộ điều khiển bạn chỉ định. Theo mặc định, trang tổng quan proxy dùng dịch vụ bên ngoài để kiểm tra IP công cộng và kết nối. Bạn có thể tắt kiểm tra tự động. Dịch vụ nền tìm thiết bị trong mạng cục bộ. Bạn có thể tắt nhận tệp trong Cài đặt.

Khi báo lỗi, hãy ghi rõ phiên bản ứng dụng, phiên bản macOS và các bước tái hiện. Xóa khóa riêng, thông tin xác thực của bộ điều khiển và địa chỉ cá nhân khỏi nhật ký. Không đăng toàn bộ cấu hình.

</details>

## Liên kết

[Các bản trước](../../docs/releases/README.md) · [Đối chiếu mã vấn đề](../../docs/issues.md) · [Giấy phép và mã nguồn bên thứ ba](../../components/README.md) · [Xtrim cho nền tảng khác](https://github.com/Zichao-xu/Xtrim)

Mã riêng của Xtrim Pro trong các phiên bản mới được phát triển dưới dạng mã nguồn đóng. Giấy phép Apache 2.0 đã cấp cho các phiên bản trước vẫn có hiệu lực.
