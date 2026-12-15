# Thiệp cưới Tuấn Minh & Thu Thủy: đưa lên mạng và tự sửa thiệp

## Các tệp trong thư mục

| Tệp | Dùng để |
|---|---|
| `index.html` | Bản xem thử: bấm đúp để mở bằng trình duyệt. Thông tin mặc định, chưa có ảnh, lời chúc chỉ lưu trên máy đang mở. |
| `worker.js` | Bản thật, chạy trên Cloudflare Workers (miễn phí). Mở trực tiếp chỉ thấy code. |
| `invite-links.html` | Trang tạo link mời cho từng người (bản thật có sẵn ở `tenmien.com/invite-links`). |
| `GUIDE.md` | Hướng dẫn này. |

`worker.js` làm mọi việc của thiệp:

- **`tenmien.com`**: thiệp cho khách xem.
- **`tenmien.com/edit-3ugwde`**: trang sửa thiệp ẩn, có mật khẩu. Ở đây bạn sửa tên, ngày, giờ, địa chỉ, link chỉ đường, các năm, đổi ảnh và xoá lời chúc không hợp. Bấm Lưu là khách mở lại link thấy ngay, không cần đụng code.
- **`tenmien.com/invite-links`**: tạo link mời riêng cho từng khách.
- Lưu ảnh, thông tin và lời chúc của khách trong kho dữ liệu KV của Cloudflare.

Không ai tìm được trang sửa nếu không biết đường dẫn, và có đường dẫn rồi vẫn phải có mật khẩu. Đừng gửi đường dẫn này cho khách.

## Thiệp tự đổi theo ngày cưới

- **Trước ngày cưới**: thiệp mời, có đếm ngược số ngày.
- **Đúng ngày cưới**: hiện nhãn "Đám cưới đang diễn ra".
- **Sau ngày cưới**: thành lời cảm ơn, ẩn lịch trình, hiện phần "Những khoảnh khắc hôm ấy" với 6 ảnh cưới.

Muốn xem thử từng giai đoạn: thêm `?mode=before`, `?mode=today` hoặc `?mode=after` vào cuối link.

## Link mời cho từng người

1. Mở `tenmien.com/invite-links`.
2. Dán danh sách khách, mỗi dòng một người. Muốn gửi kèm lời nhắn riêng thì viết sau dấu `|`, ví dụ `Bạn Tuấn | Nhớ đến sớm phụ tụi mình nha!`, hoặc gõ vào ô lời nhắn của người đó.
3. Bấm **Tạo link**, rồi **Chép lời mời** để dán vào Zalo hay Messenger. Có thể tải cả danh sách ra file Excel.

Tên khách hiện ngay dưới "Trân trọng kính mời". Ai có lời nhắn riêng sẽ thấy thêm một tấm thư nhỏ chỉ dành cho họ. Lời nhắn nằm trong link (đã mã hoá nhưng không phải mật khẩu), nên đừng viết điều gì quá riêng tư.

---

## Bước 1. Tạo Worker và dán code (khoảng 5 phút)

1. Đăng ký hoặc đăng nhập ở **dash.cloudflare.com**.
2. Chọn **Workers & Pages**, rồi **Create**, rồi **Create Worker**. Đặt tên, ví dụ `wedding`, và bấm **Deploy**.
3. Bấm **Edit code**. Xoá hết code mẫu, dán toàn bộ nội dung `worker.js` vào, rồi bấm **Deploy**.

## Bước 2. Tạo kho lưu thông tin (KV)

1. Ở menu trái chọn **Storage & Databases**, rồi **KV**, rồi **Create**. Đặt tên `wedding` và tạo.
2. Quay lại Worker, chọn **Settings**, rồi **Bindings**, rồi **Add**, rồi **KV namespace**.
   - Variable name: **`THIEP`** (viết hoa, đúng chính tả)
   - KV namespace: chọn `wedding`
3. Bấm **Deploy** hoặc **Save**.

## Bước 3. Đặt mật khẩu trang sửa

1. Vào Worker, chọn **Settings**, rồi **Variables and Secrets**, rồi **Add**.
2. Type chọn **Secret**. Name: **`MAT_KHAU`**. Value: mật khẩu bạn muốn, nên dài và khó đoán.
3. Bấm **Deploy**.

Muốn đổi đường dẫn trang sửa cho riêng mình: thêm một biến thường (Text) tên `QUAN_TRI`, giá trị ví dụ `/edit-cua-minh`.

## Bước 4. Gắn tên miền

- **Mua tên miền tại Cloudflare** (mục Domain Registration, rồi Register Domains):
  1. Mua xong, vào Worker, chọn **Settings**, rồi **Domains & Routes**, rồi **Add**, rồi **Custom domain**.
  2. Gõ tên miền (ví dụ `minhvathuy.com`). Cloudflare tự cấu hình, thường xong trong vài phút.
- **Mua ở nơi khác** (Mắt Bão, PA Vietnam, Namecheap…):
  1. Thêm tên miền vào Cloudflare (Add a domain, gói Free).
  2. Đổi nameserver ở nơi mua sang hai nameserver Cloudflare đưa cho bạn.
  3. Khi tên miền hiện Active, làm tiếp như trên.

Chưa có tên miền vẫn dùng được ngay địa chỉ `wedding.<tên-tài-khoản>.workers.dev`.

## Bước 5. Điền thông tin và ảnh

1. Mở `tenmien.com/edit-3ugwde` và nhập mật khẩu.
2. Điền giờ lễ, địa chỉ, link Google Maps và các năm, rồi bấm **Lưu** (hoặc Ctrl/Cmd + S).
3. Ở mục Ảnh, bấm **Chọn ảnh** cho từng ô. Ảnh được thu nhỏ ngay trên máy rồi tự lưu, nên chụp từ điện thoại tải lên thẳng cũng được.
   - **Ảnh nền**: ảnh đẹp nhất. Nó nằm dưới cả thiệp, lộ qua các khe hở, qua số ngày và cảnh "Hai nửa".
   - **Chú rể, Cô dâu**: hai ảnh trong hai khung tròn ở phần hai họ.
   - **Lần đầu gặp, Ngỏ lời, Về chung nhà**: ba ảnh cho phần Chuyện chúng mình.
   - **Ảnh cưới 1 đến 6**: chỉ hiện sau ngày cưới, ở phần "Những khoảnh khắc hôm ấy". Cưới xong tải lên là khách mở lại link thấy ngay.
   - **Ảnh hiện khi gửi link**: ảnh ngang, hiện khi gửi link qua Zalo hay Messenger. Không chọn thì dùng ảnh nền.
4. Mục **Lời chúc của khách**: xem và xoá lời chúc không hợp.
5. Bấm **Xem thiệp** để kiểm tra.

## Lưu ý

- Thiệp đặt chế độ không cho Google lập chỉ mục, vì có tên bố mẹ và địa chỉ nhà. Người có link vẫn mở bình thường.
- Gói miễn phí của Cloudflare cho 100.000 lượt mở mỗi ngày, quá đủ cho một đám cưới.
- Ảnh xem trước trên Zalo hay Facebook có thể bị lưu bản cũ vài ngày sau khi đổi. Muốn làm mới trên Facebook: vào developers.facebook.com/tools/debug, dán link và bấm **Scrape Again**.
- Hình người đánh cầu lấy từ Vecteezy.com, bản miễn phí yêu cầu ghi nguồn. Thiệp hiện không ghi nguồn, nên nếu chưa có gói Pro thì cân nhắc mua để dùng đúng giấy phép.
- Mặt trống đồng và 16 chim Lạc ở màn đầu lấy từ bản vẽ "Trống đồng Đông Sơn.svg" của Tom Mai trên Wikimedia Commons (commons.wikimedia.org/wiki/File:Trống_đồng_Đông_Sơn.svg), thuộc phạm vi công cộng (Public domain), dùng tự do không cần ghi nguồn.
