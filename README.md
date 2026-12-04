# HapiD 💗

Website chúc mừng sinh nhật: một file `index.html` duy nhất (HTML + CSS + JS thuần), có 7 màn hình:

1. Đếm ngược → 2. Hộp quà → 3. Mở đầu → 4. Bức thư → 5. Video → 6. Bộ sưu tập ảnh → 7. Lời kết

## Cấu trúc

```
index.html        ← toàn bộ trang
imgs/1.jpg …      ← ảnh (polaroid + bộ sưu tập)
music/bgm.mp3     ← nhạc nền (tự thêm)
video/memory.mp4  ← video màn 6 (tự thêm)
```

## Tuỳ chỉnh

Mọi nội dung nằm trong object `CONFIG` ở đầu thẻ `<script>` trong `index.html`:

| Khoá | Ý nghĩa |
|---|---|
| `TARGET_DATE` | Ngày giờ sinh nhật, dạng `"2026-12-09T00:00:00"` (giờ máy người xem) |
| `PHOTOS` | Danh sách ảnh, mỗi ảnh dạng `{ src: "imgs/1.jpg", note: "lời nhắn" }`. `note` hiện ra khi mở ảnh ở màn 6 (để `""` nếu không cần). 6 ảnh đầu cũng dùng cho màn 3. Bộ sưu tập hiện đúng số ảnh trong danh sách, mỗi ảnh một lần |
| `LETTER_TITLE`, `LETTER`, `LETTER_SIGN` | Dòng đầu, các đoạn thư, dòng kết |
| `VIDEO_SRC`, `VIDEO_POSTER` | Video màn 6 và ảnh bìa (không bắt buộc) |
| `MUSIC_SRC`, `MUSIC_VOLUME`, `MUSIC_DUCK_VOLUME` | Nhạc nền, âm lượng thường và khi xem video |
| `FINAL_PHRASES`, `FINAL_MESSAGE`, `SIGNATURE` | Nội dung màn cuối |
| `HER_NAME`, `FROM_NAME` | Tên người nhận / người gửi. Trong các đoạn chữ, `{HER}` và `{FROM}` được thay bằng hai tên này |

## Xem thử

- `index.html?test=1`: bỏ qua đếm ngược, vào thẳng hộp quà
- `index.html?screen=6`: mở thẳng màn số 6 (1–7)

Nếu đã qua ngày `TARGET_DATE`, trang tự bắt đầu từ hộp quà.

## Đăng lên GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
Link sẽ có dạng `https://<username>.github.io/HapiD/`.

> Mẹo: ảnh nên nén còn khoảng 300–500 KB, video nên nhỏ hơn ~50 MB (giới hạn file của GitHub là 100 MB) để tải nhanh trên điện thoại.
