1. Bảng so sánh hai cách tiếp cận
2. Tiêu chí(A) Copy-paste Header/Footer(B) Sử dụng layout:decorate (DRY)Tính dư thừaRất cao. Mã nguồn header/footer lặp lại ở mọi file.Thấp. Header/Footer chỉ định nghĩa duy nhất một lần.Bảo trìKhó. Muốn sửa logo phải đi tìm và sửa tất cả các file HTML.Rất dễ. Chỉ cần sửa một file layout duy nhất, toàn bộ hệ thống tự cập nhật.Tính nhất quánDễ sai sót. Một trang quên cập nhật sẽ làm giao diện không đồng nhất.Tuyệt đối. Mọi trang đều kế thừa từ cùng một "xương sống".Quản lý tài nguyênPhức tạp. Phải khai báo CSS/JS lặp đi lặp lại ở từng trang.Tập trung. CSS/JS dùng chung được khai báo một lần tại Layout.
3. Trong Spring MVC, Thymeleaf mặc định chỉ hiểu các biểu thức của Standard Dialect (như th:text, th:if). Thuộc tính layout:* (như layout:decorate, layout:fragment) thuộc về một thư viện mở rộng có tên là Thymeleaf Layout Dialect.]

Chúng ta phải đăng ký LayoutDialect trong mã Java vì:

Kích hoạt Bộ xử lý (Processors): Spring cần biết ai sẽ chịu trách nhiệm xử lý các thẻ bắt đầu bằng layout:. Việc thêm engine.addDialect(new LayoutDialect()) giúp đăng ký các bộ xử lý này vào bộ máy của Thymeleaf.

Tính mở rộng: Thymeleaf được thiết kế theo dạng module. Nếu không đăng ký, nó sẽ coi các thuộc tính layout:* là các thuộc tính HTML rác và bỏ qua chúng, dẫn đến việc trang con không thể kế thừa trang cha.]