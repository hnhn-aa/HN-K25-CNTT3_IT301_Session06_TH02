# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|-----------|---------------------|--------------------------|-------------------------|
    1                               Sơ đồ ghế theo từng hàng   Không có
                                    và Còn trống <a>/<n> ghế

    2               String          Đã đặt ghế <ghế>.          Lỗi: Ghế không hợp lệ
                                                               Lỗi: Ghế ngoài phòng chiếu
                                                               Lỗi: Ghế <ghế> đã có người đặt

    3               String          Đã hủy ghế <ghế>.          Lỗi: Ghế không hợp lệ
                                                               Lỗi: Ghế ngoài phòng chiếu
                                                               Lỗi: Ghế <ghế> chưa được đặt

    4               Number          Gợi ý: <ghế đầu> đến       Lỗi: Số người phải là số
                                    <ghế cuối> hoặc Không      nguyên từ 1 đến 10
                                    còn đủ ghế liền nhau

    5                               Thoát chương trình         Lựa chọn không hợp lệ, vui
                                                               lòng nhập số từ 1 đến 5.

## 2. Luồng chương trình
+ Chức năng 1: Xem sơ đồ ghế
    - Bước 1: Duyệt các hàng ghế để in sơ đồ
    - Bước 2: Đếm số ghế trống rồi in Còn trống <a>/<n> ghế
+ Chức năng 2: Đặt ghế
    - Bước 1: Nhập tên ghế, đổi sang chỉ số hàng và cột
    - Bước 2: Nếu ghế trống thì đổi thành X, nếu đặt rồi thì báo lỗi
+ Chức năng 3: Hủy ghế
    - Bước 1: Nhập tên ghế, đổi sang chỉ số hàng và cột
    - Bước 2: Nếu ghế đã đặt thì đổi lại thành dấu chấm, chưa đặt thì báo lỗi
+ Chức năng 4: Tìm ghế ngồi cùng nhau
    - Bước 1: Nhập số người k (từ 1 đến 10)
    - Bước 2: Duyệt từng hàng từ A trở đi, đếm số ghế trống liền nhau, đủ k ghế thì gợi ý
+ Chức năng 5: Thoát

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

Tạo bằng [["."] * 3] * 2:
Chỉ tạo 1 list con [".", ".", "."], cả hall[0] và hall[1] đều trỏ chung vào list này. Sửa hall[0][0] thì hall[1][0] cũng đổi theo.

Tạo phòng bằng vòng lặp (make_hall):
Mỗi vòng lặp tạo một list con riêng nên các hàng không dùng chung bộ nhớ.

Kiểm chứng bằng is:
- a = [["."] * 3] * 2 -> a[0] is a[1] ra True (dùng chung)
- b = make_hall(2, 3) -> b[0] is b[1] ra False (riêng biệt)

## 4. Công thức chỉ số và Big-O

Đổi tên ghế C5 sang chỉ số:
- row = ord("C") - ord("A") = 2
- col = int("5") - 1 = 4

| Thao tác       | Big-O theo R, C | Lý do |
|----------------|-----------------|-------|
    Đặt ghế         O(1)            Tính được ngay chỉ số hàng, cột và gán
                                    trực tiếp hall[row][col]

    Đếm ghế trống   O(R * C)        Phải duyệt qua hết R hàng và C cột để
                                    đếm số ô trống

    Tìm khối ghế    O(R * C)        Duyệt lần lượt R hàng, mỗi hàng duyệt C
                                    ghế để tìm đủ k ghế liền nhau