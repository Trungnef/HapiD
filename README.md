# HapiD 💗

Website chúc mừng sinh nhật: một file `index.html` duy nhất (HTML + CSS + JS thuần), có 11 màn hình:

1. Đếm ngược → 2. Hộp quà → 10. Thổi nến & điều ước → 3. Mở đầu → 4. Bức thư → 11. Mình đã bên nhau → 5. Video → 6. Bộ sưu tập ảnh → 7. Vòng quay quà → 9. Photobooth → 8. Câu hỏi “Em có muốn…” + Lời kết

(Các màn mới mang số 9, 10, 11 để không phải đánh số lại các màn cũ; thứ tự xem là như trên.)

Ngoài ra, góc dưới bên trái luôn có 2 nút (hiện từ màn hộp quà trở đi):

- 🗺️ **Truy tìm kho báu**: săn 9 trái tim ẩn (mảnh bản đồ 1) + ghép ảnh 9 mảnh (mảnh bản đồ 2) → ghép bản đồ → 4 câu đố → 4 mảnh giấy giấu trong nhà → nhập mật mã → lộ chỗ giấu quà. Trên bản đồ có một lộ trình từ “Nhà mình” đi qua 4 chặng (đúng thứ tự 4 câu đố) tới dấu X đỏ: trả lời đúng câu nào, đoạn đường tới chặng đó sáng lên và ghim trái tim trượt tới đó; nhập đúng mật mã thì đoạn cuối tới dấu X sáng lên.
- 🎟️ **Ví voucher** (hiện khi đã trúng quà): gom các voucher quay được. Bấm “Dùng voucher” → nút đổi thành “📩 Mở Messenger gửi anh” (một đường link thật, điện thoại sẽ mở thẳng app Messenger với tin nhắn soạn sẵn; tin nhắn cũng được copy sẵn để dán), rồi voucher được đóng dấu “Đã dùng”. Lưu ý: khung xem trước trong VS Code không mở được tab mới, hãy thử trên điện thoại hoặc Chrome.

### Các màn mới

- **10 · Thổi nến**: bánh kem 3D 2 tầng xoay 360° (tự xoay chậm, kéo ngang để xoay, thả tay quay theo đà) với 9 ngọn nến. Bấm “Thổi nến” rồi thổi vào micro: trang tự đo tiếng ồn phòng, thổi nhẹ cũng được (ngưỡng tự hạ dần nếu em thổi gần tới), có vạch vàng trên thanh đo để biết cần thổi mạnh cỡ nào; nến nghiêng theo hơi thổi, tắt dần từng cây, khói bay lên, tắt hết thì bắn pháo giấy. Micro không nhận thì bấm giữ nút “💨 Giữ để thổi” (có tiếng gió, lửa nghiêng, nến tắt dần), hoặc chạm vào từng ngọn nến. Sau đó em viết điều ước lên tờ thư: chữ hiện lên như mực vàng, thư gấp vào phong bì, đóng dấu sáp đỏ, rồi điều ước bay lên trời thành một vì sao. Đây là điều ước cho chính năm nay (mỗi năm sinh nhật viết một điều ước mới); vào lại trong năm sẽ thấy phong bì đã niêm phong.
- **7 · Ô độc đắc**: trúng ô 👑 sẽ có màn chúc mừng riêng: nền vàng rực, tia sáng xoay, vương miện rơi xuống, chữ “ĐỘC ĐẮC” ánh kim, mưa đồng xu vàng, pháo hoa vàng, kèn chiến thắng, rồi mới lật thẻ quà vàng có quầng sáng xoay.
- **11 · Mình đã bên nhau**: đồng hồ lật chạy từng giây kể từ `TOGETHER.SINCE`, mưa rơi đọng trên chiếc ô, gợn sóng mặt hồ, kèm số ngày, mốc tròn trăm ngày và ngày kỷ niệm sắp tới.
- **8 · Câu hỏi cuối**: “Em có muốn…?” Nút “Không” chạy trốn mỗi khi em định bấm, nút “Có” to dần. Bấm “Có” thì bắn pháo hoa rồi mới tới lời kết.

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
| `FINAL_QUESTION`, `FINAL_YES_REPLY` | Câu hỏi ở màn cuối và câu đáp khi em bấm “Có” |
| `CAKE` | `CANDLES` (số nến, mặc định 9), `TEXT` (chữ trên bánh, vd `"{HER}"`: hiện bảng tên mạ vàng cắm trên đỉnh + chữ kem trên thân; để trống `""` = bánh không có chữ, mặc định đang để trống) |
| `TOGETHER` | `SINCE` (ngày giờ bắt đầu, vd `"2026-04-24T01:33:00"`), `PLACE` (nơi bắt đầu), `NOTE` (mô tả ngắn) |
| `MESSENGER`, `FACEBOOK`, `VOUCHER_MESSAGE` | Link Messenger (`https://m.me/<tên>`), link Facebook dự phòng, mẫu tin nhắn khi dùng voucher (`{VOUCHER}` = tên voucher) |
| `TREASURE` | Truy tìm kho báu: `PUZZLE_PHOTO` (ảnh ghép), `PHOTO_HEART` (trái tim “sau tấm ảnh” nằm ở ảnh số mấy, đếm từ 0), `PIECE1` / `PIECE2` (lời nhắn trên 2 mảnh bản đồ), `CODE` (mật mã), `FINAL` (gợi ý chỗ giấu quà), `FOUND_MESSAGE` (tin nhắn “em tìm thấy rồi”), `QUIZ` (4 câu đố `{ q, options, answer, icon, hint }`, `answer` là số thứ tự đáp án đúng đếm từ 0, `hint` là gợi ý chỗ giấu mảnh giấy) |

## Chuẩn bị kho báu (cho anh)

Mật mã mặc định là `0912`. Viết mỗi số lên 1 mảnh giấy (ghi rõ “số 1”, “số 2”… để em biết thứ tự) rồi giấu:

| Câu đố | Mảnh giấy | Chỗ giấu |
|---|---|---|
| 1 · Số điện thoại của anh | số 1: **0** | dưới gối |
| 2 · Cơn mưa tình yêu bắt đầu ở đâu | số 2: **9** | sau tivi |
| 3 · Sinh nhật của anh | số 3: **1** | ở tủ lạnh |
| 4 · Anh có đẹp trai không | số 4: **2** | trong robot hút bụi |

Nhập đúng mật mã sẽ hiện gợi ý cuối: quà nằm *dưới cái mà mình mua mà chưa dùng tới, phải để trưng*.

9 trái tim ẩn nằm ở: góc màn hộp quà, đĩa bánh kem, màn mở đầu, cuối bức thư, ngay dưới chiếc ô (màn mình đã bên nhau), góc video, sau tấm ảnh thứ 6 khi mở to, chân vòng quay, chữ ♥ trên biển hiệu photobooth. Trong bảng kho báu có nút gợi ý dẫn tới màn còn trái tim chưa tìm.

## Xem thử

- `index.html?test=1`: bỏ qua đếm ngược, vào thẳng hộp quà
- `index.html?cd=15`: giả lập còn 15 giây để xem 10 giây đếm ngược cuối + màn pháo hoa
- `index.html?intro=0`: bỏ qua màn chào "Chạm để mở" (lưu ý: khi đó nhạc chỉ bật sau lần chạm đầu tiên)
- `index.html?screen=7`: mở thẳng màn số 7 (1–11)
- `index.html?screen=9`: mở thẳng Photobooth (camera chỉ chạy khi mở bằng link `https` hoặc `localhost`, không chạy khi mở file trực tiếp)
- `index.html?screen=10`: mở thẳng màn thổi nến (micro cũng chỉ chạy trên `https` / `localhost`)
- `index.html?screen=11`: mở thẳng màn “Mình đã bên nhau”
- `index.html?screen=7&reset=1`: xoá lượt quay, quà đã trúng, nhiệm vụ, ví voucher, điều ước và tiến độ kho báu đã lưu trên máy (để thử lại từ đầu)

Lượt quay, quà đã trúng, voucher đã dùng, điều ước và tiến độ kho báu được lưu trên trình duyệt của người xem, tải lại trang vẫn giữ nguyên.

Nếu đã qua ngày `TARGET_DATE`: lần mở đầu tiên trang bắn pháo hoa chúc mừng rồi tự mở hộp quà; những lần mở sau vào thẳng hộp quà (thử bằng `?cd=-5` và `?cd=-5&seen=1`).

## Đăng lên GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
Link sẽ có dạng `https://<username>.github.io/HapiD/`.

> Mẹo: ảnh nên nén còn khoảng 300–500 KB, video nên nhỏ hơn ~50 MB (giới hạn file của GitHub là 100 MB) để tải nhanh trên điện thoại.
