# Phiếu thực hành - Quản trị dữ liệu trong cơ quan nhà nước (bản web, khóa rút gọn)

Bản web của "Phiếu thực hành" dành cho cán bộ, công chức các sở, ban, ngành và UBND phường, xã. Mỗi ngày 2 bài, học viên tự làm trên trình duyệt; bài làm tự lưu trên máy đang dùng.

**Mã bài:** BT<ngày>.<thứ tự trong ngày> (ví dụ BT2.2 là bài thứ hai của Ngày 2); BTCK là bài tình huống cuối khóa, làm cá nhân, nộp vào ngày kết thúc khóa học cùng bài kiểm tra cuối khóa. Tên tệp dùng dấu gạch thay dấu chấm (BT2.2 → `bt2-2.html`).

## Các tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang chính: Bước 1 nhập họ tên, đơn vị; Bước 2 chọn phiếu (xếp theo ngày, 2 bài/ngày); sao lưu bài làm; quy ước khi làm bài |
| `du-lieu.html` | Bộ dữ liệu dùng chung T2-12 (chỉ đọc, dùng cho BT1.1, BT2.1, BT3.1, BT3.2, BT4.1) |
| Ngày 1: `bt1-1.html`, `bt1-2.html` | Yêu cầu cung cấp dữ liệu; ba tình huống thường gặp |
| Ngày 2: `bt2-1.html`, `bt2-2.html` | Mô tả bộ dữ liệu; chuẩn hóa danh mục |
| Ngày 3: `bt3-1.html`, `bt3-2.html` | Chất lượng dữ liệu; phối hợp trước khi chia sẻ |
| Ngày 4: `bt4-1.html`, `bt4-2.html` | Chia sẻ, công bố, dùng AI; chia sẻ an toàn |
| `btck.html` | BTCK - bài cuối khóa (cá nhân): 5 bước điền trực tiếp trên trang, có ví dụ, tiêu chí chấm và bảng tự kiểm |
| `.gitlab-ci.yml` | Cấu hình đăng trang trên GitLab Pages (GitHub không cần tệp này) |

## Đăng lên mạng

**GitHub Pages:** tạo repository (Public) → Add file → Upload files, tải tất cả tệp trên → Settings → Pages → Source: Deploy from a branch, chọn `main` / `(root)` → Save. Sau 1-2 phút, link có dạng `https://<tài-khoản>.github.io/<repository>/`.

**GitLab Pages:** tạo project → tải tất cả tệp (kể cả `.gitlab-ci.yml`) vào thư mục gốc → chờ Build → Pipelines báo xong → xem link ở Deploy → Pages. Nếu project để Private, vào Settings → General → Visibility và cho phép mọi người (Everyone) xem Pages.

Đăng bản rút gọn ở một repository hoặc project riêng, tách khỏi bản đầy đủ. Có thể mở trực tiếp `index.html` trên máy mà không cần đăng lên mạng.

## Lưu ý

- **Tự lưu:** lưu sau khi ngừng gõ chưa đến nửa giây và lưu ngay khi đóng thẻ, chuyển trang hoặc khóa máy.
- **Tải bản lưu / Mở bản lưu:** một file `.json` gồm họ tên, đơn vị và mọi phiếu. Nên tải sau mỗi ngày học; khi đổi máy thì Mở bản lưu để làm tiếp.
- **Có thể mất bài làm khi:** dùng cửa sổ ẩn danh, đổi máy hoặc trình duyệt, xóa dữ liệu trang web, mở bằng địa chỉ khác, Safari không mở lại trong khoảng 7 ngày.
- **Nộp bài:** bài làm không tự gửi về giảng viên. Học viên bấm In / Lưu PDF và nộp bản PDF.
- **Đáp án:** phiếu không có đáp án, hướng dẫn chấm.
- **Bản rút gọn và bản đầy đủ:** hai bản lưu bài làm riêng (mã bài khác nhau), bản lưu của bản này không mở được ở bản kia. Không cập nhật trang giữa khóa.
