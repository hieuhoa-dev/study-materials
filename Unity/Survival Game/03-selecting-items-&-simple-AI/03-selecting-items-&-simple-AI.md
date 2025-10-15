---
tags:
  - Doc
  - Unity
  - SurvialGame
---

## Giới thiệu
Chào mừng bạn đến với hướng dẫn xây dựng game sinh tồn 3D trong Unity\! Trong phần 3 này, chúng ta sẽ tìm hiểu cách tạo tính năng **tương tác với vật thể** bằng Raycast và xây dựng hệ thống **AI đơn giản** cho các sinh vật di chuyển tự do trong môi trường game.

-----

Mục tiêu của bài hướng dẫn

Sau khi hoàn thành bài hướng dẫn này, bạn sẽ có thể:

  * Tạo một **con trỏ** hiển thị ở giữa màn hình để hỗ trợ tương tác.
  * Hiển thị **thông tin vật thể** khi người chơi di chuột qua chúng.
  * Lập trình để **phát hiện vật thể** tương tác bằng Raycast.
  * Xây dựng script **AI di chuyển tự do** cho các sinh vật (ví dụ: thỏ).
  * Gắn **script Interactable** vào các vật thể và sinh vật để cho phép tương tác.

-----

Các bước thực hiện chi tiết

### 1\. Tạo Con trỏ và Giao diện Thông tin Tương tác (UI)

Để người chơi dễ dàng biết mình đang nhắm vào vật thể nào, chúng ta sẽ tạo một con trỏ nhỏ ở giữa màn hình và một ô hiển thị thông tin khi di chuột qua vật thể.

1.  **Tạo Canvas:**

      * Trong **Hierarchy**, click chuột phải -\> **UI** -\> **Canvas**. Đây là nơi chứa tất cả các phần tử UI của bạn.

2.  **Tạo Con trỏ (Image):**

      * Trong **Hierarchy**, click chuột phải vào **Canvas** -\> **UI** -\> **Image**.
      * Trong cửa sổ **Inspector** của Image:
          * Đặt **Rect Transform Position** về `0, 0, 0` để căn giữa.
          * **Anchor** cũng đặt về **Middle Center**.
          * **Source Image**: Kéo một hình ảnh chấm tròn màu trắng nhỏ (hoặc bất kỳ hình ảnh con trỏ nào bạn muốn) vào đây. Bạn cần đảm bảo hình ảnh đã được import vào Unity với **Texture Type** là **Sprite (2D and UI)** và **Apply** trước khi kéo vào.
          * Điều chỉnh **Scale** của Image nhỏ lại, ví dụ `0.05` trên cả 3 trục X, Y, Z để tạo thành một chấm nhỏ.

3.  **Tạo Ô hiển thị thông tin (Text):**

      * Trong **Hierarchy**, click chuột phải vào **Canvas** -\> **UI** -\> **Text (TextMeshPro)** (Nếu chưa có TextMeshPro, Unity sẽ hỏi bạn import, hãy đồng ý).
      * Đổi tên GameObject này thành `InteractionInfoUI`.
      * Trong cửa sổ **Inspector** của Text:
          * **Rect Transform Position**: Căn giữa dưới con trỏ một chút (ví dụ: `Y = -50`).
          * **Anchor**: **Middle Center**.
          * **Text Alignment**: Căn giữa cả chiều ngang và dọc.
          * **Font Style**: Chọn **Bold**.
          * **Color**: Chọn màu trắng.
          * **Font Size**: Chọn cỡ `18`.
      * **Tắt GameObject này:** Bỏ chọn dấu tích ở góc trên bên trái của GameObject `InteractionInfoUI` để nó ẩn đi khi game bắt đầu. Chúng ta sẽ kích hoạt nó bằng script khi cần.

-----

### 2\. Lập trình Hệ thống Lựa chọn và Tương tác (Selection Manager)

Chúng ta sẽ tạo hai script: `SelectionManager.cs` để quản lý việc Raycast và hiển thị thông tin, và `Interactable.cs` để đánh dấu các vật thể có thể tương tác.

#### 2.1. Script `Interactable.cs`

Tạo một script C\# mới trong thư mục `Scripts` và đặt tên là `Interactable.cs`. Script này rất đơn giản, chỉ dùng để đánh dấu vật thể và chứa tên của vật thể đó.

```csharp
using UnityEngine;

public class Interactable : MonoBehaviour
{
    public string itemName; // Tên của vật thể, sẽ hiển thị trên UI

    // Phương thức để lấy tên vật thể
    public string GetItemName()
    {
        return itemName;
    }
}
```

#### 2.2. Script `SelectionManager.cs`

Tạo một script C\# mới trong thư mục `Scripts` và đặt tên là `SelectionManager.cs`.

```csharp
using UnityEngine;
using TMPro; // Đảm bảo đã import TextMeshPro nếu bạn dùng nó

public class SelectionManager : MonoBehaviour
{
    // Tham chiếu đến UI hiển thị thông tin tương tác
    public GameObject interactionInfoUI;
    private TextMeshProUGUI interactionText; // Tham chiếu đến component Text của UI

    // Update is called once per frame
    void Update()
    {
        // Kiểm tra xem đã có Raycast trúng vật thể nào không
        RaycastHit hit;
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition); // Tạo Ray từ giữa màn hình

        if (Physics.Raycast(ray, out hit))
        {
            // Kiểm tra xem vật thể Raycast trúng có script Interactable không
            if (hit.transform.GetComponent<Interactable>() != null)
            {
                // Nếu có, lấy thông tin và hiển thị UI
                Interactable interactableObject = hit.transform.GetComponent<Interactable>();
                interactionText.text = interactableObject.GetItemName();
                interactionInfoUI.SetActive(true);
            }
            else
            {
                // Nếu không, ẩn UI
                interactionInfoUI.SetActive(false);
            }
        }
        else
        {
            // Nếu Raycast không trúng gì, ẩn UI
            interactionInfoUI.SetActive(false);
        }
    }

    void Start()
    {
        // Khởi tạo TextMeshProUGUI component
        interactionText = interactionInfoUI.GetComponent<TextMeshProUGUI>();
        // Đảm bảo UI ẩn khi bắt đầu game
        interactionInfoUI.SetActive(false);
    }
}
```

#### 2.3. Cấu hình Selection Manager trong Unity

1.  **Tạo GameObject rỗng:** Trong **Hierarchy**, click chuột phải -\> **Create Empty**. Đổi tên thành `SelectionManager`.
2.  **Gán script:** Kéo script `SelectionManager.cs` vào GameObject `SelectionManager` vừa tạo.
3.  **Liên kết UI:** Trong **Inspector** của GameObject `SelectionManager`, bạn sẽ thấy trường `Interaction Info UI`. Kéo GameObject `InteractionInfoUI` (mà bạn đã tạo trong Canvas) vào trường này.

#### 2.4. Gán script `Interactable` cho các vật thể

Để một vật thể có thể tương tác, nó cần có script `Interactable` và **Collider**.

1.  **Thêm Collider:** Đảm bảo các vật thể như cây (tree) đã có **Collider** (ví dụ: `Capsule Collider` cho cây). Nếu không có, Raycast sẽ không phát hiện được chúng.
2.  **Gán script `Interactable`:**
      * Đi đến thư mục `Prefabs` của bạn.
      * Chọn Prefab của cây (ví dụ: `Birch Tree`).
      * Kéo script `Interactable.cs` vào **Inspector** của Prefab cây.
      * Trong trường `Item Name` của script `Interactable`, nhập tên bạn muốn hiển thị (ví dụ: "Cây Bạch Dương" hoặc "Cần Rìu").
      * Tất cả các bản sao (instances) của Prefab này trong Scene sẽ tự động có script và tên này.

-----

### 3\. Tạo AI di chuyển cơ bản cho sinh vật

Chúng ta sẽ tạo một script AI để các sinh vật có thể di chuyển ngẫu nhiên và dừng lại, sau đó tiếp tục di chuyển.

#### 3.1. Script `AIMovement.cs`

Tạo một script C\# mới trong thư mục `Scripts` và đặt tên là `AIMovement.cs`.

```csharp
using UnityEngine;

public class AIMovement : MonoBehaviour
{
    public Animator anim; // Tham chiếu đến Animator component
    public float moveSpeed = 0.2f; // Tốc độ di chuyển
    public Vector3 stopPosition; // Vị trí dừng lại
    public float walkTime; // Thời gian đi bộ
    public float walkCounter; // Bộ đếm thời gian đi bộ
    public float waitTime; // Thời gian chờ
    public float waitCounter; // Bộ đếm thời gian chờ
    public int walkDirection; // Hướng đi bộ
    public bool isWalking; // Trạng thái đang đi bộ

    void Start()
    {
        anim = GetComponent<Animator>(); // Lấy component Animator
        // Tạo thời gian đi bộ và chờ ngẫu nhiên cho mỗi AI
        walkTime = Random.Range(3, 6); // Ví dụ: 3 đến 6 giây
        waitTime = Random.Range(5, 7); // Ví dụ: 5 đến 7 giây

        walkCounter = walkTime;
        waitCounter = waitTime;

        ChooseDirection(); // Chọn hướng di chuyển ban đầu
    }

    void Update()
    {
        if (isWalking)
        {
            // Thiết lập animation chạy/đi bộ
            anim.SetBool("IsRunning", true); // Thay đổi tùy theo tên parameter của Animator của bạn

            walkCounter -= Time.deltaTime;

            switch (walkDirection)
            {
                case 0: // Không xoay (đi thẳng)
                    transform.rotation = Quaternion.Euler(0, 0, 0);
                    break;
                case 1: // Xoay 90 độ theo trục Y
                    transform.rotation = Quaternion.Euler(0, 90, 0);
                    break;
                case 2: // Xoay -90 độ theo trục Y
                    transform.rotation = Quaternion.Euler(0, -90, 0);
                    break;
                case 3: // Xoay 180 độ theo trục Y
                    transform.rotation = Quaternion.Euler(0, 180, 0);
                    break;
            }
            // Di chuyển AI về phía trước
            transform.position += transform.forward * moveSpeed * Time.deltaTime;

            if (walkCounter < 0)
            {
                isWalking = false;
                stopPosition = transform.position; // Lưu vị trí dừng
                transform.position = stopPosition; // Đảm bảo AI dừng tại vị trí đó
                anim.SetBool("IsRunning", false); // Dừng animation chạy/đi bộ
                waitCounter = waitTime; // Reset bộ đếm thời gian chờ
            }
        }
        else // AI đang chờ
        {
            waitCounter -= Time.deltaTime;

            if (waitCounter < 0)
            {
                ChooseDirection(); // Chọn hướng mới và bắt đầu đi bộ
                isWalking = true;
                walkCounter = walkTime; // Reset bộ đếm thời gian đi bộ
            }
        }
    }

    // Chọn hướng đi ngẫu nhiên
    public void ChooseDirection()
    {
        walkDirection = Random.Range(0, 4); // 0, 1, 2, 3 (4 hướng)
    }
}
```

#### 3.2. Cấu hình sinh vật trong Unity

Để sinh vật di chuyển được, nó cần các component sau:

1.  **Model 3D của sinh vật:** Import một model sinh vật (ví dụ: thỏ) vào Unity.
2.  **Prefab:** Kéo model này vào thư mục `Prefabs` để tạo Prefab.
3.  **Animator:**
      * Chọn Prefab của sinh vật.
      * Trong **Inspector**, thêm component **Animator** nếu chưa có.
      * Kéo **Animator Controller** phù hợp với model vào trường **Controller** của Animator. (Video sử dụng "Demo Animator" từ gói "White Rabbit").
      * Mở cửa sổ **Animator** (Window -\> Animation -\> Animator).
      * Tạo một **Parameter** kiểu `Bool` tên là `IsRunning`.
      * Tạo các **Transition** từ trạng thái `Idle` sang `Run` (hoặc `Walk`) và ngược lại.
      * Thiết lập điều kiện cho Transition: `Idle` -\> `Run` khi `IsRunning` là `true`. `Run` -\> `Idle` khi `IsRunning` là `false`.
      * Đảm bảo trạng thái `Idle` là trạng thái `Entry` mặc định.
4.  **Box Collider:** Thêm component **Box Collider** để sinh vật không rơi xuyên qua địa hình.
5.  **Rigidbody:** Thêm component **Rigidbody** và **bỏ chọn** `Use Gravity` nếu bạn muốn AI tự di chuyển mà không bị ảnh hưởng bởi trọng lực ban đầu (hoặc giữ `Use Gravity` nếu bạn muốn chúng rơi xuống dốc). **Đóng băng** các trục rotation X và Z trong Rigidbody để AI không bị lật.
6.  **Gán script `AIMovement`:** Kéo script `AIMovement.cs` vào Prefab của sinh vật.
7.  **Kéo Prefab vào Scene:** Kéo nhiều bản sao của Prefab sinh vật vào Scene để xem chúng di chuyển.
8.  **Gán script `Interactable` cho sinh vật:** Kéo script `Interactable.cs` vào Prefab của sinh vật. Đặt `Item Name` là "Thỏ Trắng" hoặc "Thỏ Lớn".

-----

### Lưu ý, mẹo hoặc lỗi thường gặp

  * **Collider là bắt buộc:** Các vật thể muốn Raycast phát hiện phải có Collider.
  * **Layer Mask cho Raycast:** Để tối ưu hiệu suất, bạn có thể sử dụng **Layer Mask** trong Raycast để chỉ Raycast vào các layer cụ thể (ví dụ: layer "Interactable").
  * **Tên Parameter Animator:** Đảm bảo tên parameter `IsRunning` trong script `AIMovement` trùng khớp chính xác với tên parameter trong Animator Controller của bạn (bao gồm cả chữ hoa/thường).
  * **Random.Range:** Hàm `Random.Range(min, max)` với số nguyên `max` sẽ loại trừ `max`. Tức là `Random.Range(0, 4)` sẽ trả về 0, 1, 2, hoặc 3.
  * **Rotation:** Việc điều chỉnh rotation bằng `transform.rotation = Quaternion.Euler(...)` có thể không hoạt động tốt với các hệ thống animation phức tạp. Đối với AI cơ bản này, nó đủ dùng, nhưng với các hệ thống AI tiên tiến hơn, bạn có thể cần sử dụng `NavMeshAgent` hoặc các phương pháp điều khiển rotation tinh vi hơn.
  * **Vị trí của InteractionInfoUI:** Đảm bảo `InteractionInfoUI` nằm trong Canvas và bạn đã tắt nó khi game bắt đầu.
  * **Debug Ray:** Trong hàm `Update` của `SelectionManager`, bạn có thể thêm `Debug.DrawRay(ray.origin, ray.direction * 100, Color.red);` để hiển thị tia Raycast trong Scene View, giúp bạn dễ dàng debug hơn.

-----

### Kết luận / Gợi ý mở rộng

Trong phần này, chúng ta đã xây dựng nền tảng cho việc tương tác với thế giới game và đưa sự sống vào môi trường bằng các sinh vật AI di chuyển ngẫu nhiên. Đây là những bước khởi đầu quan trọng cho một game sinh tồn.

**Gợi ý mở rộng:**

  * **Tương tác chi tiết:** Mở rộng script `Interactable` để bao gồm các phương thức tương tác cụ thể (ví dụ: `ChopTree()`, `PickUpItem()`).
  * **Hệ thống Inventory:** Kết hợp tính năng nhặt vật phẩm với một hệ thống inventory UI để người chơi có thể quản lý các vật phẩm thu thập được.
  * **AI nâng cao:** Sử dụng **NavMeshAgent** để AI có thể điều hướng và tránh chướng ngại vật phức tạp hơn.
  * **Hoạt động của AI:** Thêm các hành vi khác cho AI như tìm kiếm thức ăn, bỏ chạy khi bị đe dọa, hoặc tấn công.

Chúc bạn thành công với dự án Unity của mình\!
[Video gốc: # 3D Survival Game Tutorial | Unity | Part 3: Selecting Items with Raycast & Creating Simple AI](https://youtu.be/_GzSfnJNNI4?si=xRZM__oiW2OyTf_K)