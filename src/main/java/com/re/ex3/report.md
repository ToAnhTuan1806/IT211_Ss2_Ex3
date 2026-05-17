Phân tích logic

- HTTP Status Code giúp client biết chính xác request thành công hay thất bại.
    Ví dụ:
        200 OK: lấy hoặc cập nhật dữ liệu thành công
        201 Created: tạo mới thành công
        204 No Content: xóa thành công, không trả body
        404 Not Found: không tìm thấy tài nguyên
Nếu API trả về null khi không tìm thấy Item, client sẽ khó xử lý vì không biết đó là lỗi hay dữ liệu rỗng. 
    Trường hợp đúng là phải trả về:
        ResponseEntity.notFound().build()
hoặc:
        new ResponseEntity<>(HttpStatus.NOT_FOUND)
Như vậy client nhận được HTTP status 404 Not Found rõ ràng.

- Jackson Dataformat XML cần thiết vì mặc định Spring Boot thường hỗ trợ JSON tốt nhờ Jackson. 
    Muốn API trả về XML khi client gửi header:
        Accept: application/xml
thì cần thêm dependency jackson-dataformat-xml.