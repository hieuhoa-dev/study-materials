---
tags:
  - Doc
  - Unity
  - SurvialGame
---

Chào bạn,

Dưới đây là tài liệu hướng dẫn kỹ thuật dựa trên video bạn đã cung cấp (Phần 8 của series 3D Survival Game), tập trung vào việc lập trình hệ thống Crafting.

---

## Hướng Dẫn Unity: Lập Trình Hệ Thống Chế Tạo (Crafting System)

### Giới Thiệu Ngắn Gọn

Ở phần trước, chúng ta đã thiết lập xong giao diện người dùng (UI) cho hệ thống chế tạo. Trong bài hướng dẫn này, chúng ta sẽ đi sâu vào phần lập trình (scripting) để "thổi hồn" cho các nút bấm và giao diện đó. Chúng ta sẽ viết code để kiểm tra nguyên liệu, cho phép chế tạo vật phẩm, và trừ nguyên liệu khỏi kho đồ.

### Mục Tiêu Của Bài Hướng Dẫn

Sau khi hoàn thành bài này, bạn sẽ có thể:

- Hoàn thiện script `CraftingSystem.cs`.
    
- Tạo một class `Blueprint` để định nghĩa công thức chế tạo.
    
- Viết hàm để kiểm tra kho đồ (`InventorySystem`) xem có đủ nguyên liệu hay không.
    
- Viết hàm để xóa vật phẩm (nguyên liệu) khỏi kho đồ sau khi chế tạo.
    
- Kích hoạt nút "Craft" khi người chơi có đủ đồ.
    
- Thêm vật phẩm đã chế tạo vào kho đồ.
    

### Các Bước Thực Hiện Chi Tiết

Video này tập trung vào việc hoàn thiện 2 script chính: `InventorySystem.cs` (bổ sung hàm) và `CraftingSystem.cs` (logic chính).

#### 1. Sửa Lỗi Con Trỏ Chuột (Cursor)

Đầu tiên, chúng ta sửa một lỗi nhỏ từ phần trước: khi mở cả 2 cửa sổ (Inventory và Crafting) và đóng 1 cái, con trỏ bị khóa lại.

- Trong `InventorySystem.cs`, hàm `Update()` (phần đóng cửa sổ):
    
    
    ```csharp
    // Chỉ khóa chuột NẾU cửa sổ Crafting cũng đang đóng
    if (!CraftingSystem.instance.isOpen) [00:00:58]
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }
    ```
    
- Trong `CraftingSystem.cs`, hàm `Update()` (phần đóng cửa sổ):
    

    
    ```csharp
    // Chỉ khóa chuột NẾU cửa sổ Inventory cũng đang đóng
    if (!InventorySystem.instance.isOpen) [00:01:30]
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }
    ```
    

---

#### 2. Tạo Class `Blueprint` (Bản thiết kế)

Để quản lý công thức một cách linh hoạt, chúng ta tạo một class mới không kế thừa từ `MonoBehaviour`.

1. Tạo script C# mới tên là `Blueprint.cs`.
    
2. Xóa các hàm `Start()`, `Update()` và `: MonoBehaviour`.
    
3. Thêm `[System.Serializable]` lên trên để có thể thấy trong Inspector (mặc dù video không thêm ngay).
    
4. Thêm nội dung sau:
    


```csharp
// Đừng quên [System.Serializable] nếu bạn muốn tùy chỉnh trong Inspector
// [System.Serializable] 
public class Blueprint
{
    public string itemName; // Tên vật phẩm sẽ tạo ra (VD: "Axe")

    public string req1; // Tên nguyên liệu 1 (VD: "Stone")
    public int req1Amount;
    public string req2; // Tên nguyên liệu 2 (VD: "Stick")
    public int req2Amount;

    public int numOfRequirements; // Số lượng nguyên liệu (1 hay 2)

    // Constructor để tạo blueprint mới một cách nhanh chóng
    public Blueprint(string name, int reqNum, string r1, int r1Amount, string r2, int r2Amount) [00:36:01]
    {
        itemName = name;
        numOfRequirements = reqNum;
        req1 = r1;
        req1Amount = r1Amount;
        req2 = r2;
        req2Amount = r2Amount;
    }
}
```

---

#### 3. Bổ Sung Script `InventorySystem.cs`

Chúng ta cần thêm 2 hàm quan trọng: `RemoveItem` (xóa đồ) và `RecalculateList` (cập nhật lại danh sách đồ).

1. **Hàm `RemoveItem`:**
    
    - Hàm này nhận tên vật phẩm và số lượng cần xóa.
        
    - Nó duyệt _ngược_ qua danh sách `slotList` (từ cuối về đầu) để tránh lỗi khi xóa.
        
    - Nó kiểm tra xem slot có chứa vật phẩm không (`transform.childCount > 0`).
        
    - Nó so sánh tên của vật phẩm con (ví dụ: "Stone(Clone)") với tên cần xóa (cộng thêm "(Clone)").
        
    - Nó `Destroy` GameObject vật phẩm và giảm `counter` (số lượng cần xóa) [[12:29](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=749)].
        
    
    
    ```csharp
    public void RemoveItem(string nameToRemove, int amountToRemove) [00:06:40]
    {
        int counter = amountToRemove;
    
        // Duyệt ngược danh sách slot
        for (var i = slotList.Count - 1; i >= 0; i--) [00:08:31]
        {
            if (slotList[i].transform.childCount > 0) // Nếu slot có đồ
            {
                // So sánh tên (phải cộng thêm "(Clone)" vì đây là prefab được instantiate)
                if (slotList[i].transform.GetChild(0).name == nameToRemove + "(Clone)" && counter != 0) [00:11:05]
                {
                    Destroy(slotList[i].transform.GetChild(0).gameObject); [00:12:43]
                    counter--;
                }
            }
        }
    }
    ```
    
2. **Hàm `RecalculateList`:**
    
    - Hàm này được gọi sau khi xóa đồ, để cập nhật lại `itemList` (danh sách tên vật phẩm).
        
    - Nó `Clear()` `itemList` cũ.
        
    - Nó duyệt qua tất cả các slot, nếu slot có đồ, nó sẽ lấy tên và **loại bỏ chữ "(Clone)"** [[20:52](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=1252)], sau đó thêm tên sạch vào `itemList`.
        
    
    
    ```csharp
    public void RecalculateList() [00:16:47]
    {
        itemList.Clear(); // Xóa sạch danh sách cũ
        foreach (GameObject slot in slotList)
        {
            if (slot.transform.childCount > 0) // Nếu slot có đồ
            {
                string name = slot.transform.GetChild(0).name; // VD: "Stone(Clone)"
                string stringToReplace = "(Clone)";
                string result = name.Replace(stringToReplace, ""); // Kết quả: "Stone" [00:20:47]
    
                itemList.Add(result); [00:21:27]
            }
        }
    }
    ```
    

---

#### 4. Hoàn Thiện Script `CraftingSystem.cs`

Đây là nơi kết nối tất cả lại với nhau.

1. **Khai báo `Blueprint`:** Tạo một `Blueprint` cụ thể cho cái rìu (`Axe`).
    
    
    ```csharp
    public Blueprint axeBlueprint; // Khai báo blueprint
    
    void Start()
    {
        // Khởi tạo blueprint cho cái rìu
        axeBlueprint = new Blueprint("Axe", 2, "Stone", 3, "Stick", 3); [00:37:46]
    
        // ... (code gán nút bấm từ phần trước) ...
    
        // Gán sự kiện cho nút Craft Axe
        craftAxeButton.onClick.AddListener(delegate { CraftAnyItem(axeBlueprint); }); [00:39:02]
    }
    ```
    
2. **Hàm `CraftAnyItem` (Chế tạo):**
    
    - Đây là hàm chính được gọi khi nhấn nút "Craft".
        
    - Nó nhận vào một `Blueprint`.
        
    - Dựa trên `numOfRequirements`, nó gọi `InventorySystem.instance.RemoveItem` cho từng nguyên liệu [[41:30](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=2490)].
        
    - Sau đó, nó gọi `InventorySystem.instance.AddToInventory` để thêm vật phẩm đã chế tạo [[03:04](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=184)].
        
    - Cuối cùng, nó gọi `RecalculateList` (qua một Coroutine) và `RefreshNeededItems` để cập nhật lại UI.
        
    
    
    ```csharp
    public void CraftAnyItem(Blueprint blueprintToCraft) [00:39:09]
    {
        // Thêm vật phẩm đã chế tạo vào kho
        InventorySystem.instance.AddToInventory(blueprintToCraft.itemName); [00:03:04]
    
        // Trừ nguyên liệu
        if (blueprintToCraft.numOfRequirements == 1)
        {
            InventorySystem.instance.RemoveItem(blueprintToCraft.req1, blueprintToCraft.req1Amount);
        }
        else if (blueprintToCraft.numOfRequirements == 2)
        {
            InventorySystem.instance.RemoveItem(blueprintToCraft.req1, blueprintToCraft.req1Amount); [00:40:11]
            InventorySystem.instance.RemoveItem(blueprintToCraft.req2, blueprintToCraft.req2Amount);
        }
    
        // Bắt đầu Coroutine để tính toán lại kho đồ
        StartCoroutine(Calculate()); [00:50:52]
    
        // Cập nhật lại UI chế tạo
        RefreshNeededItems(); [00:05:28]
    }
    
    // Coroutine để đảm bảo RecalculateList chạy sau khi frame đã destroy xong
    IEnumerator Calculate() [00:50:26]
    {
        yield return new WaitForSeconds(0.1f); // Chờ 0.1 giây
        InventorySystem.instance.RecalculateList();
    }
    ```
    
3. **Hàm `RefreshNeededItems` (Cập nhật UI):**
    
    - Hàm này được gọi liên tục trong `Update()` (hoặc sau khi chế tạo) để kiểm tra kho đồ và cập nhật UI.
        
    - Nó đếm số lượng "Stone" và "Stick" (hoặc bất kỳ nguyên liệu nào) có trong `InventorySystem.instance.itemList` [[26:45](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=1605)].
        
    - Nó cập nhật các `Text` hiển thị yêu cầu (ví dụ: "3 Stone [1]", "3 Stick [0]").
        
    - **Quan trọng:** Nó kiểm tra xem người chơi có đủ nguyên liệu không. Nếu đủ, nó kích hoạt nút `craftAxeButton` (`SetActive(true)`). Nếu không, nó hủy kích hoạt (`SetActive(false)`) [[31:02](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=1862)].
        
    
    
    ```csharp
    // Nên được gọi trong Update() để UI luôn cập nhật
    void Update()
    {
        RefreshNeededItems();
        // ... (code đóng/mở cửa sổ) ...
    }
    
    public void RefreshNeededItems() [00:24:17]
    {
        int stoneCount = 0;
        int stickCount = 0;
    
        // Lấy danh sách item hiện tại từ Inventory
        inventoryItemList = InventorySystem.instance.itemList; [00:26:07]
    
        // Đếm số lượng nguyên liệu
        foreach (string itemName in inventoryItemList)
        {
            switch (itemName) [00:27:07]
            {
                case "Stone":
                    stoneCount++;
                    break;
                case "Stick":
                    stickCount++;
                    break;
            }
        }
    
        // Cập nhật Text hiển thị
        // (Lưu ý: Bạn cần gán axeReq1, axeReq2 trong Start() giống như craftAxeButton)
        axeReq1.text = "3 Stone [" + stoneCount + "]"; [00:29:24]
        axeReq2.text = "3 Stick [" + stickCount + "]"; [00:29:24]
    
        // Kiểm tra điều kiện và kích hoạt nút Craft
        if (stoneCount >= 3 && stickCount >= 3) [00:31:11]
        {
            craftAxeButton.gameObject.SetActive(true); [00:31:29]
        }
        else
        {
            craftAxeButton.gameObject.SetActive(false);
        }
    }
    ```
    

---

### Lưu Ý, Mẹo Hoặc Lỗi Thường Gặp

- **Lỗi `(Clone)`:** Vấn đề lớn nhất khi làm việc với prefab trong kho đồ là tên của chúng. Khi `Instantiate`, Unity tự động thêm `(Clone)` vào tên. Hàm `RemoveItem` phải so sánh với `name + "(Clone)"` [[11:50](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=710)], trong khi `RecalculateList` phải dùng `Replace()` để loại bỏ nó [[20:52](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=1252)].
    
- **Lỗi Duyệt Ngược:** Khi xóa item khỏi `slotList`, phải dùng vòng lặp `for` duyệt ngược (từ `Count - 1` về `0`). Nếu bạn duyệt xuôi (từ `0` đến `Count`), bạn sẽ gặp lỗi `IndexOutOfRangeException` vì danh sách bị thay đổi trong khi đang duyệt.
    
- **Hard-code:** Hệ thống `RefreshNeededItems` hiện tại đang "hard-code" (mã hóa cứng) [[24:24](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=1464)]. Tức là khi bạn thêm vật phẩm mới (ví dụ: Pickaxe), bạn phải vào script `RefreshNeededItems` và thêm logic đếm nguyên liệu, cập nhật Text, và kiểm tra điều kiện cho cái cuốc.
    
- **Coroutine:** Chúng ta dùng `StartCoroutine(Calculate())` [[50:52](http://www.youtube.com/watch?v=JJXNVS_-tGI&t=3052)] với độ trễ nhỏ (`WaitForSeconds(0.1f)`) trước khi gọi `RecalculateList`. Điều này để đảm bảo `Destroy()` trong `RemoveItem` đã thực sự hoàn thành trước khi chúng ta đếm lại các vật phẩm.
    

### Kết Luận / Gợi Ý Mở Rộng

Xin chúc mừng! Bạn đã lập trình thành công phần lõi của hệ thống chế tạo. Hệ thống bây giờ có thể kiểm tra kho đồ, hiển thị số lượng nguyên liệu, cho phép chế tạo khi đủ đồ, và cập nhật lại kho đồ một cách chính xác.

**Các bước tiếp theo để mở rộng:**

- **Thêm nhiều Blueprint:** Tạo thêm các `Blueprint` mới (Pickaxe, Sword...) và thêm logic kiểm tra cho chúng trong `RefreshNeededItems`.
    
- **Tối ưu `RefreshNeededItems`:** Thay vì dùng `switch case` bị hard-code, bạn có thể tạo một hệ thống linh hoạt hơn, đọc trực tiếp từ `Blueprint` để tự động kiểm tra và cập nhật UI.
    
- **Thêm danh mục:** Mở rộng UI để có nhiều danh mục (Tools, Weapons, Armor...) và lập trình các nút để chuyển đổi giữa chúng.