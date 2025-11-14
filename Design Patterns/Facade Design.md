## Facade Design Pattern

### 1. Mục đích
Cung cấp một giao diện đơn giản hóa để tương tác với một hệ thống phức tạp, giúp che giấu các chi tiết triển khai bên trong và giảm độ phức tạp cho người dùng.

### 2. Vấn đề
Khi một hệ thống có nhiều lớp, module hoặc thành phần phức tạp (như thư viện, framework), việc tương tác trực tiếp với chúng có thể khó khăn, dễ gây lỗi và khó bảo trì. Người dùng phải hiểu rõ cách hoạt động của nhiều thành phần để sử dụng chúng.

### 3. Ý tưởng chính
Tạo một lớp Facade cung cấp một giao diện đơn giản, thống nhất để truy cập vào các chức năng của hệ thống phức tạp. Facade đóng vai trò là "cửa sổ" giữa người dùng và các hệ thống con, giúp giảm sự phụ thuộc trực tiếp vào các lớp bên trong.

### 4. Cấu trúc
```mermaid
classDiagram
    class Client {
    }
    class Facade {
        +operation()
    }
    class SubsystemA {
        +methodA()
    }
    class SubsystemB {
        +methodB()
    }
    class SubsystemC {
        +methodC()
    }
    
    Client --> Facade : uses
    Facade --> SubsystemA
    Facade --> SubsystemB
    Facade --> SubsystemC
```

- **Client**: Gọi các phương thức của Facade.
- **Facade**: Cung cấp giao diện đơn giản, gọi các phương thức của các hệ thống con.
- **SubsystemA, SubsystemB, SubsystemC**: Các hệ thống con thực hiện các chức năng cụ thể.

### 5. Ví dụ minh họa bằng code C#
```csharp
// Subsystem A
public class SubsystemA
{
    public string OperationA() => "Subsystem A: Ready!";
}

// Subsystem B
public class SubsystemB
{
    public string OperationB() => "Subsystem B: Go!";
}

// Subsystem C
public class SubsystemC
{
    public string OperationC() => "Subsystem C: Done!";
}

// Facade
public class Facade
{
    private SubsystemA _subsystemA;
    private SubsystemB _subsystemB;
    private SubsystemC _subsystemC;

    public Facade()
    {
        _subsystemA = new SubsystemA();
        _subsystemB = new SubsystemB();
        _subsystemC = new SubsystemC();
    }

    public string SimplifiedOperation()
    {
        return $"{_subsystemA.OperationA()}\n{_subsystemB.OperationB()}\n{_subsystemC.OperationC()}";
    }
}

// Client code
class Program
{
    static void Main()
    {
        Facade facade = new Facade();
        Console.WriteLine(facade.SimplifiedOperation());
    }
}
```
**Output:**
```
Subsystem A: Ready!
Subsystem B: Go!
Subsystem C: Done!
```

### 6. Ví dụ thực tế
- **Hệ thống đặt vé máy bay**: Một ứng dụng đặt vé có thể liên quan đến nhiều hệ thống con như kiểm tra chuyến bay, thanh toán, và gửi email xác nhận. Facade cung cấp một phương thức đơn giản như `BookTicket()` để che giấu việc gọi các hệ thống con phức tạp.
- **Thư viện đồ họa**: Một thư viện vẽ đồ họa phức tạp có thể được đơn giản hóa bằng Facade, ví dụ phương thức `DrawCircle()` thay vì gọi trực tiếp các API cấp thấp.

### 7. Khi nào dùng
- Khi bạn muốn cung cấp một giao diện đơn giản cho một hệ thống phức tạp.
- Khi cần giảm sự phụ thuộc giữa client và các hệ thống con.
- Khi muốn tổ chức lại mã nguồn để dễ bảo trì hơn.
- Khi làm việc với các thư viện hoặc framework phức tạp.

### 8. Ưu/nhược
**Ưu điểm:**
- Giảm độ phức tạp cho client khi sử dụng hệ thống.
- Tăng tính dễ bảo trì và giảm sự phụ thuộc vào các hệ thống con.
- Cải thiện khả năng đọc và sử dụng mã.

**Nhược điểm:**
- Facade có thể trở thành "God Object" nếu chứa quá nhiều logic.
- Không linh hoạt nếu client cần truy cập trực tiếp vào các hệ thống con.
- Có thể làm tăng chi phí bảo trì nếu hệ thống con thay đổi thường xuyên.
