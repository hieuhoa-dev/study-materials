### Factory Method

### 1. Mục đích
Cung cấp một phương thức để tạo đối tượng mà không cần chỉ định lớp cụ thể, cho phép các lớp con quyết định loại đối tượng sẽ được tạo.

### 2. Vấn đề
- Cần tạo các đối tượng thuộc nhiều lớp khác nhau nhưng có chung giao diện hoặc lớp cơ sở.
- Muốn tách logic tạo đối tượng khỏi logic sử dụng để tăng tính linh hoạt.
- Cần hỗ trợ mở rộng để thêm các loại đối tượng mới mà không sửa đổi mã nguồn hiện tại.

### 3. Ý tưởng chính
Định nghĩa một phương thức trừu tượng (Factory Method) trong một lớp Creator để tạo đối tượng, và để các lớp con (ConcreteCreator) quyết định lớp cụ thể nào sẽ được khởi tạo.

### 4. Cấu trúc
```mermaid
classDiagram
    class Product {
        +Operation()
    }
    class ConcreteProductA {
        +Operation()
    }
    class ConcreteProductB {
        +Operation()
    }
    class Creator {
        +FactoryMethod() Product
        +SomeOperation()
    }
    class ConcreteCreatorA {
        +FactoryMethod() Product
    }
    class ConcreteCreatorB {
        +FactoryMethod() Product
    }

    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    ConcreteCreatorA --> ConcreteProductA
    ConcreteCreatorB --> ConcreteProductB
```

### 5. Ví dụ minh họa bằng code C#
```csharp
using System;

// Product
public interface IVehicle
{
    void Drive();
}

// ConcreteProduct
public class Car : IVehicle
{
    public void Drive() => Console.WriteLine("Driving a car.");
}

public class Bike : IVehicle
{
    public void Drive() => Console.WriteLine("Riding a bike.");
}

// Creator
public abstract class VehicleFactory
{
    public abstract IVehicle CreateVehicle();

    public void DeliverVehicle()
    {
        IVehicle vehicle = CreateVehicle();
        vehicle.Drive();
    }
}

// ConcreteCreator
public class CarFactory : VehicleFactory
{
    public override IVehicle CreateVehicle() => new Car();
}

public class BikeFactory : VehicleFactory
{
    public override IVehicle CreateVehicle() => new Bike();
}

// Sử dụng
class Program
{
    static void Main()
    {
        VehicleFactory carFactory = new CarFactory();
        carFactory.DeliverVehicle(); // Output: Driving a car.

        VehicleFactory bikeFactory = new BikeFactory();
        bikeFactory.DeliverVehicle(); // Output: Riding a bike.
    }
}
```

### 6. Khi nào dùng
- Khi không biết trước loại đối tượng cụ thể nào cần tạo.
- Khi muốn các lớp con tự quyết định cách tạo đối tượng.
- Khi cần mở rộng hệ thống để hỗ trợ các loại đối tượng mới mà không sửa đổi mã hiện có.
- Khi muốn tách logic tạo đối tượng khỏi logic sử dụng.

### 7. Ưu/nhược
**Ưu điểm**:
- Tuân thủ nguyên tắc Open/Closed: Dễ dàng thêm các loại đối tượng mới.
- Tăng tính linh hoạt và tái sử dụng mã.
- Tách biệt logic tạo đối tượng, giúp mã dễ bảo trì hơn.

**Nhược điểm**:
- Có thể tăng số lượng lớp, làm phức tạp hệ thống.
- Phù hợp hơn với các hệ thống cần mở rộng, có thể không cần thiết cho các trường hợp đơn giản.

Nếu bạn cần thêm chi tiết hoặc ví dụ khác, hãy cho tôi biết!