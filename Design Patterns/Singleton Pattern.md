**Singleton Pattern**

**1. Mục đích**  
Đảm bảo một lớp chỉ có duy nhất một instance (thể hiện) và cung cấp một điểm truy cập toàn cục đến instance đó.

**2. Vấn đề**  
- Cần đảm bảo rằng một lớp chỉ được tạo một lần duy nhất trong suốt vòng đời ứng dụng (ví dụ: kết nối cơ sở dữ liệu, logger).  
- Ngăn chặn việc tạo nhiều instance gây lãng phí tài nguyên hoặc xung đột trạng thái.  

**3. Ý tưởng chính**  
- Lớp Singleton tự quản lý việc tạo instance duy nhất.  
- Cung cấp phương thức tĩnh (static) để truy cập instance đó.  
- Ngăn chặn việc tạo instance mới từ bên ngoài (thông qua private constructor).

**4. Cấu trúc**  
Dưới đây là sơ đồ UML của Singleton Pattern:

```mermaid
classDiagram
    class Singleton {
        -static instance: Singleton
        -Singleton()
        +static getInstance(): Singleton
        +someMethod()
    }
```

- **Singleton**: Lớp chứa instance duy nhất và phương thức tĩnh để truy cập.  
- Constructor private để ngăn việc tạo instance từ bên ngoài.  
- Biến tĩnh `instance` lưu trữ thể hiện duy nhất của lớp.

**5. Ví dụ minh họa bằng code C#**  
```csharp
public class Singleton
{
    // Biến tĩnh lưu instance duy nhất
    private static Singleton _instance;
    
    // Đối tượng khóa để đảm bảo thread-safe
    private static readonly object _lock = new object();
    
    // Private constructor ngăn tạo instance từ bên ngoài
    private Singleton()
    {
    }
    
    // Phương thức tĩnh để lấy instance
    public static Singleton GetInstance()
    {
        if (_instance == null)
        {
            lock (_lock) // Thread-safe
            {
                if (_instance == null)
                {
                    _instance = new Singleton();
                }
            }
        }
        return _instance;
    }
    
    // Ví dụ phương thức
    public void DoSomething()
    {
        Console.WriteLine("Singleton is working!");
    }
}

// Cách sử dụng
class Program
{
    static void Main()
    {
        Singleton s1 = Singleton.GetInstance();
        Singleton s2 = Singleton.GetInstance();
        
        s1.DoSomething();
        Console.WriteLine(s1 == s2); // True, cùng một instance
    }
}
```

**6. Ví dụ thực tế**  

- **Logger**: Một hệ thống ghi log (logging system) thường sử dụng Singleton để đảm bảo chỉ có một instance ghi log vào file, tránh xung đột khi nhiều instance ghi cùng lúc.  
- **Kết nối cơ sở dữ liệu**: Một ứng dụng chỉ nên duy trì một kết nối đến cơ sở dữ liệu để tiết kiệm tài nguyên.  
- **Cấu hình ứng dụng**: Một lớp lưu trữ cấu hình (configuration) toàn cục cho ứng dụng.

**7. Khi nào dùng**  

- Khi cần đảm bảo chỉ có một instance duy nhất của một lớp trong ứng dụng.  
- Khi cần một điểm truy cập toàn cục (global access point) đến instance đó.  
- Các tình huống như quản lý tài nguyên (database connection), logging, hoặc cấu hình ứng dụng.  


**8. Ưu/nhược**  

**Ưu điểm**:  
- Đảm bảo chỉ có một instance, tránh lãng phí tài nguyên.  
- Cung cấp điểm truy cập toàn cục, dễ sử dụng.  
- Hỗ trợ lazy initialization (khởi tạo khi cần).  

**Nhược điểm**:  
- Có thể gây khó khăn trong việc unit test (do trạng thái toàn cục).  
- Nếu không cẩn thận, có thể dẫn đến vấn đề thread-safety trong môi trường đa luồng.  
- Vi phạm nguyên tắc Single Responsibility (vì lớp vừa quản lý instance, vừa thực hiện chức năng).  
- Dễ bị lạm dụng, dẫn đến thiết kế giống như biến toàn cục (global variable).  
