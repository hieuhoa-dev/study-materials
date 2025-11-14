# 🎯 Bài Giảng: Bắt Đầu Với Raycast Trong Unity - Bắn Súng FPS

## 🧩 1. Giới thiệu

Trong bài giảng này, chúng ta sẽ bắt đầu quá trình **bắn súng** bằng cách sử dụng **Raycast** trong Unity. Khi chơi game, chúng ta cần một phương pháp để xác định hướng mà người chơi đang nhắm tới — chính là **điểm trung tâm màn hình (tâm camera)**. Unity cho phép chúng ta làm điều đó dễ dàng với công cụ Raycast.

---

## 🔦 2. Raycast Là Gì?

**Raycast** là quá trình bắn **một tia vô hình (ray)** từ một điểm gốc theo một hướng xác định, để kiểm tra xem có **vật thể nào va chạm** với tia đó hay không.

Trong game FPS, ta có thể bắn một tia từ tâm camera theo hướng camera đang nhìn, và kiểm tra xem tia đó có chạm vào **collider** nào trong scene hay không.

Ví dụ: Nếu tia chạm vào đối tượng “Robot”, ta có thể thực hiện hành động như gây sát thương hoặc in ra thông tin va chạm.

---

## 💡 3. Từ Khóa `out` Trong C#

Unity sử dụng từ khóa `out` để **truyền biến theo tham chiếu** — cho phép một phương thức trả về nhiều giá trị.

Cú pháp cơ bản:

```csharp
RaycastHit hit;
if (Physics.Raycast(origin, direction, out hit, maxDistance))
{
    Debug.Log(hit.collider.name);
}
```

Trong đó:

- `origin`: vị trí bắt đầu của tia (thường là vị trí camera)
    
- `direction`: hướng đi của tia (thường là `camera.transform.forward`)
    
- `out hit`: biến kiểu `RaycastHit` lưu thông tin va chạm
    
- `maxDistance`: khoảng cách tối đa của tia
    

---

## 🧱 4. Thiết Lập Script Raycast Cơ Bản

### Bước 1: Tạo Script Weapon

Tạo file mới trong thư mục `Scripts` → **Weapon.cs**:

```csharp
using UnityEngine;

public class Weapon : MonoBehaviour
{
    void Update()
    {
        // Khi nhấn chuột trái, bắn raycast
        if (Input.GetMouseButtonDown(0))
        {
            Shoot();
        }
    }

    void Shoot()
    {
        RaycastHit hit;

        // Bắn tia từ camera chính theo hướng nhìn
        if (Physics.Raycast(Camera.main.transform.position,
                            Camera.main.transform.forward,
                            out hit,
                            Mathf.Infinity))
        {
            Debug.Log($"Bắn trúng: {hit.collider.name}");
        }
    }
}
```

### Bước 2: Gắn Script Vào Súng

- Kéo script **Weapon.cs** vào GameObject **Súng lục** (hoặc vũ khí khác).
    
- Đảm bảo có **Main Camera** trong scene.
    

---

## 🧩 5. Kiểm Tra Collider Của Đối Tượng

Nếu raycast không phát hiện được gì, có thể là vì đối tượng **chưa có Collider**.

Ví dụ, nếu robot trong scene chưa có collider, hãy thêm **Capsule Collider** vào GameObject gốc để tia có thể phát hiện va chạm.

---

## ⚠️ 6. Xử Lý Lỗi `NullReferenceException`

Nếu tia không chạm vào vật thể nào, `hit.collider` sẽ là `null`. Vì vậy, cần kiểm tra trước khi in ra:

```csharp
if (Physics.Raycast(Camera.main.transform.position,
                    Camera.main.transform.forward,
                    out hit,
                    Mathf.Infinity))
{
    Debug.Log(hit.collider.name);
}
```

Cách này đảm bảo chỉ in log khi **raycast thực sự va chạm** với vật thể.

---

## 🔧 7. Tối Ưu & Điều Chỉnh

- **Giảm lỗi va chạm:** chỉnh `Stopping Distance` trong NavMesh Agent để robot không đi quá gần người chơi.
    
- **Giảm lỗi bóng (Shadow Artifacts):** Vào _Settings → RPA_PC Asset → Shadows_ và chỉnh:
    
    - `Bias = 0`
        
    - `Normal Bias = 0`
        

---

## ✅ 8. Kết Quả

Sau khi chạy thử:

- Khi ngắm vào vật thể có Collider (ví dụ: Robot), Unity Console sẽ hiển thị tên Collider.
    
- Khi ngắm lên bầu trời (không có va chạm), không có lỗi xuất hiện.
    

---

## 🚀 9. Tổng Kết

Trong bài học này, bạn đã:

- Hiểu khái niệm và cơ chế hoạt động của **Raycast**.
    
- Biết cách **bắn tia từ camera** trong game FPS.
    
- Làm quen với **từ khóa `out`** trong C#.
    
- Viết và kiểm thử script raycast cơ bản trong Unity.
    

👉 Ở bài giảng tiếp theo, chúng ta sẽ **thêm hiệu ứng bắn súng và gây sát thương cho đối tượng** khi raycast chạm phải!