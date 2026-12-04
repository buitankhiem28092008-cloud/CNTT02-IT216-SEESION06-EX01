# Thêm trạng thái Pressed cho nút bằng Variant và token màu
link figma:https://www.figma.com/design/0wKUlfpXIAZxDCLbj68m8U/IT103-BTVN---File-mau-S04-S08--Copy-?node-id=28-5322&t=zDcXFDMbjTpOjDAW-1

## Trả lời câu hỏi 
**câu 1** Bạn chọn phương án nào? Vì sao không chọn hai phương án còn lại?
Chọn phương án: C (nền A34400, chữ trắng FFFFFF, tương phản 6,21:1)

Vì sao loại A và B?

A (CC5500 + chữ đen): tương phản 4,02, thấp hơn ngưỡng 4,5:1 của WCAG AA cho chữ thường.
B (CC5500 + chữ trắng): tương phản 4,31, vẫn thấp hơn 4,5:1. Chỉ thiếu một chút nhưng vẫn không đạt.
C là phương án duy nhất đạt, và còn dư khá nhiều so với ngưỡng.

Vì chọn C, ở Bước 4 gõ chữ FFFFFF, và ở Bước 5 sửa token color/button/pressed từ CC5500 thành A34400.
**câu 2** Ở bước 5 bạn sửa token, không sửa trực tiếp trên nút. Nếu sau này có 80 màn hình đang dùng nút Pressed, cách này lợi gì?
Cả 80 màn hình dùng nút Pressed đều đang tham chiếu token color/button/pressed, nên chỉ cần đổi giá trị một lần trong Variables là tất cả tự cập nhật đồng loạt. Không phải mở từng màn hình để chỉnh, nên nhanh hơn, không bỏ sót chỗ nào và không bị lệch màu giữa các màn hình. Nếu sau này đổi theme (ví dụ Dark mode) hoặc đổi nhận diện thương hiệu, cũng chỉ cần sửa ở token.

Điểm cộng: Disabled
Trạng thái Disabled được miễn yêu cầu 4,5:1 vì nút đó không tương tác được, nên không cần đọc rõ như nội dung chính. Nó vẫn phải nhìn khác hẳn Default (thường là nhạt, xám đi) để người dùng nhận ra ngay là không bấm được, tránh nhầm với nút đang hoạt động và bấm mà không có phản hồi.

