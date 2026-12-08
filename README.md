# HapiD 💗

Website chúc mừng sinh nhật: một file `index.html` duy nhất (HTML + CSS + JS thuần), có 9 màn hình:

1. Đếm ngược → 2. Hộp quà → 3. Mở đầu → 4. Bức thư → 5. Video → 6. Bộ sưu tập ảnh → 7. Vòng quay quà → 9. Photobooth → 8. Lời kết

(Màn Photobooth mang số 9 để không phải đánh số lại các màn cũ, nhưng nằm giữa vòng quay và lời kết.)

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
| `VIDEO_SRC`, `VIDEO_POSTER` | Video màn 5 và ảnh bìa (không bắt buộc). Khi video phát, nhạc nền tắt hẳn để nghe tiếng video; rời màn video thì nhạc bật lại |
| `VIDEO_CREDIT`, `VIDEO_AUTONEXT` | Dòng tên dưới tiêu đề màn video; `true` = xem hết video thì tự sang màn kỷ niệm |
| `MUSIC_SRC`, `MUSIC_VOLUME`, `MUSIC_DUCK_VOLUME` | Nhạc nền, âm lượng thường và khi xem video (`0` = tắt hẳn) |
| `MUSIC_SYNTH` | `true` = khi chưa có file nhạc, trang tự chơi "Happy Birthday" kiểu hộp nhạc bằng trình duyệt. Thêm `music/bgm.mp3` thì dùng file đó |
| `FINAL_PHRASES`, `FINAL_MESSAGE`, `SIGNATURE` | Nội dung màn cuối |
| `WHEEL_PRIZES` | Các ô của vòng quay, xếp theo chiều kim đồng hồ từ đỉnh: `{ icon, label, title, chance, vouchers }`. `label` in trên vòng (`\n` để xuống dòng), `chance` là tỉ lệ vào ô (%, tổng nên bằng 100). `vouchers` là danh sách `{ icon, name, text, chance }`: vào ô sẽ quay tiếp để chọn 1 voucher theo tỉ lệ trong ô; ô trúng được nhiều lần nhưng mỗi voucher chỉ 1 lần. `jackpot: true` = ô vàng độc đắc (1 quà, dùng `text`), `miss: true` = ô "may mắn lần sau" |
| `WHEEL_SPINS` | Số lượt quay ban đầu (mặc định 3) |
| `WHEEL_MAX_WINS` | Tối đa bao nhiêu phần quà cho cả vòng quay. Nhận đủ thì vòng quay khoá lại |
| `WHEEL_GUARANTEE` | `true` = chắc chắn trúng ít nhất 1 quà thật trong các lượt ban đầu |
| `WHEEL_SIZE_BY_CHANCE` | `true` = ô tỉ lệ cao trông to hơn; `false` = các ô bằng nhau |
| `WHEEL_RESULTS` | (Tuỳ chọn) định sẵn kết quả từng lượt theo số thứ tự ô, đếm từ 0. Vd `[3]` → lượt đầu chắc chắn trúng ô số 3 |
| `MISSIONS` | Nhiệm vụ kiếm thêm lượt: `voice` (hét thật to câu `phrase` đủ `times` lần vào micro, `loud` = ngưỡng âm lượng dBFS), `photos` (xem hết ảnh), `video` (xem hết video), `quiz` (trả lời câu hỏi), `code` (nhập mã bí mật), `tap` (chạm trái tim), `heart` (tìm trái tim ẩn). `reward` = số lượt thưởng |
| `PHOTOBOOTH` | Màn chụp ảnh: chụp 8 kiểu bằng camera trước (hoặc chọn ảnh có sẵn), in ra 1 tờ gồm 2 dải: dải 1 là kiểu 1–4, dải 2 là kiểu 5–8 (mới có 4 kiểu thì bấm “In luôn”, dải 2 lặp lại dải 1). Đây là giá trị **mặc định**, người xem tự đổi được ngay trên trang (trang nhớ lựa chọn): `FILTER` (`warm`, `cool`, `rose`, `pola`, `cine`, `retro`, `bw`), `SCENE` (phông sau lưng người chụp, AI tách người ngay trên máy: `none`, `blur`, `starteal` (sao vàng xanh ngọc), `starnavy` (sao vàng đêm xanh), `starpink` (sao trắng hồng), `goldsky` (navy sao nhũ), `olive` (xanh rêu vintage), `plaster` (hồng sơn dầu), `lily` (hoa ly hồng), `browndots` (chấm bi nâu), `studio`, `pastel`, `cloud`, `bday`, `bokeh`, `sakura`, `sunset`, `galaxy`, `y2k`, `curtain`, `aurora`, `hearts`; trên trang còn chọn được ảnh riêng làm phông), `FRAME` (`film`, `classic`, `polaroid`, `minimal`), `BACKGROUND` (19 nền: màu trơn, chuyển màu, trời sao, chấm bi, caro, trái tim, sọc), `FONT` (7 phông), `TONE` (màu chữ, `auto` = tự theo nền), `CAPTION` / `SUBCAPTION` (chữ dưới dải), `DATE_STAMP` (ngày màu cam trên ảnh), `COUNTDOWN` (giây đếm trước mỗi kiểu, mặc định 10), `MODE` (`auto` chụp liền, `manual` bấm từng kiểu), `POSES` (gợi ý tạo dáng) |
| `HER_NAME`, `FROM_NAME` | Tên người nhận / người gửi. Trong các đoạn chữ, `{HER}` và `{FROM}` được thay bằng hai tên này |

## Xem thử

- `index.html?test=1`: bỏ qua đếm ngược, vào thẳng hộp quà
- `index.html?cd=15`: giả lập còn 15 giây để xem 10 giây đếm ngược cuối + màn pháo hoa
- `index.html?intro=0`: bỏ qua màn chào "Chạm để mở" (lưu ý: khi đó nhạc chỉ bật sau lần chạm đầu tiên)
- `index.html?screen=7`: mở thẳng màn số 7 (1–8)
- `index.html?screen=9`: mở thẳng Photobooth (camera chỉ chạy khi mở bằng link `https` hoặc `localhost`, không chạy khi mở file trực tiếp)
- `index.html?screen=7&reset=1`: xoá lượt quay, quà đã trúng và nhiệm vụ đã lưu trên máy (để thử lại từ đầu)

Lượt quay và quà đã trúng được lưu trên trình duyệt của người xem, tải lại trang vẫn giữ nguyên.

Nếu đã qua ngày `TARGET_DATE`: lần mở đầu tiên trang bắn pháo hoa chúc mừng rồi tự mở hộp quà; những lần mở sau vào thẳng hộp quà (thử bằng `?cd=-5` và `?cd=-5&seen=1`).

## Đăng lên GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
Link sẽ có dạng `https://<username>.github.io/HapiD/`.

> Mẹo: ảnh nên nén còn khoảng 300–500 KB, video nên nhỏ hơn ~50 MB (giới hạn file của GitHub là 100 MB) để tải nhanh trên điện thoại.
