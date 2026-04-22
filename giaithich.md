Phần 1 - Phân tích
Tại sao Hibernate bắt buộc phải có @Id?**
Hibernate là một ORM framework nên nó bắt buộc mỗi Entity phải có một Annotation `@Id` để định danh duy nhất (khóa chính - Primary Key) cho mỗi bản ghi trong cơ sở dữ liệu. 
Nhờ có khóa chính, Hibernate mới có thể phân biệt các row dữ liệu với nhau để thực thi chính xác và an toàn các thao tác (Thêm, Độc, Sửa, Xóa).

Cách cấu hình để tên bảng trong DB khác với tên Class trong Java?**
Sử dụng Annotation `@Table(name = "tên_bảng_mong_muốn")` ở ngay phía trên khai báo class. Trong trường hợp này là `@Table(name = "medicines")`.
