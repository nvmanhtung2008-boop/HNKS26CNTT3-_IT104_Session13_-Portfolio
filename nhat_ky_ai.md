# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `section.contact`, `div.contact-layout` (`flex: 1` cho `.contact-info`, `flex: 2` cho `.contact-form`, `gap: 48px` từ `1024px`) | Giữ | Xếp dọc gọn trên điện thoại/máy tính bảng, tách đúng tỷ lệ `1 : 2` trên máy tính giống bản vẽ | `390 px`: xếp dọc, rộng `358 px`; `1280 px`: `.contact-info` rộng `332,7 px`, `.contact-form` rộng `707,3 px` (khớp đúng số đo trong `thiet_ke.md`) |
| `.form-field input`, `.form-field textarea` (`width: 100%`, `padding: 10px 12px`, `border: 1px solid #7d8c88`, `height: 160px`) | Giữ | Đúng màu viền tương phản `3,51 : 1` và vượt vùng chạm tối thiểu `44 px` | `390 px`: ô nhập rộng `316 px`, cao `47,6 px`; vùng văn bản rộng `316 px`, cao `160 px` |
| `<form class="contact-form" action="#" method="post">` và nội dung mẫu trong khối Liên hệ, Chân trang | Sửa | Trang tĩnh không có máy chủ xử lý `POST` nên cần bỏ `method="post"` (chỉ giữ `action="#"`), đồng thời thay thông tin mẫu (`Tạ Ngọc Diệp`, `ngocdiep@example.com`, `example.com/ngocdiep`) bằng thông tin của mình | `390 px`: nút "Gửi lời nhắn" cao `49,6 px`; mục 9 của `thiet_ke.md` yêu cầu thay tên, thư điện tử, trang mã nguồn mẫu bằng nội dung riêng |
| `footer.site-footer`, `.footer-inner`, `.footer-link` (`padding: 10px 0`, màu `#f4a259` trên `#1d2b2a`) | Giữ | Xếp dọc trên điện thoại, ngang sát hai mép từ `768px`, đảm bảo vùng chạm và tương phản chữ `7,10 : 1` | `390 px`: `.footer-link` cao `45,6 px` (đạt từ `44 px`); `768 px` và `1280 px`: bản quyền sát trái, "Lên đầu trang" sát phải |
| `html { scroll-behavior: smooth; }` (thêm cho liên kết `#dau-trang` ở chân trang) | Loại bỏ | Không có trong bản bàn giao `thiet_ke.md`; tự thêm cuộn mượt có thể gây khó chịu cho người dùng bật chế độ giảm chuyển động | Đối chiếu `thiet_ke.md` mục 5–8 không yêu cầu thuộc tính này; khi bỏ đi, nhấn `#dau-trang` vẫn nhảy đúng lên đầu trang ở `390 px` và `1280 px` |
| `section.journey#hanh-trinh`, `ol.journey-list`, `li.journey-item` (`border-left: 4px solid #0b6e65`, `flex-direction: row` từ `1024px`) | Giữ | Đặt đúng giữa Dự án và Liên hệ, xếp dọc ở khung nhỏ và chia đều 3 cột ngang trên máy tính giống ảnh nâng cao | `390 px`: 1 cột rộng `358 px`; `1024 px`: 3 cột, mỗi thẻ `309,3 px`; `1280 px`: 3 cột, mỗi thẻ `352 px` |
| `article.project-card` (`display: flex; flex-direction: column;`) kết hợp `.project-link` (`margin-top: auto;`) | Giữ | Đẩy nút "Xem dự án" sát đáy thẻ để thẳng hàng ngang nhau dù tên dự án xuống hai dòng | `1024 px`: 4 thẻ rộng `222 px`; `1280 px`: 4 thẻ rộng `254 px`; nút "Xem dự án" cao `45,6 px` và thẳng hàng đáy |

## Câu lệnh đã gửi AI

1. `Hiện tại file index.html và css đang bị bỏ trống, hãy làm sao cho ra kết quả giống thiet-ke-nang-cao-390.png là gốc và dùng @media để tạo ra thiet-ke-nang-cao-1280 và 768, mọi yêu cầu đã có trong thiet_ke.md`


