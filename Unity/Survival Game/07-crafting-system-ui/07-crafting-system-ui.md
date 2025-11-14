---
tags:
  - Doc
  - Unity
  - SurvialGame
---

Chào bạn,

Dưới đây là tài liệu hướng dẫn kỹ thuật dựa trên video bạn đã cung cấp, được biên soạn theo phong cách của một chuyên gia Unity và technical writer, tập trung vào sự rõ ràng và đơn giản cho người mới bắt đầu.

---

## Hướng Dẫn Unity: Xây Dựng Giao Diện (UI) Cho Hệ Thống Chế Tạo (Crafting)

### Giới Thiệu Ngắn Gọn

Chào mừng các bạn đến với bài hướng dẫn xây dựng hệ thống chế tạo (crafting) trong Unity. Trong phần này, chúng ta sẽ tập trung vào việc thiết kế và cài đặt giao diện người dùng (UI) cho hệ thống chế tạo. Đây là bước nền tảng, cho phép người chơi thấy và tương tác với các công thức chế tạo trong game sinh tồn 3D của chúng ta.

### Mục Tiêu Của Bài Hướng Dẫn

Sau khi hoàn thành bài này, bạn sẽ có thể:

- Thiết kế một màn hình UI chính cho hệ thống chế tạo.
    
- Tạo các nút (button) để phân loại công thức (ví dụ: Tools, Weapons).
    
- Thiết kế một màn hình con cho từng loại, hiển thị các vật phẩm có thể chế tạo.
    
- Thiết lập UI cho một vật phẩm cụ thể, bao gồm tên, icon, nguyên liệu yêu cầu và nút "Craft".
    
- Viết script C# cơ bản để quản lý việc đóng/mở các màn hình UI này và liên kết các nút bấm.
    

### Các Bước Thực Hiện Chi Tiết

Chúng ta sẽ chia quy trình thành hai phần chính: **Thiết lập UI trong Editor** và **Viết Script Điều Khiển**.

#### 1. Thiết Lập Giao Diện (UI)

Chúng ta sẽ tạo 2 màn hình chính: `CraftingScreen` (hiển thị các danh mục) và `ToolsCategoryScreen` (hiển thị các vật phẩm trong danh mục "Tools").

**A. Màn Hình Chế Tạo Chính (`CraftingScreen`)**

1. Trong cửa sổ Hierarchy, chuột phải vào **Canvas** của bạn > **UI** > **Image**. Đổi tên nó thành `CraftingScreen`.
    
2. Điều chỉnh kích thước (Rect Transform) và gán một Sprite làm nền (background) cho màn hình này [[05:19](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=319)].
    
3. Chuột phải vào `CraftingScreen` > **UI** > **Text**. Đổi tên thành `Title`.
    
4. Ghi "Crafting" vào trường Text. Điều chỉnh vị trí (neo vào trên cùng), cỡ chữ, màu sắc và font chữ cho đẹp mắt [[06:55](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=415)].
    
5. Chuột phải vào `CraftingScreen` > **UI** > **Button**. Đổi tên thành `Tools Button`. Đây sẽ là nút danh mục "Tools" [[08:36](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=516)].
    
6. Chỉnh kích thước nút (ví dụ: 160x160) và gán Sprite nền cho nút [[08:36](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=516)].
    
7. Bên trong `Tools Button`, chọn đối tượng **Text** con. Kéo nó ra ngoài (vẫn là con của `Tools Button`) để đặt _bên dưới_ nút. Đổi text thành "Tools" và tùy chỉnh font/màu sắc [[09:09](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=549)].
    
8. Chuột phải vào `Tools Button` > **UI** > **Image**. Đặt tên là `Icon`. Gán một sprite (ví dụ: hình cái búa) vào đây để làm icon cho nút [[09:49](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=589)].
    

**B. Màn Hình Danh Mục (`ToolsCategoryScreen`)**

1. Để đảm bảo kích thước đồng nhất, hãy **nhân bản** (Duplicate - Ctrl+D) đối tượng `CraftingScreen` và đổi tên bản sao thành `ToolsCategoryScreen` [[12:32](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=752)].
    
2. Tắt (disable) `CraftingScreen` đi để chúng ta làm việc với màn hình mới.
    
3. Trên `ToolsCategoryScreen`, thay đổi `Title` Text thành "Tools" [[13:22](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=802)].
    
4. Xóa `Tools Button` (vì chúng ta không cần nó ở màn hình này) [[13:22](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=802)].
    

**C. Giao Diện Vật Phẩm (Ví dụ: "Axe" - Cái Rìu)**

1. Chuột phải vào `ToolsCategoryScreen` > **UI** > **Image**. Đổi tên thành `Axe`. Đây sẽ là khung chứa thông tin cho vật phẩm "Rìu" [[13:32](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=812)].
    
2. Chỉnh kích thước và gán Sprite nền cho khung `Axe` [[14:21](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=861)].
    
3. Thêm các thành phần con sau vào bên trong `Axe`:
    
    - **UI > Image** (tên `Icon`): Hiển thị hình ảnh của cái rìu [[15:27](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=927)].
        
    - **UI > Text** (tên `ItemName`): Hiển thị tên "Axe" [[15:52](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=952)].
        
    - **UI > Text** (tên `Rec 1`): Hiển thị nguyên liệu 1 (ví dụ: "3 Stone") [[16:59](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1019)].
        
    - **UI > Text** (tên `Rec 2`): Hiển thị nguyên liệu 2 (ví dụ: "3 Stick") [[16:59](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1019)].
        
    - **UI > Button** (tên `Button`): Nút "Craft" [[20:25](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1225)].
        
4. Tùy chỉnh vị trí, font chữ, màu sắc cho các thành phần trên.
    
5. **Quan trọng:** Tắt (disable) đối tượng `Button` (nút Craft) [[23:10](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1390)]. Chúng ta sẽ kích hoạt nó bằng code sau này khi người chơi có đủ nguyên liệu.
    

Cuối cùng, hãy tắt cả `ToolsCategoryScreen`. Giao diện của chúng ta đã sẵn sàng.

#### 2. Viết Script Điều Khiển (`CraftingSystem.cs`)

Bây giờ, chúng ta sẽ viết code để quản lý việc đóng/mở các UI này.

1. Tạo một GameObject rỗng (Empty GameObject) trong Hierarchy, đặt tên là `CraftingSystem` [[24:16](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1456)].
    
2. Tạo một script C# mới tên `CraftingSystem` và kéo thả nó vào GameObject `CraftingSystem` [[24:21](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1461)].
    
3. Mở script `CraftingSystem` và thêm code sau:
    


```csharp
using UnityEngine;
using UnityEngine.UI; // Cần thiết để làm việc với Button và Text

public class CraftingSystem : MonoBehaviour
{
    // Singleton pattern
    public static CraftingSystem instance;

    // Biến tham chiếu tới các đối tượng UI
    public GameObject craftingScreenUI;
    public GameObject toolScreenUI;
    public bool isOpen; // Trạng thái đóng/mở

    // Tham chiếu tới các nút và text
    private Button toolsBtn;
    public Button craftAxeButton; // Public để gán trong video, nên là private
    public Text axeReq1;           // Public để gán trong video, nên là private
    public Text axeReq2;           // Public để gán trong video, nên là private

    private void Awake()
    {
        // Cài đặt Singleton
        if (instance != null && instance != this)
        {
            Destroy(this.gameObject);
        }
        else
        {
            instance = this;
        }
    }

    void Start()
    {
        isOpen = false; // Ban đầu, cửa sổ chế tạo đóng

        // Tìm và gán các thành phần UI bằng code
        // Lưu ý: Tên "Tools Button" phải khớp chính xác với tên trong Hierarchy
        toolsBtn = craftingScreenUI.transform.Find("Tools Button").GetComponent<Button>();
        
        // Thêm sự kiện click cho nút Tools
        toolsBtn.onClick.AddListener(delegate { OpenToolsCategory(); }); [00:32:17]

        // Tìm và gán các thành phần của vật phẩm "Axe"
        axeReq1 = toolScreenUI.transform.Find("Axe/Rec 1").GetComponent<Text>(); [00:40:00]
        axeReq2 = toolScreenUI.transform.Find("Axe/Rec 2").GetComponent<Text>();
        craftAxeButton = toolScreenUI.transform.Find("Axe/Button").GetComponent<Button>(); [00:41:14]

        // Thêm sự kiện click cho nút Craft (sẽ hoàn thiện ở phần sau)
        // craftAxeButton.onClick.AddListener(delegate { CraftAnyItem(blueprint); }); [00:42:01]
    }

    void Update()
    {
        // Logic đóng/mở màn hình chế tạo
        // (Tương tự như script InventorySystem)
        if (Input.GetKeyDown(KeyCode.C)) // Sử dụng phím 'C' [00:35:48]
        {
            if (isOpen)
            {
                // Đóng
                craftingScreenUI.SetActive(false);
                toolScreenUI.SetActive(false); // Đóng cả màn hình con [00:36:39]
                isOpen = false;
                Cursor.lockState = CursorLockMode.Locked;
                Cursor.visible = false;
            }
            else
            {
                // Mở
                craftingScreenUI.SetActive(true);
                isOpen = true;
                Cursor.lockState = CursorLockMode.None;
                Cursor.visible = true;
            }
        }
    }

    // Hàm được gọi khi nhấn nút Tools
    private void OpenToolsCategory()
    {
        craftingScreenUI.SetActive(false); // Tắt màn hình chính
        toolScreenUI.SetActive(true);      // Bật màn hình Tools [00:33:08]
    }

    // (Hàm này sẽ được phát triển ở phần sau)
    // public void CraftAnyItem(Blueprint blueprint)
    // {
    //    // Logic chế tạo...
    // }
}
```

#### 3. Kết Nối Trong Unity Editor

1. Chọn GameObject `CraftingSystem` trong Hierarchy.
    
2. Trên component `CraftingSystem (Script)`, bạn sẽ thấy 2 trường (slot) public:
    
    - Kéo GameObject `CraftingScreen` từ Hierarchy vào slot `Crafting Screen UI` [[34:30](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=2070)].
        
    - Kéo GameObject `ToolsCategoryScreen` vào slot `Tool Screen UI` [[34:30](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=2070)].
        

#### 4. (Tùy chọn) Cập Nhật `MouseMovement` Script

Để ngăn camera xoay khi đang mở UI chế tạo, bạn cần cập nhật script điều khiển chuột (ví dụ: `MouseMovement.cs`):

Tìm đến dòng code điều khiển camera và thêm điều kiện kiểm tra `CraftingSystem.instance.isOpen`:


```csharp
// Trong script MouseMovement.cs
void Update()
{
    // Chỉ xoay camera khi cả Inventory VÀ Crafting đều đang đóng
    if (!InventorySystem.instance.isOpen && !CraftingSystem.instance.isOpen) [00:37:00]
    {
        // Code xoay camera của bạn (ví dụ: mouseX, mouseY...)
    }
}
```

### Lưu Ý, Mẹo Hoặc Lỗi Thường Gặp

- **Lỗi Tìm Kiếm (`Find`):** Hàm `transform.Find()` rất nhạy cảm với tên. Nếu bạn đặt tên GameObject trong Hierarchy (ví dụ: "Tools Button") khác với tên trong code (`"Tools Button"`), script sẽ báo lỗi "Null Reference Exception". Hãy đảm bảo chúng khớp nhau 100%.
    
- **Bug Nhặt Đồ (Fix):** Video bắt đầu bằng việc sửa một lỗi [[00:07](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=7)]: khi nhặt 1 item, các item khác ở gần cũng bị nhặt theo. Cách sửa là thêm một biến `GameObject selectedObject` vào `SelectionManager`. Khi raycast trúng, gán `selectedObject` [[01:44](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=104)]. Sau đó, trong script `Interactable` của item, chỉ cho phép nhặt nếu `SelectionManager.instance.selectedObject == this.gameObject` [[02:15](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=135)].
    
- **Singleton:** Chúng ta dùng "Singleton Pattern" để có thể truy cập `CraftingSystem.instance` từ bất kỳ script nào khác (như `MouseMovement`), mà không cần gán tham chiếu thủ công.
    
- **Tái Sử Dụng:** Bạn chỉ cần thiết kế UI cho 1 vật phẩm (`Axe`). Để thêm các vật phẩm khác (như cuốc, kiếm...), bạn chỉ cần nhân bản (Duplicate) GameObject `Axe` và thay đổi tên, icon, và nguyên liệu [[22:09](http://www.youtube.com/watch?v=fxyt35_Bh-M&t=1329)].
    

### Kết Luận / Gợi Ý Mở Rộng

Bạn đã hoàn thành việc xây dựng toàn bộ cấu trúc UI cho hệ thống chế tạo. Chúng ta đã có các màn hình, các nút bấm và script cơ bản để điều hướng qua lại giữa chúng.

Ở các bước tiếp theo (không có trong video này), bạn sẽ cần:

1. Tạo một class `Blueprint` để lưu trữ công thức (tên vật phẩm, nguyên liệu yêu cầu).
    
2. Hoàn thiện hàm `CraftAnyItem()` để thực sự tạo ra vật phẩm.
    
3. Kết nối với `InventorySystem` để:
    
    - Kiểm tra xem người chơi có đủ nguyên liệu không.
        
    - Trừ nguyên liệu sau khi chế tạo.
        
    - Thêm vật phẩm đã chế tạo vào kho đồ.
        
4. Cập nhật UI (`axeReq1`, `axeReq2`) để hiển thị số lượng nguyên liệu người chơi đang có (ví dụ: "0/3 Stone").
    

Chúc bạn thành công!