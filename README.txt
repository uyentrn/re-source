RE:SOURCE - CẤU TRÚC WEBSITE

Mỗi trang là một tệp .html riêng, chỉ chứa phần nội dung của trang đó:
  index.html               Trang chủ (Home)
  our-story.html           Câu chuyện dự án
  our-science.html         Khoa học của dự án (ECO-AEROGEL)
  join-the-campaign.html   Cùng tham gia chiến dịch
  eco-points.html          Điểm xanh (Eco-ID, quy đổi, bảng xếp hạng)
  green-store.html         Cửa hàng xanh (đổi quà bằng điểm)
  impact-tracker.html      Theo dõi tác động (số liệu, biểu đồ, hành trình mẻ nhựa)

Phần dùng chung nằm trong thư mục assets/:
  assets/style.css   Toàn bộ giao diện. Màu sắc nằm ở khối :root đầu tệp.
  assets/app.js      Thanh điều hướng, chân trang, đăng nhập thử nghiệm, tích điểm,
                     chuyển ngôn ngữ Việt/Anh.
  assets/img/        Các sơ đồ khoa học (bản tiếng Việt và tiếng Anh).
  assets/img/shop/   Hình minh họa 5 món quà. Muốn dùng ảnh thật, thay tệp cùng tên
                     (hoặc đổi đường dẫn src của thẻ <img> trong eco-points.html và
                     green-store.html).

Những chỗ hay cần sửa (đều trong assets/app.js):
  - Tên dự án: biến NAME.
  - Hai tài khoản thử nghiệm và điểm ban đầu: biến ACC.
  - Menu và chân trang: hai chuỗi TOP và BOTTOM ở đầu tệp.
  - Bản dịch tiếng Anh: đối tượng EN (khóa là câu tiếng Việt như trong trang).
  - Mã nhập điểm thử nghiệm: biến CODES. Bảng xếp hạng mẫu: biến LB.
  - Giá quà: PR và TIER (voucher). Quy đổi 1 kg PET = 10 điểm ghi trong eco-points.html.
  - Danh sách các trang đã làm: biến BUILT.

Thêm một trang mới: sao chép một tệp .html hiện có, đổi data-page, thay phần nội dung
trong <main>, thêm tên trang vào BUILT, rồi thêm liên kết của trang vào menu (TOP).
Cả 6 trang trên thanh điều hướng đều đã có. Các nút kiểu đăng ký thật, xóa tài khoản,
sửa hồ sơ... hiện thông báo "Tính năng chưa được hiện thực".

Mở thử: bấm đúp index.html là chạy được ngay (cần internet để tải phông chữ).
Đưa lên mạng: kéo thả cả thư mục lên Netlify, hoặc đẩy lên GitHub Pages.
