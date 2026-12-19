# Hướng dẫn cập nhật v1.2.0 lên GitHub → Vercel

Bản cập nhật có 3 tính năng mới: **Duyệt hàng loạt đề xuất**, **Xóa thẻ ngay trên Bảng Excel nhanh**, và **Nhập Excel tùy chọn Thay thế toàn bộ dữ liệu hiện có**.

Chỉ cần thay đúng **7 file** sau (giữ nguyên đúng thư mục):

```
CHANGELOG.md
package.json
package-lock.json
src/App.tsx
src/components/admin/AdminBranchEditorTab.tsx
src/components/admin/ApprovalQueueModal.tsx
src/components/modals/AuthAndBackupModal.tsx
```

---

## Cách 1 — Kéo thả trên web GitHub (không cần cài git, dễ nhất)

1. Giải nén file `cap-nhat-v1.2.0.zip` vừa tải về.
2. Mở `github.com/thanhsangbkdn/Gia-pha-` (nhánh `main`).
3. Bấm **Add file → Upload files**.
4. Kéo thả **các file và thư mục nằm BÊN TRONG** thư mục `cap-nhat-v1.2.0` (tức là `CHANGELOG.md`, `package.json`, `package-lock.json`, thư mục `src` — đừng kéo chính thư mục `cap-nhat-v1.2.0`). GitHub tự giữ đúng cấu trúc `src/...` và chép đè 7 file cũ.
5. Điền nội dung commit, ví dụ: `v1.2.0: duyệt hàng loạt + xóa trên bảng Excel + nhập Excel thay toàn bộ`, rồi bấm **Commit changes**.
6. Vercel sẽ **tự động build lại** (mỗi commit lên `main` = 1 lần deploy mới). Theo dõi ở `vercel.com` → chọn project → tab **Deployments**: thấy chấm xanh **Ready** là xong, khoảng 1–2 phút.
7. Mở lại app trên Vercel để kiểm tra 3 tính năng mới.

> Nếu không tiện kéo thả: có thể mở từng file trên GitHub → bấm biểu tượng ✏️ (Edit) → Ctrl+A rồi dán nội dung file mới tương ứng → Commit. Làm đủ cho 7 file.

## Cách 2 — Dùng git trên máy (nếu bạn đã clone repo về máy)

1. Giải nén `cap-nhat-v1.2.0.zip`, chép đè 7 file vào đúng đường dẫn trong thư mục repo.
   - Hoặc dùng bản vá: `git apply cap-nhat-v1.2.0.patch` (đã kiểm tra áp sạch trên mã nguồn đang có trên GitHub).
2. Đẩy lên:
   ```
   git add CHANGELOG.md package.json package-lock.json src/App.tsx src/components/admin/AdminBranchEditorTab.tsx src/components/admin/ApprovalQueueModal.tsx src/components/modals/AuthAndBackupModal.tsx
   git commit -m "v1.2.0: duyệt hang loat, xoa tren bang Excel, nhap Excel thay toan bo"
   git push
   ```
3. Vercel tự deploy lại như trên.

---

## Lưu ý quan trọng

- **Không cần chạy migration Supabase** — bản này không đổi database, chỉ deploy lại là dùng được.
- **Không cần đổi biến môi trường** — dùng nguyên cấu hình Vercel đang có.
- CI trên GitHub Actions (`npm run kiem`) đã chạy đạt trên bản v1.2.0 trước khi đóng gói.

---

## ⚠️ Bảo mật khẩn: file .env đã bị đưa lên repo PUBLIC

Repo `thanhsangbkdn/Gia-pha-` đang ở trạng thái **public**, và commit mới nhất ("Create .env") đã công khai file `.env` thật, chứa:

| Biến | Mức độ |
|---|---|
| `SUPABASE_SERVICE_ROLE_KEY` | **Nghiêm trọng** — key chủ của database, ai cũng có thể đọc/ghi/xóa toàn bộ dữ liệu qua API, bỏ qua mọi phân quyền |
| `RESEND_API_KEY` | Nghiêm trọng — kẻ khác dùng tài khoản email của bạn gửi thư loạt |
| `CRON_SECRET` | Có thể bị lợi dụng gọi API nhắc giỗ |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_ADMIN_EMAIL`, `VITE_MEMBER_EMAIL` | Ít nguy hiểm hơn (anon key vốn chạy công khai trong app), nhưng nên để vào Vercel thay vì repo |
| `VITE_CHU_HUY_HIEU`, `VITE_KHUNG_IN_CO_SAN_CHU`, `SUPABASE_URL`, `REMINDER_FROM_EMAIL` | Cấu hình, không phải bí mật |

**Cần làm theo thứ tự:**

1. **Thêm biến môi trường vào Vercel trước:** `vercel.com` → project → **Settings → Environment Variables** → tạo đủ các biến ở bảng trên (giá trị lấy từ file `.env` hiện có) → bấm **Redeploy** ở tab Deployments. App vẫn chạy bình thường vì Vercel sẽ cấp biến thay cho file `.env`.
2. **Xóa `.env` khỏi GitHub:** mở `github.com/thanhsangbkdn/Gia-pha-/blob/main/.env` → bấm biểu tượng thùng rác (Delete file) → Commit. Lưu ý lịch sử commit vẫn còn giá trị cũ nên bước 3 là bắt buộc.
3. **Đổi mọi key đã lộ** (kể cả sau khi xóa file, key cũ vẫn hợp lệ cho đến khi đổi):
   - Supabase Dashboard → Project Settings → API: reset `service_role` key (và nên reset cả `anon` key) → cập nhật giá trị mới vào Vercel Environment Variables → Redeploy.
   - Resend → tạo API key mới, vô hiệu hóa key cũ → cập nhật vào Vercel.
   - Tự đặt lại `CRON_SECRET` mới → cập nhật vào Vercel.
4. Nếu muốn an toàn hơn về lâu dài: cân nhắc chuyển repo sang **Private** (GitHub miễn phí cho repo riêng), hoặc với key lộ sâu trong lịch sử thì dùng `git filter-repo`/BFG để quét sạch lịch sử, hoặc khởi tạo lại repo từ bản sạch.
