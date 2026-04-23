Đối tượng truy vấn :
Native SQL Query : Các Bảng và Cột vật lý trong DB.
Hibernate Query Language (HQL) : Các Entity và Thuộc tính (fields) trong Java.

Tính phụ thuộc :
Native SQL Query : Phụ thuộc chặt chẽ vào loại DB (MySQL, Oracle...).
Hibernate Query Language (HQL) : Không phụ thuộc DB (Database Independent).

Khả năng bảo trì :
Native SQL Query : Thấp. Đổi tên cột trong DB là code "gãy".
Hibernate Query Language (HQL) : Cao. Nếu đổi tên cột, bạn chỉ cần sửa ở Annotation @Column trong Entity,
code HQL giữ nguyên.

Kiểm tra lỗi :
Native SQL Query : Chỉ báo lỗi khi câu lệnh được thực thi (Runtime).
Hibernate Query Language (HQL) : Có thể được hỗ trợ kiểm tra cú pháp ngay khi viết code (Compile-time/IDE).
Tại sao HQL an toàn hơn khi Database thay đổi? HQL làm việc với lớp trừu tượng là Java Class.

Khi bạn sử dụng HQL: FROM Medicine m WHERE m.expiryDate < :today, Hibernate sẽ tự động ánh xạ thuộc tính expiryDate 
sang tên cột tương ứng trong DB dựa trên cấu hình Entity. Nếu ngày mai quản trị viên DB đổi tên cột từ expiry_date 
thành expired_at, bạn chỉ cần cập nhật @Column(name = "expired_at") trong Class Medicine. Mọi câu lệnh HQL trong toàn 
bộ hệ thống vẫn chạy hoàn hảo mà không cần sửa một dòng nào.

Tại sao :paramName lại quan trọng? Chống SQL Injection: Thay vì nối chuỗi (cách làm cực kỳ nguy hiểm), 
việc dùng :currentDate yêu cầu Hibernate phải kiểm tra kiểu dữ liệu và thực hiện "cleaning" giá trị đầu vào trước
khi đưa vào câu lệnh SQL thực tế.

Tối ưu hiệu năng: Hibernate có thể lưu lại "bản kế hoạch" (Execution Plan) của câu truy vấn này và tái sử dụng cho
các lần gọi sau với tham số khác nhau, giúp ứng dụng chạy nhanh hơn.