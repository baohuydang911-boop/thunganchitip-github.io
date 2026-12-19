# Thu ngân – chia tip

Trang web một file (`index.html`) để nhập bill CK, TM, QT của tiệm, chia tip cho thợ và tự ra báo cáo cuối ngày theo mẫu.

## Dùng thế nào

Mở `index.html` bằng trình duyệt, hoặc đăng lên GitHub Pages (xem bên dưới). Không cần cài gì thêm.

1. Thêm thợ ở tab **Nhập bill** (ô *Thêm nhân viên*). Có thể thêm nhiều chi nhánh bằng ô *Tên chi nhánh mới*.
2. Nhập từng bill: chọn CK, TM hoặc QT, gõ bill, tip, chọn thợ.
3. Cuối ca sang tab **Cuối ca** để nhập số liệu, xem cảnh báo và sao chép báo cáo.
4. Tab **Đếm tiền** giúp đếm tiền mặt theo mệnh giá và đối chiếu với sổ.
5. Bấm **Ngày mới** để chốt báo cáo và dọn số liệu.

Hướng dẫn chi tiết: [HUONG-DAN.md](HUONG-DAN.md).
Tài liệu để dạy Claude hỗ trợ dùng trang: [TAI-LIEU-CHO-CLAUDE.md](TAI-LIEU-CHO-CLAUDE.md).

## Cài như ứng dụng

Có thể cài trang vào màn hình chính và dùng cả khi mất mạng: Android Chrome menu ⋮ chọn *Cài đặt ứng dụng*; iPhone Safari chọn *Chia sẻ, Thêm vào Màn hình chính*; máy tính Chrome bấm biểu tượng cài đặt trên thanh địa chỉ. Khi có mạng, trang tự lấy bản mới nhất.

## Dữ liệu lưu ở đâu

Dữ liệu **chỉ lưu trong trình duyệt của máy đang dùng** (localStorage). Vì vậy:

- Máy khác, hoặc trình duyệt khác trên cùng máy, sẽ **không thấy** dữ liệu này.
- Xóa dữ liệu duyệt web thì **mất** bill và báo cáo đã chốt. Vì vậy trang **tự lưu file sao lưu về máy mỗi khi bấm Ngày mới**, và có nút **Sao lưu ngay**, **Khôi phục từ file** trong mục Cài đặt. Hãy giữ các file sao lưu cẩn thận.
- Mỗi người dùng đường link của mình có dữ liệu riêng, không ai xem được dữ liệu của người khác.

## Đăng lên GitHub Pages

1. Tạo repo mới trên GitHub, tải **tất cả** các file trong thư mục này lên (gồm `index.html`, `manifest.webmanifest`, `sw.js` và 3 file biểu tượng `icon-*.png`). Thiếu file thì chức năng cài như ứng dụng sẽ không chạy.
2. Vào **Settings, Pages**, chọn nhánh `main`, thư mục gốc, bấm Save.
3. Chờ khoảng 1 phút, trang mở tại `https://<tên-bạn>.github.io/<tên-repo>/`.

## Lưu ý

- Trang tải font từ Google Fonts. Mất mạng thì chỉ đổi font, trang vẫn chạy.
- Các con số tính toán nên được kiểm tra với phần mềm bán hàng của tiệm trước khi dùng cho việc chi trả.
