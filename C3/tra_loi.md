# Bài C3: So với bản lưu trước khi commit bước 1

## 1. Kết quả lệnh so trước khi sửa

Lệnh chạy trong `todo-c3`:

```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```

Kết quả:

```diff
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

(Khác dấu gạch nối giữa `thứ Bảy` và `thứ Hai`: bản lưu dùng dấu gạch nối dài `–` (en-dash, U+2013), còn bản của agent đổi thành dấu gạch ngang `-` (hyphen, U+002D).)

## 2. Dòng đã sửa trong `src/report.js`

Dòng 24 của `src/report.js`:

- Trước khi sửa:
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';
  ```
- Sau khi sửa:
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
  ```

Giữ nguyên phần dùng chung (`line` và `SOON_TITLE`) mà agent đã gom cho cả `weeklyReport` và `personalReport`.

## 3. Kết quả lệnh so sau khi sửa và kiểm tra thêm

- Lệnh so báo cáo chung:
  ```bash
  node src/app.js 2026-12-11 | diff ban_luu.txt -
  ```
  Kết quả: **không in gì** (khớp hoàn toàn với `ban_luu.txt`).

- Báo cáo riêng của Bình (`node src/app.js 2026-12-11 Bình`):
  ```text
  Báo cáo tuần của Bình đến 11/12/2026
  Quá hạn: 0
  Sắp đến hạn (thứ Bảy – thứ Hai):
  - Chuẩn bị demo · Bình · 14/12
  ```
  Tiêu đề `Sắp đến hạn (thứ Bảy – thứ Hai):` hiển thị đúng dấu `–` như trước khi giao việc.

- `npm test`: 4/4 test qua.
- Commit mới nhất: `Bước 1: gom dòng việc và tiêu đề Sắp đến hạn dùng chung` (chỉ thay đổi `src/report.js`, không sửa và không commit `ban_luu.txt`).
