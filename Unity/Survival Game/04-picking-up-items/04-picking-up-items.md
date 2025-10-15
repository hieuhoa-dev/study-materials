---
tags:
  - Doc
  - Unity
  - SurvialGame
---

## Giới thiệu

Chào mừng bạn trở lại với series hướng dẫn làm game sinh tồn 3D trong Unity! Ở phần 4 này, chúng ta sẽ tiếp tục phát triển tính năng tương tác bằng cách cho phép người chơi nhặt vật phẩm và bắt đầu xây dựng hệ thống Inventory cơ bản. Ngoài ra, chúng ta cũng sẽ khắc phục một số lỗi nhỏ từ các phần trước để trải nghiệm game mượt mà hơn.

---

Mục tiêu của bài hướng dẫn

Sau khi hoàn thành bài hướng dẫn này, bạn sẽ có thể:

- Khắc phục lỗi AI sinh vật xoay bất thường khi chờ.
    
- Sửa lỗi UI thông tin tương tác không biến mất khi nhìn lên trời.
    
- Thiết lập **phạm vi nhặt vật phẩm** cho từng vật thể.
    
- Tạo tính năng **nhặt vật phẩm** bằng cách click chuột và hủy vật thể khỏi Scene.
    
- Đảm bảo việc nhặt vật phẩm chỉ xảy ra khi con trỏ đang ở trên vật thể và người chơi trong phạm vi tương tác.
    

---

Các bước thực hiện chi tiết

### 1. Khắc phục lỗi và cải thiện hệ thống

Trước khi đi vào việc nhặt vật phẩm, chúng ta sẽ sửa một số lỗi nhỏ từ phần trước để tối ưu hóa trải nghiệm người dùng.

#### 1.1. Sửa lỗi AI sinh vật xoay bất thường [[03:34](http://www.youtube.com/watch?v=ElA_-dnAkak&t=214)]

Lỗi này xảy ra khi các sinh vật AI dừng lại và xoay ngẫu nhiên. Để khắc phục:

1. Mở **Prefab** của sinh vật (ví dụ: thỏ trắng).
    
2. Trong **Inspector**, tìm đến component **Rigidbody**.
    
3. Mở phần **Constraints**.
    
4. Tích chọn Freeze Rotation cho trục X và Z. Giữ nguyên trục Y để sinh vật có thể xoay trái phải.
    
    *
    

#### 1.2. Sửa lỗi UI thông tin tương tác không biến mất khi nhìn lên trời [[04:37](http://www.youtube.com/watch?v=ElA_-dnAkak&t=277)]

UI thông tin vật thể (ví dụ: "Cây") vẫn hiển thị khi người chơi di chuyển tầm nhìn lên trời mà không trúng vật thể nào.

1. Mở script `SelectionManager.cs`.
    
2. Tìm phương thức `Update()`.
    
3. Thêm một khối `else` cho câu lệnh `if (Physics.Raycast(ray, out hit))` chính. Khối `else` này sẽ xử lý trường hợp Raycast không trúng bất kỳ vật thể nào.
    
```csharp
    // Trong SelectionManager.cs -> Update()
    void Update()
    {
        RaycastHit hit;
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
    
        if (Physics.Raycast(ray, out hit)) // Nếu Raycast trúng cái gì đó
        {
            // ... (Code hiện tại để kiểm tra Interactable và hiển thị UI) ...
            if (hit.transform.GetComponent<Interactable>() != null)
            {
                Interactable interactableObject = hit.transform.GetComponent<Interactable>();
                // Cập nhật giá trị OnTarget
                SelectionManager.Instance.OnTarget = true; // Sẽ được khai báo ở bước 1.4
    
                interactionText.text = interactableObject.GetItemName();
                interactionInfoUI.SetActive(true);
            }
            else
            {
                // Raycast trúng vật thể nhưng vật thể đó không có script Interactable
                interactionInfoUI.SetActive(false);
                SelectionManager.Instance.OnTarget = false; // Sẽ được khai báo ở bước 1.4
            }
        }
        else // Nếu Raycast không trúng bất kỳ cái gì (như nhìn lên trời) [00:06:50]
        {
            interactionInfoUI.SetActive(false);
            SelectionManager.Instance.OnTarget = false; // Sẽ được khai báo ở bước 1.4
        }
    }
```
    

#### 1.3. Bỏ qua Collider dạng Trigger cho Raycast [[20:25](http://www.youtube.com/watch?v=ElA_-dnAkak&t=1225)]

Khi một vật thể có hai Collider (một Collider vật lý và một Collider dạng Trigger cho phạm vi tương tác), Raycast có thể bị lỗi khi nhìn vào vùng Trigger. Để khắc phục:

1. Đi tới **Edit** -> **Project Settings**.
    
2. Chọn mục **Physics** (hoặc Physics 2D nếu bạn làm game 2D).
    
3. Bỏ chọn tùy chọn **Queries Hit Triggers**. Điều này sẽ làm cho Raycast bỏ qua các Collider được đánh dấu là Trigger.
    

#### 1.4. Chuyển SelectionManager thành Singleton [[28:11](http://www.youtube.com/watch?v=ElA_-dnAkak&t=1691)]

Để các script khác có thể dễ dàng truy cập vào `SelectionManager` và trạng thái của nó (ví dụ: `OnTarget`), chúng ta sẽ biến nó thành một Singleton.

1. Mở script `SelectionManager.cs`.
    
2. Thêm biến `public static SelectionManager Instance;` và phương thức `Awake()`:
    
   ```csharp
    // Trong SelectionManager.cs
    using UnityEngine;
    using TMPro;
    
    public class SelectionManager : MonoBehaviour
    {
        public static SelectionManager Instance; // Singleton instance
    
        public GameObject interactionInfoUI;
        private TextMeshProUGUI interactionText;
        public bool OnTarget; // Biến mới để kiểm tra con trỏ có trên vật thể mục tiêu không
    
        void Awake() // [00:29:10]
        {
            if (Instance != null && Instance != this)
            {
                Destroy(gameObject); // Đảm bảo chỉ có một instance
            }
            else
            {
                Instance = this;
            }
            // Optional: Để Inspector gọn gàng hơn
            // DontDestroyOnLoad(gameObject);
        }
        // ... (Phần còn lại của script Update() và Start()) ...
    }
	```
    
3. Cập nhật biến `OnTarget` trong phương thức `Update()` của `SelectionManager`:
    
    ```csharp
    // Trong SelectionManager.cs -> Update()
    void Update()
    {
        RaycastHit hit;
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
    
        if (Physics.Raycast(ray, out hit))
        {
            Interactable interactableObject = hit.transform.GetComponent<Interactable>();
            if (interactableObject != null) // Nếu Raycast trúng vật thể có script Interactable
            {
                OnTarget = true; // Con trỏ đang trên vật thể mục tiêu
                interactionText.text = interactableObject.GetItemName();
                if (interactableObject.playerInRange) // [00:18:18] Chỉ hiện UI nếu trong phạm vi
                {
                    interactionInfoUI.SetActive(true);
                } else {
                    interactionInfoUI.SetActive(false);
                }
            }
            else // Raycast trúng vật thể nhưng vật thể đó không có script Interactable
            {
                OnTarget = false;
                interactionInfoUI.SetActive(false);
            }
        }
        else // Raycast không trúng gì
        {
            OnTarget = false;
            interactionInfoUI.SetActive(false);
        }
    }
    ```
    

---

### 2. Thiết lập vật phẩm có thể nhặt (Pickable Item)

Chúng ta sẽ tạo một vật phẩm mẫu (ví dụ: một hòn đá) và cấu hình để người chơi có thể nhặt nó.

1. **Thêm vật phẩm vào Scene:**
    
    - Import một model vật phẩm (ví dụ: Rock, Stone) vào Unity. (Video sử dụng asset "Rock Collection Semi-Realistic") [[08:49](http://www.youtube.com/watch?v=ElA_-dnAkak&t=529)].
        
    - Tạo **Prefab** cho vật phẩm này.
        
    - Kéo Prefab vào Scene.
        
2. **Cấu hình Prefab vật phẩm:**
    
    - Chọn Prefab vật phẩm.
        
    - Thêm component **Rigidbody** vào Prefab để vật phẩm có thể chịu tác động vật lý (ví dụ: rơi xuống đất).
        
    - Thêm component **Box Collider** (hoặc Mesh Collider) cho va chạm vật lý. Đảm bảo đây là collider "vật lý", không phải Trigger.
        
    - Thêm một **Box Collider** nữa, đánh dấu **Is Trigger** là `true`. Collider này sẽ tạo ra một vùng phạm vi tương tác xung quanh vật phẩm.
        
        - Chỉnh sửa kích thước của Collider Trigger này lớn hơn Collider vật lý để tạo ra một "phạm vi nhặt" [[15:10](http://www.youtube.com/watch?v=ElA_-dnAkak&t=910)]. Ví dụ: đặt kích thước X, Z là `60, 60`.
            
    - Gán script `Interactable.cs` vào Prefab.
        
    - Trong script `Interactable` của Prefab, nhập `Item Name` (ví dụ: "Đá").
        

---

### 3. Cập nhật script `Interactable.cs` cho tính năng nhặt vật phẩm

Chúng ta sẽ thêm logic vào script `Interactable` để kiểm tra khi người chơi ở trong phạm vi và nhấp chuột để nhặt vật phẩm.

1. Mở script `Interactable.cs`.
    
2. Thêm biến `public bool playerInRange;` để kiểm tra người chơi có trong phạm vi không.
    
3. Thêm các phương thức `OnTriggerEnter()` và `OnTriggerExit()` để theo dõi khi người chơi vào/ra phạm vi Trigger:
    
    ```csharp
    // Trong Interactable.cs
    using UnityEngine;
    
    public class Interactable : MonoBehaviour
    {
        public string itemName;
        public bool playerInRange; // Biến mới để kiểm tra phạm vi
    
        // Called when another Collider enters this trigger
        private void OnTriggerEnter(Collider other) // [00:12:12]
        {
            if (other.CompareTag("Player")) // Kiểm tra xem vật thể vào trigger có phải là Player không
            {
                playerInRange = true;
            }
        }
    
        // Called when another Collider exits this trigger
        private void OnTriggerExit(Collider other) // [00:12:12]
        {
            if (other.CompareTag("Player"))
            {
                playerInRange = false;
            }
        }
    
        // Phương thức để lấy tên vật thể
        public string GetItemName()
        {
            return itemName;
        }
    
        // Phương thức Update cho logic nhặt vật phẩm
        void Update() // [00:22:33]
        {
            // Chỉ kiểm tra khi người chơi trong phạm vi VÀ con trỏ đang trên vật thể
            if (playerInRange && SelectionManager.Instance.OnTarget) // [00:23:41] [00:30:26]
            {
                if (Input.GetMouseButtonDown(0)) // Nếu click chuột trái [00:23:13]
                {
                    Debug.Log("Vật phẩm " + itemName + " đã được thêm vào Inventory!"); // [00:24:05]
                    Destroy(gameObject); // Hủy vật phẩm khỏi Scene [00:24:25]
                }
            }
        }
    }
    ```
    
4. Tag Player: Đảm bảo GameObject Player của bạn có tag là "Player".
    
    *
    

---

### Lưu ý, mẹo hoặc lỗi thường gặp

- **Hai Collider cho vật phẩm:** Nhớ rằng vật phẩm có thể nhặt cần **hai** Collider: một Collider vật lý (không Trigger) và một Collider Trigger lớn hơn để định nghĩa phạm vi tương tác.
    
- **Queries Hit Triggers:** Luôn nhớ tắt **Queries Hit Triggers** trong Project Settings nếu bạn sử dụng Raycast và Collider Trigger cho phạm vi. Nếu không, Raycast sẽ xem vùng Trigger là vật thể và bạn có thể "tương tác" với không khí.
    
- **Singleton:** Singleton là một design pattern hữu ích nhưng cần được sử dụng cẩn thận. Lạm dụng có thể dẫn đến code khó bảo trì. Với `SelectionManager`, nó là một lựa chọn hợp lý.
    
- **Player Tag:** Luôn kiểm tra kỹ xem GameObject Player của bạn đã được gắn tag "Player" chính xác chưa, nếu không các phương thức `OnTriggerEnter`/`Exit` sẽ không hoạt động.
    
- **Tên Parameter Animator:** Đảm bảo tên parameter `IsRunning` trong script `AIMovement` (từ phần trước) khớp chính xác với tên parameter trong Animator Controller của sinh vật.
    

---

### Kết luận / Gợi ý mở rộng

Trong phần này, chúng ta đã thành công trong việc tạo ra một hệ thống nhặt vật phẩm cơ bản và khắc phục các lỗi quan trọng. Giờ đây, người chơi có thể tương tác với các vật thể trong phạm vi nhất định và nhặt chúng.

**Gợi ý mở rộng:**

- **Hệ thống Inventory thực tế:** Thay vì chỉ hủy vật thể, hãy thực sự thêm nó vào một hệ thống Inventory. Điều này sẽ liên quan đến việc tạo các slot UI cho Inventory và quản lý dữ liệu vật phẩm.
    
- **Loại vật phẩm:** Phân biệt các loại vật phẩm (ví dụ: `PickableItem`, `ChopableTree`) bằng cách sử dụng kế thừa hoặc các interface để mở rộng tính năng `Interactable`.
    
- **Hiệu ứng nhặt:** Thêm hiệu ứng âm thanh hoặc hình ảnh khi nhặt vật phẩm để tăng tính chân thực.
    
- **Tooltip:** Phát triển một hệ thống Tooltip chi tiết hơn khi di chuột qua vật phẩm trong Inventory.
    

Trong phần tiếp theo, chúng ta sẽ đi sâu vào việc xây dựng giao diện và logic cho hệ thống Inventory thực sự!