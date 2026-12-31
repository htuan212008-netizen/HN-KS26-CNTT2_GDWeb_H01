# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Hồ Anh Tuấn
- **Lớp:** CNTT2
- **Link repository:** https://github.com/htuan212008-netizen/HN-KS26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
```
https://chatgpt.com/share/e/6b35c2ab-0410-83ee-8761-08ea909d5c33
https://chatgpt.com/share/e/6b35c347-668c-83ee-80a7-8685b7e12e5b
https://chatgpt.com/share/e/6b35c471-21e4-83ee-8b22-84f16d8bf658
```

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` | Ở mọi bề rộng, ảnh có thể bị méo do chiều cao cố định. | Đổi thành `height: auto;`. |
| 2 | Dòng 7–9: `.hero` thiếu `display: flex;` | Từ 768px trở lên, ảnh và nội dung không nằm cùng hàng nếu chưa khai báo Flexbox. | Thêm `display: flex;` vào `.hero`. |
| 3 | Dòng 15–19: Media Query 1024px đặt trước Media Query 768px. | Từ 1024px trở lên, mỗi hàng chỉ có 2 thẻ thay vì 3 do `flex-basis: 48%` ghi đè `33.33%`. | Chuyển Media Query 1024px xuống sau Media Query 768px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | Chưa đo | Chưa kiểm tra |
| 768px | 2 | Chưa đo | Chưa kiểm tra |
| 1280px | 2 | Chưa đo | Chưa kiểm tra |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở màn hình 1280px, trang chỉ hiển thị 2 thẻ trên mỗi hàng thay vì 3 thẻ theo yêu cầu. Nguyên nhân là CSS chưa có media query dành cho màn hình lớn để chuyển bố cục sang 3 cột.
