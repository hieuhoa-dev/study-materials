---
tags:
  - Doc
  - Unity
  - SurvialGame
---


Để bắt đầu tạo hệ thống Inventory trong Unity, bạn sẽ cần thực hiện các bước sau, bao gồm việc tạo giao diện người dùng (UI), thiết lập các ô chứa vật phẩm (slots), và triển khai chức năng kéo thả vật phẩm giữa các ô.

---

## 1. Tạo Giao diện Màn hình Inventory (UI)

Đầu tiên, bạn cần thiết lập một **Canvas** và một **Image** làm nền cho Inventory của mình.

1. **Tạo Canvas:** Nếu bạn chưa có, trong **Hierarchy**, nhấp chuột phải -> **UI** -> **Canvas**. Đây là thành phần gốc cho tất cả các phần tử UI của bạn [[00:58](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=58)].
    
2. **Tạo Inventory Screen:** Trong **Hierarchy**, nhấp chuột phải vào **Canvas** -> **UI** -> **Image**. Đổi tên GameObject này thành `Inventory Screen` [[01:10](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=70)].
    
3. **Thiết lập hình ảnh nền:**
    
    - Trong cửa sổ **Inspector** của `Inventory Screen`, tìm đến phần **Source Image**.
        
    - Bạn có thể sử dụng một asset UI miễn phí (ví dụ: "GUI Parts" từ Unity Asset Store) [[02:20](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=140)]. Kéo hình ảnh nền bạn muốn vào trường **Source Image**.
        
    - Điều chỉnh **Rect Transform** để đặt vị trí và kích thước của màn hình Inventory trên Canvas. Bạn có thể đặt nó sang một bên (ví dụ: bên phải) để có không gian cho các bảng UI khác (như bảng trang bị) [[03:33](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=213)].
        

---

## 2. Tạo Các Ô Chứa Vật phẩm (Item Slots)

Tiếp theo, bạn sẽ tạo các ô để chứa vật phẩm trong Inventory.

1. **Tạo một ô Slot mẫu:**
    
    - Trong **Hierarchy**, nhấp chuột phải vào `Inventory Screen` -> **UI** -> **Image**. Đổi tên thành `Slot` [[07:03](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=423)].
        
    - Kéo một hình ảnh khung viền (ví dụ: "Mini Frame One" từ gói GUI Parts) vào trường **Source Image** của `Slot` [[07:12](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=432)].
        
    - Điều chỉnh vị trí và kích thước của `Slot` để nó phù hợp với thiết kế Inventory của bạn [[07:23](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=443)].
        
2. **Nhân bản Slots:** Sao chép `Slot` này nhiều lần để tạo ra đủ số lượng ô bạn muốn (ví dụ: 21 ô như trong video) [[08:18](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=498)]. Sắp xếp chúng thành các hàng và cột.
    
3. **Đổi tên Slots:** Để dễ quản lý, bạn nên đổi tên các Slot thành `Slot 1`, `Slot 2`, v.v. [[09:38](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=578)].
    

---

## 3. Tạo Prefab Vật phẩm Trong Inventory (Inventory Item Prefab)

Khi người chơi nhặt một vật phẩm trong thế giới game, chúng ta sẽ không di chuyển model 3D đó vào Inventory, mà thay vào đó sẽ tạo ra một **phiên bản UI** của vật phẩm đó.

1. **Tạo Item UI mẫu:**
    
    - Trong **Hierarchy**, nhấp chuột phải vào `Slot` đầu tiên -> **UI** -> **Image**. Đổi tên thành `Stone_Inv` (hoặc tên vật phẩm của bạn) [[12:34](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=754)].
        
    - Kéo hình ảnh icon của vật phẩm (ví dụ: icon hòn đá) vào trường **Source Image**. Đảm bảo hình ảnh này đã được import dưới dạng **Sprite (2D and UI)** [[13:51](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=831)].
        
    - Điều chỉnh kích thước của `Stone_Inv` để nó nằm gọn trong `Slot` [[14:14](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=854)].
        
2. **Tạo Prefab UI:**
    
    - Tạo một thư mục mới trong **Project** của bạn, ví dụ: `InventoryItems` [[16:20](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=980)].
        
    - Kéo GameObject `Stone_Inv` từ **Hierarchy** vào thư mục `InventoryItems` để tạo Prefab UI của vật phẩm.
        

---

## 4. Triển khai Chức năng Kéo & Thả (Drag & Drop)

Chức năng kéo thả là cốt lõi của Inventory, cho phép người chơi di chuyển vật phẩm giữa các ô. Bạn sẽ cần hai script chính: `DragDrop.cs` và `ItemSlot.cs`.

#### 4.1. Script `DragDrop.cs`

Script này sẽ được gắn vào các Prefab vật phẩm trong Inventory (ví dụ: `Stone_Inv`) để xử lý hành vi kéo và thả.

1. **Tạo Script:** Tạo một script C# mới tên là `DragDrop.cs` trong thư mục `Scripts`.
    
2. **Nội dung Script:**
    
    
    ```csharp
    using UnityEngine;
    using UnityEngine.EventSystems; // Import thư viện EventSystems
    
    public class DragDrop : MonoBehaviour, IBeginDragHandler, IEndDragHandler, IDragHandler
    {
        [HideInInspector] public Transform parentAfterDrag; // Tham chiếu đến parent mới sau khi kéo
        [HideInInspector] public static GameObject itemBeingDragged; // Vật phẩm đang được kéo (static để các slot khác truy cập)
    
        private RectTransform rectTransform;
        private CanvasGroup canvasGroup;
        private Vector3 startPosition;
        private Transform startParent;
    
        void Awake()
        {
            rectTransform = GetComponent<RectTransform>();
            canvasGroup = GetComponent<CanvasGroup>();
            // Thêm CanvasGroup vào Prefab UI của vật phẩm (ví dụ: Stone_Inv) trong Inspector [00:20:14]
            // Để điều khiển alpha và chặn Raycast
        }
    
        public void OnBeginDrag(PointerEventData eventData) // [00:18:48]
        {
            Debug.Log("OnBeginDrag");
            itemBeingDragged = gameObject; // Đặt vật phẩm đang kéo là chính nó
    
            startPosition = transform.position; // Lưu vị trí ban đầu
            startParent = transform.parent; // Lưu parent ban đầu
            transform.SetParent(transform.root); // Đặt parent là root Canvas để vật phẩm hiển thị trên mọi thứ [00:23:53]
    
            canvasGroup.alpha = 0.6f; // Làm mờ vật phẩm đang kéo [00:22:11]
            canvasGroup.blocksRaycasts = false; // Không chặn Raycast để có thể thả vào slot bên dưới [00:22:28]
        }
    
        public void OnDrag(PointerEventData eventData) // [00:18:48]
        {
            rectTransform.anchoredPosition += eventData.delta / transform.root.GetComponent<Canvas>().scaleFactor; // Di chuyển vật phẩm theo chuột [00:26:09]
        }
    
        public void OnEndDrag(PointerEventData eventData) // [00:18:48]
        {
            Debug.Log("OnEndDrag");
            itemBeingDragged = null; // Không còn vật phẩm nào đang được kéo
    
            canvasGroup.alpha = 1f; // Trả lại độ trong suốt bình thường [00:32:11]
            canvasGroup.blocksRaycasts = true; // Chặn Raycast trở lại [00:32:21]
    
            // Nếu vật phẩm không được thả vào một slot hợp lệ, trả về vị trí và parent ban đầu [00:30:46]
            if (transform.parent == startParent || transform.parent == transform.root) // Thêm kiểm tra transform.parent == transform.root
            {
                transform.position = startPosition;
                transform.SetParent(startParent);
            }
            // else: Parent đã được thay đổi bởi ItemSlot script
        }
    }
    ```
    
3. **Gán Script và Cấu hình:**
    
    - Kéo script `DragDrop.cs` vào Prefab `Stone_Inv` [[16:35](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=995)].
        
    - **Thêm Canvas Group:** Trong **Inspector** của Prefab `Stone_Inv`, nhấp vào **Add Component** và tìm `Canvas Group` [[20:14](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=1214)]. Giữ nguyên các giá trị mặc định.
        

#### 4.2. Script `ItemSlot.cs`

Script này sẽ được gắn vào tất cả các ô `Slot` trong Inventory để xử lý việc nhận vật phẩm được thả vào.

1. **Tạo Script:** Tạo một script C# mới tên là `ItemSlot.cs` trong thư mục `Scripts`.
    
2. **Nội dung Script:**
    
    ```csharp
    using UnityEngine;
    using UnityEngine.EventSystems;
    
    public class ItemSlot : MonoBehaviour, IDropHandler // Import IDropHandler
    {
        public GameObject Item // Property để kiểm tra xem slot có vật phẩm không [00:34:05]
        {
            get
            {
                if (transform.childCount > 0)
                {
                    return transform.GetChild(0).gameObject;
                }
                return null;
            }
        }
    
        public void OnDrop(PointerEventData eventData) // [00:33:16]
        {
            if (DragDrop.itemBeingDragged != null) // Nếu có vật phẩm đang được kéo
            {
                if (Item == null) // Nếu slot trống
                {
                    // Đặt vật phẩm đang kéo làm con của slot này
                    DragDrop.itemBeingDragged.transform.SetParent(transform); [00:35:38]
                    // Đặt lại vị trí của vật phẩm về giữa slot
                    DragDrop.itemBeingDragged.GetComponent<RectTransform>().localPosition = Vector3.zero; [00:35:57]
                }
                else // Nếu slot đã có vật phẩm, thực hiện hoán đổi (hoặc không cho phép thả)
                {
                    // Logic hoán đổi vật phẩm giữa các slot:
                    // Lưu parent cũ của vật phẩm đang kéo
                    Transform oldParentOfBeingDragged = DragDrop.itemBeingDragged.GetComponent<DragDrop>().parentAfterDrag;
    
                    // Đặt vật phẩm trong slot hiện tại vào parent cũ của vật phẩm đang kéo
                    Item.transform.SetParent(oldParentOfBeingDragged);
                    Item.GetComponent<RectTransform>().localPosition = Vector3.zero;
    
                    // Đặt vật phẩm đang kéo vào slot hiện tại
                    DragDrop.itemBeingDragged.transform.SetParent(transform);
                    DragDrop.itemBeingDragged.GetComponent<RectTransform>().localPosition = Vector3.zero;
                }
            }
        }
    }
    ```
    
3. **Gán Script:** Kéo script `ItemSlot.cs` vào **tất cả các GameObject `Slot`** trong Inventory của bạn [[17:31](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=1051)].
    

---

## 5. Tạo Hệ thống Quản lý Inventory (Inventory System Manager)

Để mở/đóng Inventory và quản lý trạng thái chuột, bạn cần một script quản lý tổng thể.

#### 5.1. Script `InventorySystem.cs`

1. **Tạo Script:** Tạo một script C# mới tên là `InventorySystem.cs` trong thư mục `Scripts`.
    
2. **Nội dung Script:**
    
    ```csharp
    using UnityEngine;
    
    public class InventorySystem : MonoBehaviour
    {
        public static InventorySystem Instance; // Singleton cho InventorySystem [00:43:01]
    
        public GameObject inventoryScreenUI; // Tham chiếu đến Inventory Screen UI GameObject [00:42:21]
        public bool isInventoryOpen = false; // Trạng thái Inventory [00:43:17]
    
        void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject);
            }
            else
            {
                Instance = this;
            }
        }
    
        void Start()
        {
            inventoryScreenUI.SetActive(false); // Đảm bảo Inventory đóng khi bắt đầu game [00:43:32]
        }
    
        void Update()
        {
            if (Input.GetKeyDown(KeyCode.I)) // Nhấn phím 'I' để mở/đóng [00:43:48]
            {
                ToggleInventory();
            }
        }
    
        public void ToggleInventory()
        {
            isInventoryOpen = !isInventoryOpen; // Đảo ngược trạng thái
    
            inventoryScreenUI.SetActive(isInventoryOpen); // Kích hoạt/Vô hiệu hóa UI
    
            if (isInventoryOpen) // Nếu Inventory mở
            {
                Cursor.lockState = CursorLockMode.None; // Mở khóa chuột [00:46:40]
                Cursor.visible = true;
            }
            else // Nếu Inventory đóng
            {
                Cursor.lockState = CursorLockMode.Locked; // Khóa chuột vào giữa màn hình [00:46:54]
                Cursor.visible = false;
            }
        }
    }
    ```
    
3. **Gán Script và Cấu hình:**
    
    - Tạo một GameObject rỗng trong **Hierarchy** và đổi tên thành `Inventory System` [[42:08](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=2528)].
        
    - Kéo script `InventorySystem.cs` vào GameObject `Inventory System`.
        
    - Kéo GameObject `Inventory Screen` (mà bạn đã tạo ở bước 1) vào trường `Inventory Screen UI` trong **Inspector** của `Inventory System` [[42:29](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=2549)].
        
    - Đảm bảo `Inventory System` được bật, và `Inventory Screen` bị tắt khi bạn khởi động game.
        

#### 5.2. Cập nhật Mouse Movement Script [[47:32](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=2852)]

Để tránh việc camera vẫn di chuyển khi Inventory đang mở, bạn cần sửa đổi script điều khiển chuyển động chuột của người chơi.

1. Mở script điều khiển chuyển động chuột của Player (ví dụ: `MouseMovement.cs` từ các phần trước).
    
2. Thêm điều kiện kiểm tra trạng thái Inventory vào phương thức `Update()` của script này.
    

    
    ```csharp
    // Trong script MouseMovement.cs của Player (hoặc tương tự) -> Update()
    void Update()
    {
        // Chỉ cho phép di chuyển chuột camera nếu Inventory không mở [00:48:03]
        if (!InventorySystem.Instance.isInventoryOpen)
        {
            // (Tất cả code xử lý Input chuột để xoay camera của bạn)
            // Ví dụ:
            // float mouseX = Input.GetAxis("Mouse X") * mouseSensitivity * Time.deltaTime;
            // float mouseY = Input.GetAxis("Mouse Y") * mouseSensitivity * Time.deltaTime;
            // ...
        }
    }
    ```
    
    **Lưu ý:** Đảm bảo biến `isInventoryOpen` trong `InventorySystem.cs` là `public` để script `MouseMovement.cs` có thể truy cập được [[49:14](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=2954)].
    

---

## 6. Liên kết Item Pickup với Inventory [[52:16](http://www.youtube.com/watch?v=fxToPMQ4_0A&t=3136)]

Cuối cùng, chúng ta cần thay đổi hành vi nhặt vật phẩm để vật phẩm biến mất khỏi thế giới và xuất hiện trong Inventory.

1. Mở script `Interactable.cs` (từ phần trước).
    
2. Trong phương thức `Update()`, thay thế dòng `Destroy(gameObject);` bằng logic tạo ra một phiên bản UI của vật phẩm trong Inventory.
    
    
    ```csharp
    // Trong Interactable.cs -> Update()
    void Update()
    {
        if (playerInRange && SelectionManager.Instance.OnTarget)
        {
            if (Input.GetMouseButtonDown(0))
            {
                // Thay thế Debug.Log và Destroy bằng logic thêm vào Inventory
                AddItemToInventory(itemName); // Ví dụ, gọi một hàm để thêm vào Inventory
    
                Destroy(gameObject); // Vẫn hủy vật thể 3D trong thế giới game
            }
        }
    }
    
    // Một hàm ví dụ để thêm vật phẩm vào Inventory
    void AddItemToInventory(string itemNameToAdd)
    {
        // Giả sử bạn có một danh sách các Prefab UI vật phẩm để khởi tạo
        // (Bạn cần thiết lập một cách để liên kết tên vật phẩm với Prefab UI tương ứng)
        // Ví dụ đơn giản:
        GameObject itemUIPrefab = Resources.Load<GameObject>("InventoryItems/" + itemNameToAdd + "_Inv"); // Load từ thư mục Resources
    
        if (itemUIPrefab != null)
        {
            // Tìm một slot trống trong Inventory
            for (int i = 0; i < InventorySystem.Instance.inventoryScreenUI.transform.childCount; i++)
            {
                Transform slot = InventorySystem.Instance.inventoryScreenUI.transform.GetChild(i);
                ItemSlot itemSlot = slot.GetComponent<ItemSlot>();
    
                if (itemSlot != null && itemSlot.Item == null) // Nếu tìm thấy slot trống
                {
                    GameObject newItemUI = Instantiate(itemUIPrefab, slot); // Tạo vật phẩm UI bên trong slot
                    newItemUI.GetComponent<RectTransform>().localPosition = Vector3.zero; // Căn giữa
                    Debug.Log("Vật phẩm " + itemNameToAdd + " đã được thêm vào Inventory!");
                    return; // Thoát sau khi thêm
                }
            }
            Debug.LogWarning("Không còn chỗ trống trong Inventory!");
        }
        else
        {
            Debug.LogError("Không tìm thấy Prefab UI cho vật phẩm: " + itemNameToAdd);
        }
    }
    ```
    
    **Lưu ý:**
    
    - Bạn cần tạo một thư mục `Resources` trong **Assets** và đặt tất cả các Prefab UI vật phẩm (ví dụ: `Stone_Inv`) vào đó để có thể `Resources.Load()` chúng.
        
    - Logic `AddItemToInventory` này là một ví dụ đơn giản. Trong game thực tế, bạn sẽ muốn quản lý các Prefab UI này một cách có tổ chức hơn (ví dụ: bằng cách sử dụng Scriptable Objects hoặc một `ItemDatabase`).
        

---

Bằng cách hoàn thành các bước trên, bạn sẽ có một hệ thống Inventory cơ bản với UI, các ô chứa, chức năng kéo thả và khả năng nhặt vật phẩm từ thế giới game vào Inventory.