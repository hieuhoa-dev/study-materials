---
tags:
  - Doc
  - Unity
  - SurvialGame
---

## **Hướng Dẫn Lập Trình Hệ Thống Hòm Đồ Cơ Bản Trong Unity**


### **Giới thiệu ngắn gọn**

Bài hướng dẫn này sẽ chỉ cho bạn cách viết script C# để quản lý hệ thống hòm đồ (inventory) trong game sinh tồn 3D. Chúng ta sẽ tập trung vào logic cốt lõi: nhặt vật phẩm từ môi trường game và thêm chúng vào các ô chứa đồ trong giao diện người dùng (UI).

### **Mục tiêu của bài hướng dẫn**

Sau khi hoàn thành, bạn sẽ có thể:

- Tạo một script quản lý hòm đồ có khả năng thêm vật phẩm.
    
- Tự động nhận diện và quản lý các ô chứa đồ (slot) trong UI.
    
- Kiểm tra xem hòm đồ đã đầy hay chưa.
    
- Tìm ô trống tiếp theo để thêm vật phẩm mới.
    
- Khi người chơi nhặt một vật phẩm, nó sẽ biến mất khỏi thế giới game và xuất hiện trong hòm đồ.
    

### **Các bước thực hiện chi tiết**

#### **Bước 1: Chuẩn bị và khai báo biến**

Đầu tiên, chúng ta cần tạo một script, ví dụ tên là `InventorySystem.cs`, và khai báo các biến cần thiết để quản lý trạng thái của hòm đồ.

- `inventoryScreenUI`: Tham chiếu đến panel UI chứa tất cả các ô đồ.
    
- `slotList`: Một danh sách (List) để lưu trữ tất cả các `GameObject` của các ô đồ (slot).
    
- `itemList`: Một danh sách các chuỗi (string) để lưu tên các vật phẩm đang có trong hòm đồ.
    
- `itemToAdd`: `GameObject` của vật phẩm sẽ được tạo ra trong hòm đồ.
    
- `whatSlotToEquip`: `GameObject` của ô đồ sẽ được dùng để chứa vật phẩm mới.
    

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class InventorySystem : MonoBehaviour
{
    public static InventorySystem instance; // Singleton pattern

    public GameObject inventoryScreenUI;
    public List<GameObject> slotList = new List<GameObject>();
    public List<string> itemList = new List<string>();

    private GameObject itemToAdd;
    private GameObject whatSlotToEquip;

    public bool isOpen;
    // public bool isFull; // Biến này được đề cập nhưng sau đó được tối ưu lại

    private void Awake()
    {
        if (instance == null)
        {
            instance = this;
        }
    }
}
```

#### **Bước 2: Tự động điền danh sách các ô đồ (Populate Slot List)**

Để không phải kéo thả từng ô đồ vào `slotList` một cách thủ công, chúng ta sẽ viết một hàm để tự động tìm tất cả các `GameObject` con có tag là "Slot" bên trong `inventoryScreenUI` và thêm chúng vào danh sách.

1. **Gắn Tag cho Slot:** Trong Unity Editor, hãy chắc chắn rằng tất cả các prefab hoặc `GameObject` ô đồ của bạn đều được gán tag là "Slot".
    
2. **Viết hàm `PopulateSlotList()`:** Hàm này sẽ duyệt qua tất cả các đối tượng con của `inventoryScreenUI`.
    


```csharp
void Start()
{
    PopulateSlotList();
}

public void PopulateSlotList()
{
    foreach (Transform child in inventoryScreenUI.transform)
    {
        if (child.CompareTag("Slot"))
        {
            slotList.Add(child.gameObject);
        }
    }
}
```

#### **Bước 3: Viết hàm kiểm tra hòm đồ có đầy không (`CheckIfFull`)**

Hàm này rất quan trọng để ngăn người chơi nhặt thêm đồ khi không còn chỗ trống. Nó sẽ đếm số lượng ô đã có chứa vật phẩm.

- Hàm này trả về `true` nếu tất cả các ô đều có con (tức là có vật phẩm).
    
- Hàm này trả về `false` nếu còn ít nhất một ô trống.
    

```csharp
public bool CheckIfFull()
{
    int counter = 0;
    foreach (GameObject slot in slotList)
    {
        if (slot.transform.childCount > 0)
        {
            counter++;
        }
    }

    if (counter == slotList.Count) // So sánh với tổng số slot
    {
        return true; // Đầy
    }
    else
    {
        return false; // Chưa đầy
    }
}
```

#### **Bước 4: Viết hàm tìm ô trống tiếp theo (`FindNextEmptySlot`)**

Khi thêm vật phẩm, chúng ta cần biết phải đặt nó vào đâu. Hàm này sẽ duyệt qua `slotList` và trả về `GameObject` của ô trống đầu tiên nó tìm thấy.


```csharp
private GameObject FindNextEmptySlot()
{
    foreach (GameObject slot in slotList)
    {
        if (slot.transform.childCount == 0)
        {
            return slot;
        }
    }
    return null; // Trả về null nếu không tìm thấy ô trống
}
```

##### **Bước 5: Viết hàm chính để thêm vật phẩm (`AddToInventory`)**

Đây là hàm cốt lõi, nhận tên vật phẩm làm tham số, sau đó tìm ô trống, tạo (instantiate) prefab của vật phẩm từ thư mục `Resources` và đặt nó vào ô trống đó.

1. **Tạo thư mục Resources:** Trong Project, tạo một thư mục tên là `Resources`. Kéo prefab của vật phẩm (ví dụ: "Stone") vào đây. Tên của prefab phải khớp chính xác với tên vật phẩm bạn truyền vào hàm.
    
2. **Viết hàm `AddToInventory()`:**
    

```csharp
public void AddToInventory(string itemName)
{
    // Tìm ô trống tiếp theo
    whatSlotToEquip = FindNextEmptySlot();

    // Load prefab từ thư mục Resources và tạo instance
    itemToAdd = (GameObject)Instantiate(Resources.Load<GameObject>(itemName),
                                         whatSlotToEquip.transform.position,
                                         whatSlotToEquip.transform.rotation);

    // Gán vật phẩm làm con của ô trống
    itemToAdd.transform.SetParent(whatSlotToEquip.transform);

    // Thêm tên vật phẩm vào danh sách để quản lý
    itemList.Add(itemName);
}
```

#### **Bước 6: Kích hoạt việc nhặt đồ**

Trong script xử lý tương tác với vật phẩm (ví dụ: `InteractableObject.cs` trên viên đá), khi người chơi click chuột, chúng ta sẽ gọi các hàm vừa viết.

```csharp
// Đây là ví dụ trong script của vật phẩm có thể nhặt được
public class InteractableObject : MonoBehaviour
{
    public string itemName;

    private void OnMouseDown()
    {
        // Kiểm tra xem hòm đồ có đầy không TRƯỚC KHI thêm
        if (!InventorySystem.instance.CheckIfFull())
        {
            // Gọi hàm thêm đồ
            InventorySystem.instance.AddToInventory(itemName);
            // Hủy đối tượng vật phẩm trong game
            Destroy(gameObject);
        }
        else
        {
            Debug.Log("Inventory is full.");
        }
    }
}
```

### **Lưu ý, mẹo hoặc lỗi thường gặp**

- **Tên Prefab:** Đảm bảo tên file prefab trong thư mục `Resources` phải _chính xác tuyệt đối_ với giá trị `itemName` bạn truyền vào. Ví dụ, nếu vật phẩm là "Stone", prefab cũng phải tên là "Stone".
    
- **Tag "Slot":** Đừng quên gán tag "Slot" cho tất cả các ô đồ, nếu không hàm `PopulateSlotList` sẽ không tìm thấy chúng.
    
- **Singleton Pattern:** Việc sử dụng `instance` (Singleton) giúp bạn có thể gọi các hàm của `InventorySystem` từ bất kỳ script nào khác một cách dễ dàng (`InventorySystem.instance.FunctionName()`).
    
- **Thứ tự logic:** Luôn kiểm tra hòm đồ có đầy hay không (`CheckIfFull`) _trước khi_ gọi hàm `AddToInventory` để tránh lỗi không cần thiết.
    

### **Kết luận / gợi ý mở rộng**

Bạn đã hoàn thành việc xây dựng logic cơ bản cho hệ thống hòm đồ. Vật phẩm giờ đây đã có thể được nhặt và thêm vào UI một cách tự động.

Từ nền tảng này, bạn có thể mở rộng thêm nhiều tính năng thú vị:

- **Hệ thống số lượng (Stacking):** Thay vì chỉ lưu tên, bạn có thể tạo một class `Item` chứa cả tên, số lượng, icon... và dùng `List<Item>` để quản lý.
    
- **Vứt bỏ vật phẩm (Dropping):** Thêm chức năng kéo vật phẩm ra khỏi hòm đồ để vứt trở lại thế giới game.
    
- **Hệ thống chế tạo (Crafting):** Xây dựng một UI mới và logic kiểm tra xem người chơi có đủ nguyên liệu trong `itemList` để tạo ra vật phẩm mới hay không.
    

Chúc bạn thành công trên con đường phát triển game với Unity!