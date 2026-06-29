# BÀI THỰC HÀNH KIỂM THỬ API VỚI POSTMAN (REQRES)
1. Giới thiệu

Postman là một công cụ hỗ trợ kiểm thử API, giúp người dùng gửi các request HTTP như GET, POST, PUT, DELETE và kiểm tra kết quả trả về từ hệ thống.

Trong bài thực hành này, em sử dụng Postman để kiểm thử các API của dịch vụ ReqRes nhằm làm quen với quy trình kiểm thử API cơ bản.

2. Công cụ sử dụng
Postman: Tạo và kiểm thử API
GitHub: Lưu trữ sản phẩm và báo cáo
ReqRes API: https://reqres.in (API giả lập để thực hành)
3. Các API được kiểm thử
STT	Phương thức	API	Mục đích
1	GET	/api/users/2	Lấy thông tin người dùng
2	POST	/api/users	Tạo người dùng mới
3	PUT	/api/users/2	Cập nhật thông tin người dùng
4	DELETE	/api/users/2	Xóa người dùng
4. Kịch bản kiểm thử
4.1. Kiểm thử GET - Lấy thông tin người dùng
URL: https://reqres.in/api/users/2
Phương thức: GET
Kết quả mong đợi:
Trả về mã trạng thái 200
Dữ liệu người dùng dạng JSON hợp lệ
Script kiểm thử:
pm.test("Kiểm tra mã trạng thái 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Dữ liệu trả về dạng JSON", function () {
    pm.response.to.be.json;
});

pm.test("Thời gian phản hồi nhỏ hơn 1 giây", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
4.2. Kiểm thử POST - Tạo người dùng mới
URL: https://reqres.in/api/users
Phương thức: POST
Body:
{
  "name": "Nguyễn Văn A",
  "job": "Sinh viên kiểm thử"
}
Kết quả mong đợi:
Trả về mã 201
Có trường id
Có trường createdAt
4.3. Kiểm thử PUT - Cập nhật người dùng
URL: https://reqres.in/api/users/2
Phương thức: PUT
Body:
{
  "name": "Nguyễn Văn A",
  "job": "Tester"
}
Kết quả mong đợi:
Trả về mã 200
Có trường updatedAt
4.4. Kiểm thử DELETE - Xóa người dùng
URL: https://reqres.in/api/users/2
Phương thức: DELETE
Kết quả mong đợi:
Trả về mã 204 (không có nội dung)
5. Kết quả thực hiện
Phương thức	API	Kết quả mong đợi	Kết quả
GET	/users/2	200	Đạt
POST	/users	201	Đạt
PUT	/users/2	200	Đạt
DELETE	/users/2	204	Đạt
6. Nhận xét

Qua bài thực hành, em đã hiểu được:

Cách gửi request HTTP trong Postman
Cách kiểm tra API bằng GET, POST, PUT, DELETE
Cách đọc response và kiểm tra status code
Cách viết test script để tự động kiểm tra kết quả
Cách tổ chức các request trong Collection
7. Kết luận

Postman là công cụ rất hữu ích trong kiểm thử API, giúp kiểm tra nhanh chức năng backend và tự động hóa quá trình kiểm thử.

Thông qua bài thực hành với API ReqRes, các request đều trả về kết quả đúng như mong đợi, giúp em hiểu rõ hơn về quy trình kiểm thử API trong thực tế.

