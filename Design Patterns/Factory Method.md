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
public interface IProduct
{
    string GetName();
}

// ConcreteProduct
public class ProductA : IProduct
{
    public string GetName() => "Product A";
}

public class ProductB : IProduct
{
    public string GetName() => "Product B";
}

// Creator
public abstract class Creator
{
    public abstract IProduct FactoryMethod();

    public string SomeOperation()
    {
        var product = FactoryMethod();
        return $"Creator: Working with {product.GetName()}";
    }
}

// ConcreteCreator
public class ConcreteCreatorA : Creator
{
    public override IProduct FactoryMethod() => new ProductA();
}

public class ConcreteCreatorB : Creator
{
    public override IProduct FactoryMethod() => new ProductB();
}

// Sử dụng
class Program
{
    static void Main()
    {
        Creator creatorA = new ConcreteCreatorA();
        Console.WriteLine(creatorA.SomeOperation()); // Output: Creator: Working with Product A

        Creator creatorB = new ConcreteCreatorB();
        Console.WriteLine(creatorB.SomeOperation()); // Output: Creator: Working with Product B
    }
}
```

### 6. Ví dụ thực tế
**Ví dụ thực tế**: Trong một ứng dụng quản lý nhà hàng, bạn cần tạo các loại món ăn (Food) khác nhau như Pizza, Sushi, hoặc Pasta. Mỗi loại món ăn có cách chế biến riêng, nhưng tất cả đều tuân theo một giao diện chung (ví dụ: chuẩn bị, nấu, và phục vụ). Factory Method sẽ giúp bạn tạo các món ăn mà không cần chỉ định lớp cụ thể trong mã nguồn, đồng thời dễ dàng mở rộng để thêm các món ăn mới trong tương lai.

```csharp
    public interface IPizza
    {
        decimal GetPrice();
    }
    public class HamAndMushroomPizza : IPizza
    {
        private decimal price = 8.5M;
        public decimal GetPrice() { return price; }
    }

    public class DeluxePizza : IPizza
    {
        private decimal price = 10.5M;
        public decimal GetPrice() { return price; }
    }

    public class SeafoodPizza : IPizza
    {
        private decimal price = 11.5M;
        public decimal GetPrice() { return price; }
    }

    public class PizzaFactory
    {
        public enum PizzaType
        {
            HamMushroom, Deluxe, Seafood
        }
        public IPizza CreatePizza(PizzaType pizzaType)
        {
            IPizza pizza = null;
            switch (pizzaType)
            {
                case PizzaType.HamMushroom:
                    pizza = new HamAndMushroomPizza();
                    break;
                case PizzaType.Deluxe:
                    pizza = new DeluxePizza();
                    break;
                case PizzaType.Seafood:
                    pizza = new SeafoodPizza();
                    break;
            }
            return pizza;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {

            PizzaType type = PizzaType.Seafood;
            IPizza pizza;

            //nomarl
            if (type == PizzaType.Seafood)
            {
                pizza = new SeafoodPizza();
            }
            else if (type == PizzaType.Deluxe)
            {
                pizza = new DeluxePizza();
            }
            else
            {
                pizza = new HamAndMushroomPizza();
            }

            // by Factory method 
            //pizza = PizzaFactory.CreatePizza(type);
            Console.WriteLine(pizza.GetPrice().ToString());
        }
    }

    }
}
```
### 7. Khi nào dùng
- Khi không biết trước loại đối tượng cụ thể nào cần tạo.
- Khi muốn các lớp con tự quyết định cách tạo đối tượng.
- Khi cần mở rộng hệ thống để hỗ trợ các loại đối tượng mới mà không sửa đổi mã hiện có.
- Khi muốn tách logic tạo đối tượng khỏi logic sử dụng.

### 8. Ưu/nhược
**Ưu điểm**:
- Tuân thủ nguyên tắc Open/Closed: Dễ dàng thêm các loại đối tượng mới.
- Tăng tính linh hoạt và tái sử dụng mã.
- Tách biệt logic tạo đối tượng, giúp mã dễ bảo trì hơn.

**Nhược điểm**:
- Có thể tăng số lượng lớp, làm phức tạp hệ thống.
- Phù hợp hơn với các hệ thống cần mở rộng, có thể không cần thiết cho các trường hợp đơn giản.

Nếu bạn cần thêm chi tiết hoặc ví dụ khác, hãy cho tôi biết!