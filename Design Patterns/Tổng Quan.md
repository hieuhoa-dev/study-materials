Các **mẫu thiết kế (Design Patterns)** thường được chia làm 3 nhóm chính theo phân loại của _Gang of Four (GoF)_, và ngoài ra còn có một số mẫu hiện đại được sử dụng nhiều trong thực tế. Dưới đây là danh sách đầy đủ và phổ biến nhất:

---

## 🔹 1. Nhóm **Creational Patterns** (Mẫu khởi tạo)

Tập trung vào cách tạo và quản lý đối tượng.

1. **Singleton** – Đảm bảo chỉ có một instance duy nhất của lớp.
    
2. **Factory Method** – Cung cấp interface để tạo đối tượng, cho phép lớp con quyết định lớp nào được tạo.
    
3. **Abstract Factory** – Tạo ra họ (family) các đối tượng liên quan mà không chỉ rõ lớp cụ thể.
    
4. **Builder** – Tách rời quá trình xây dựng đối tượng phức tạp khỏi biểu diễn của nó.
    
5. **Prototype** – Tạo đối tượng mới bằng cách clone từ đối tượng có sẵn.
    

---

## 🔹 2. Nhóm **Structural Patterns** (Mẫu cấu trúc)

Tập trung vào cách tổ chức và kết hợp các lớp/đối tượng.

6. **Adapter (Wrapper)** – Biến đổi interface của một lớp thành interface khác.
    
7. **Bridge** – Tách rời abstraction và implementation để chúng có thể phát triển độc lập.
    
8. **Composite** – Tổ chức đối tượng theo cấu trúc cây để biểu diễn quan hệ “một-nhiều”.
    
9. **Decorator** – Gắn thêm chức năng mới cho đối tượng mà không thay đổi lớp của nó.
    
10. **Facade** – Cung cấp một interface đơn giản hơn để truy cập hệ thống phức tạp.
    
11. **Flyweight** – Tiết kiệm bộ nhớ bằng cách chia sẻ các đối tượng giống nhau.
    
12. **Proxy** – Đóng vai trò thay thế hoặc kiểm soát truy cập tới đối tượng khác.
    

---

## 🔹 3. Nhóm **Behavioral Patterns** (Mẫu hành vi)

Tập trung vào cách các đối tượng tương tác và giao tiếp.

13. **Chain of Responsibility** – Chuyển yêu cầu qua chuỗi xử lý cho đến khi có đối tượng xử lý được.
    
14. **Command** – Biến yêu cầu thành đối tượng độc lập để có thể log, queue, undo.
    
15. **Interpreter** – Xây dựng trình thông dịch cho ngôn ngữ hoặc biểu thức.
    
16. **Iterator** – Duyệt qua các phần tử trong tập hợp mà không lộ cấu trúc bên trong.
    
17. **Mediator** – Định nghĩa đối tượng trung gian để giảm phụ thuộc giữa nhiều đối tượng.
    
18. **Memento** – Lưu lại và khôi phục trạng thái đối tượng mà không vi phạm đóng gói.
    
19. **Observer (Publish/Subscribe)** – Cho phép nhiều đối tượng theo dõi và phản ứng khi trạng thái đối tượng khác thay đổi.
    
20. **State** – Cho phép đối tượng thay đổi hành vi khi trạng thái nội bộ thay đổi.
    
21. **Strategy** – Định nghĩa một họ thuật toán, hoán đổi chúng linh hoạt.
    
22. **Template Method** – Định nghĩa skeleton của thuật toán, cho phép lớp con tùy biến một số bước.
    
23. **Visitor** – Tách biệt thuật toán với cấu trúc dữ liệu nó hoạt động.
    

---

## 🔹 4. Một số **mẫu hiện đại / phổ biến trong thực tế**

Ngoài GoF, nhiều mẫu được dùng rộng rãi trong các hệ thống lớn, framework, microservices:

- **Dependency Injection (DI)** – Tách rời việc tạo phụ thuộc ra khỏi lớp, phổ biến trong Spring, .NET.
    
- **Repository Pattern** – Tách biệt logic truy vấn dữ liệu khỏi business logic.
    
- **Unit of Work** – Quản lý thay đổi dữ liệu như một transaction.
    
- **MVC (Model–View–Controller)** – Tách logic hiển thị, điều khiển, dữ liệu.
    
- **MVVM, MVP** – Biến thể của MVC, phổ biến trong frontend/mobile.
    
- **CQRS (Command Query Responsibility Segregation)** – Tách đọc và ghi dữ liệu.
    
- **Event Sourcing** – Lưu trữ trạng thái hệ thống thông qua chuỗi sự kiện.
    
- **Saga Pattern** – Quản lý transaction phân tán trong microservices.
    

