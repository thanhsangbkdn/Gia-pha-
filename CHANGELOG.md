# Nhật ký cập nhật

## v1.2.0 — 19/12/2026
- Duyệt hàng loạt: hộp Quản trị phê duyệt có nút duyệt một lần mọi đề xuất không tranh chấp (đề xuất đầu tiên của mỗi đối tượng theo FIFO, bỏ qua đề xuất thứ tự vợ và đề xuất cần phân xử — phần còn lại duyệt thủ công như cũ).
- Xóa thẻ ngay trên Bảng Excel nhanh: cột Xóa cuối bảng, 2 bước xác nhận từng dòng; đi qua cùng hàm với hộp sửa trực tiếp nên có Hoàn tác và tự dồn thứ tự anh chị em phía sau.
- Nhập Excel tùy chọn Thay thế toàn bộ dữ liệu hiện có: mặc định vẫn chỉ thêm người mới; đánh dấu ô mới trong mục Nhập gia phả từ Excel thì mọi người không có trong file sẽ bị xóa, màn hình So sánh liệt kê người bị xóa và yêu cầu mật khẩu Admin trước khi ghi (giống ô "Thay toàn bộ" của nhập CSV).
- Không đổi database: không cần chạy thêm migration, deploy lại là dùng được.

## v1.1.0 — 17/12/2026
- Xếp thứ tự vợ lên/xuống, tự đánh số lại.
- Bỏ tích hiển thị: ẩn cả phả đồ online và bản in, chỉ còn chi tiết quan hệ; danh sách ẩn trong In ấn.
- Tiến độ xác nhận: Hiển thị danh sách Tất cả/Đã/Chưa, XÁC NHẬN một chạm; bỏ Copy link chi.
- Nâng cấp từ v1.0: sao lưu trước, chạy migration còn thiếu theo thứ tự `0001` → `0002` → `0003` trong `supabase/migrations/` (chạy lại không lỗi), deploy lại, dữ liệu/xác nhận giữ nguyên.

## v1.0.0 — 16/12/2026
- Bản chia sẻ đầu tiên: phả đồ online, bản in 120x240, xác nhận họ hàng, Auth Admin/Thành viên.
