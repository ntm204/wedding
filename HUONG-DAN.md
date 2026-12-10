# Thiệp cưới Tuấn Minh & Thu Thủy: đưa lên mạng và tự sửa thiệp

**Xem thử ngay:** bấm đúp `xem-thu.html` để mở bằng trình duyệt (Chrome, Safari…). Bản này dùng thông tin mặc định, chưa có ảnh và chưa sửa được. Lăn chuột hoặc vuốt để xem các phần.

Bản thật nằm trong tệp **`worker.js`**. Đây là code chạy trên máy chủ, mở trực tiếp sẽ chỉ thấy chữ. Tệp này chạy trên Cloudflare Workers (miễn phí) và làm ba việc:

- **`tenmien.com`**: thiệp cho khách xem.
- **`tenmien.com/sua-thiep-3ugwde`**: trang sửa thiệp ẩn, có mật khẩu. Ở đây bạn sửa tên, ngày, giờ, địa chỉ, link chỉ đường, các năm và đổi ảnh. Bấm Lưu là khách mở lại link thấy ngay, không cần đụng code.
- Lưu ảnh và thông tin trong kho dữ liệu KV của Cloudflare.

Không ai tìm được trang sửa nếu không biết đường dẫn, và có đường dẫn rồi vẫn phải có mật khẩu. Đừng gửi đường dẫn này cho khách.

---

## Bước 1. Tạo Worker và dán code (khoảng 5 phút)

1. Đăng ký hoặc đăng nhập ở **dash.cloudflare.com**.
2. Chọn **Workers & Pages**, rồi **Create**, rồi **Create Worker**. Đặt tên, ví dụ `thiep-cuoi`, và bấm **Deploy**.
3. Bấm **Edit code**. Xoá hết code mẫu, dán toàn bộ nội dung `worker.js` vào, rồi bấm **Deploy**.

## Bước 2. Tạo kho lưu thông tin (KV)

1. Ở menu trái chọn **Storage & Databases**, rồi **KV**, rồi **Create**. Đặt tên `thiep` và tạo.
2. Quay lại Worker `thiep-cuoi`, chọn **Settings**, rồi **Bindings**, rồi **Add**, rồi **KV namespace**.
   - Variable name: **`THIEP`** (viết hoa, đúng chính tả)
   - KV namespace: chọn `thiep`
3. Bấm **Deploy** hoặc **Save**.

## Bước 3. Đặt mật khẩu trang sửa

1. Vào Worker, chọn **Settings**, rồi **Variables and Secrets**, rồi **Add**.
2. Type chọn **Secret**. Name: **`MAT_KHAU`**. Value: mật khẩu bạn muốn, nên dài và khó đoán.
3. Bấm **Deploy**.

Muốn đổi đường dẫn trang sửa cho riêng mình: thêm một biến thường (Text) tên `QUAN_TRI`, giá trị ví dụ `/sua-thiep-cua-minh`.

## Bước 4. Gắn tên miền

- **Mua tên miền tại Cloudflare** (mục Domain Registration, rồi Register Domains):
  1. Mua xong, vào Worker, chọn **Settings**, rồi **Domains & Routes**, rồi **Add**, rồi **Custom domain**.
  2. Gõ tên miền (ví dụ `minhvathuy.com`). Cloudflare tự cấu hình, thường xong trong vài phút.
- **Mua ở nơi khác** (Mắt Bão, PA Vietnam, Namecheap…):
  1. Thêm tên miền vào Cloudflare (Add a domain, gói Free).
  2. Đổi nameserver ở nơi mua sang hai nameserver Cloudflare đưa cho bạn.
  3. Khi tên miền hiện Active, làm tiếp như trên.

Chưa có tên miền vẫn dùng được ngay địa chỉ `thiep-cuoi.<tên-tài-khoản>.workers.dev`.

## Bước 5. Điền thông tin và ảnh

1. Mở `tenmien.com/sua-thiep-3ugwde` và nhập mật khẩu.
2. Điền giờ lễ, địa chỉ, link Google Maps và các năm, rồi bấm **Lưu** (hoặc Ctrl/Cmd + S).
3. Ở mục Ảnh, bấm **Chọn ảnh** cho từng ô. Ảnh được thu nhỏ ngay trên máy rồi tự lưu, nên chụp từ điện thoại tải lên thẳng cũng được.
   - **Ảnh nền**: ảnh đẹp nhất. Nó nằm dưới cả thiệp, lộ qua các khe hở, qua số ngày và cảnh "Hai nửa".
   - **Lần đầu gặp, Ngỏ lời, Về chung nhà**: ba ảnh cho phần Chuyện chúng mình.
   - **Ảnh hiện khi gửi link**: ảnh ngang, hiện khi gửi link qua Zalo hay Messenger. Không chọn thì dùng ảnh nền. Không có ảnh nền thì dùng ảnh tên hai bạn có sẵn.
4. Bấm **Xem thiệp** để kiểm tra.

## Lưu ý

- Thiệp đặt chế độ không cho Google lập chỉ mục, vì có tên bố mẹ và địa chỉ nhà. Người có link vẫn mở bình thường.
- Gói miễn phí của Cloudflare cho 100.000 lượt mở mỗi ngày, quá đủ cho một đám cưới.
- Ảnh xem trước trên Zalo hay Facebook có thể bị lưu bản cũ vài ngày sau khi đổi. Muốn làm mới trên Facebook: vào developers.facebook.com/tools/debug, dán link và bấm **Scrape Again**.
