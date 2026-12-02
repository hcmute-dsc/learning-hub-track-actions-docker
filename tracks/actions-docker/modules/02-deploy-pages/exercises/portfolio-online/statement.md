Đưa portfolio của bạn lên GitHub Pages bằng workflow ở chương này, có job kiểm tra link chạy trước hai job build và deploy. Đánh dấu từng mục khi xong.

Xong thì gửi link trang Pages của bạn vào kênh Discord của track để mentor biết bạn đã xong phần này. Ngại gửi chỗ đông người thì nhắn riêng (DM) cho mentor **@TienNHM** trên Discord, cũng được tính như nhau.

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `configure-pages` báo `Not Found`: vào **Settings** → **Pages**, chọn **Source: GitHub Actions**.
- Trang trắng hoặc 404: phải có `index.html` ở đúng thư mục `path` của `upload-pages-artifact`.
- Mất CSS: link bắt đầu bằng `/` hoặc sai hoa thường tên file.

</details>
