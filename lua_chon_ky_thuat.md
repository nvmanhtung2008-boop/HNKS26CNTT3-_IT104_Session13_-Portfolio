# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Dùng Flexbox (display: flex; flex-wrap: wrap; gap: 24px) cho .project-list. Đặt .project-card mặc định flex: 1 1 100% (1 thẻ), từ 768px là flex: 1 1 calc(50% - 24px) (2 thẻ), từ 1024px là flex: 1 1 calc(25% - 24px) (4 thẻ).
Lý do: Trừ sẵn 24px giúp chừa chỗ cho gap để thẻ không rớt dòng, còn hệ số giãn 1 giúp các thẻ tự kéo bằng nhau kín hàng. Cách khác là ghi 50% (ở 768px cộng thêm gap sẽ tràn khung và rớt thành 1 thẻ) hoặc đặt cứng theo px như 250px (không vừa 4 thẻ ở 1024px). Kiểm tra: thẻ rộng 358px (ở 390px), 340px (ở 768px), 222px (ở 1024px), 254px (ở 1280px).   
## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Viết CSS gốc cho điện thoại (390px), sau đó thêm @media (min-width: 768px) (lên 2 thẻ dự án, 3 thẻ kỹ năng, đầu và chân trang nằm ngang) và @media (min-width: 1024px) (lên 4 thẻ dự án, 6 thẻ kỹ năng, hành trình 3 cột, liên hệ tỷ lệ 1 : 2).   
Lý do: Giao diện điện thoại đơn giản nhất nên viết trước sẽ ít phải sửa lại code, gọn hơn cách viết cho máy tính trước rồi thu nhỏ (max-width). Đặt ở 768px và 1024px vì đây là lúc đủ chỗ để chia thêm cột, không đặt theo tên dòng máy. Kiểm tra: ở 390px đầu trang xếp dọc; đúng 768px chuyển sang nằm ngang và chia 2 cột dự án; từ 1024px chia đủ 4 cột dự án.   
## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: Đặt .container có max-width: 1152px; margin: 0 auto; cùng đệm ngang 16px (32px từ 768px). Bật box-sizing: border-box, cho ảnh max-width: 100% và thêm min-width: 0 cho thẻ con Flexbox.   
Lý do: max-width giúp khung tự co trên màn hình nhỏ (không bị tràn như khi đặt width cố định), còn margin: 0 auto tự căn giữa trên màn hình lớn. Cho ảnh tự co xử lý đúng gốc lỗi tràn ngang, tốt hơn overflow-x: hidden dễ làm cắt mất nội dung. Kiểm tra từ 320px đến 1400px không có cuộn ngang; vùng nội dung rộng 288px (ở 320px), 358px (ở 390px), 704px (ở 768px), 960px (ở 1024px), và 1088px (ở 1280px và 1400px).   
