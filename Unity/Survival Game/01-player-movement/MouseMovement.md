---
tags:
  - Unity
  - Code
  - SurvialGame
---

# MouseMovement.cs

## Mục đích
`MouseMovement.cs` là một script Unity được gắn vào một GameObject (thường là camera chính) để điều khiển góc nhìn của người chơi dựa trên chuyển động của chuột. Script này cho phép người chơi xoay camera theo trục ngang (y-axis) và dọc (x-axis), thường được sử dụng trong các game góc nhìn thứ nhất (FPS) hoặc góc nhìn thứ ba (TPS). Nó khóa con trỏ chuột vào giữa màn hình để tạo trải nghiệm mượt mà.

## Biến và hàm quan trọng
```csharp
public float mouseSensitivity = 100f;
```
- **Mô tả**: Biến công khai điều chỉnh độ nhạy của chuột. Giá trị mặc định là 100, có thể được điều chỉnh trong Unity Inspector để tăng hoặc giảm tốc độ xoay camera.
- **Ý nghĩa**: Quyết định mức độ phản hồi của camera với chuyển động chuột.

```csharp
float xRotation = 0f;
float YRotation = 0f;
```
- **Mô tả**: Lưu trữ góc xoay của camera theo trục x (lên/xuống) và y (trái/phải).
- **Ý nghĩa**: Theo dõi trạng thái xoay hiện tại để áp dụng vào transform của GameObject.

```csharp
void Start()
{
    Cursor.lockState = CursorLockMode.Locked;
}
```
- **Mô tả**: Hàm `Start` được gọi khi GameObject khởi tạo. Nó khóa con trỏ chuột vào giữa màn hình và ẩn con trỏ.
- **Ý nghĩa**: Đảm bảo con trỏ chuột không di chuyển ra ngoài màn hình, tạo trải nghiệm nhập vai.

```csharp
void Update()
{
    float mouseX = Input.GetAxis("Mouse X") * mouseSensitivity * Time.deltaTime;
    float mouseY = Input.GetAxis("Mouse Y") * mouseSensitivity * Time.deltaTime;
    
    xRotation -= mouseY;
    xRotation = Mathf.Clamp(xRotation, -90f, 90f);
    YRotation += mouseX;
    
    transform.localRotation = Quaternion.Euler(xRotation, YRotation, 0f);
}
```
- **Mô tả**: Hàm `Update` được gọi mỗi khung hình để:
  1. Lấy giá trị chuyển động chuột theo trục X và Y từ hệ thống input của Unity (`Input.GetAxis`).
  2. Nhân với `mouseSensitivity` và `Time.deltaTime` để điều chỉnh tốc độ xoay dựa trên độ nhạy và thời gian giữa các khung hình.
  3. Cập nhật `xRotation` để điều khiển góc nhìn lên/xuống (trừ `mouseY` để đảo chiều cho tự nhiên).
  4. Giới hạn `xRotation` trong khoảng [-90°, 90°] để ngăn camera xoay quá mức (như lật ngược đầu).
  5. Cập nhật `YRotation` để điều khiển góc nhìn trái/phải.
  6. Áp dụng cả hai góc xoay vào `transform.localRotation` bằng `Quaternion.Euler` để định hướng GameObject.
- **Ý nghĩa**: Điều khiển mượt mà và giới hạn góc nhìn của camera dựa trên input từ chuột.

## Luồng hoạt động
1. **Khởi tạo (`Start`)**:
   - Khi GameObject được khởi tạo, con trỏ chuột bị khóa vào giữa màn hình và ẩn đi để tạo trải nghiệm nhập vai.
2. **Mỗi khung hình (`Update`)**:
   - Lấy input từ chuột (`Mouse X` và `Mouse Y`) để xác định mức độ di chuyển.
   - Nhân input với `mouseSensitivity` và `Time.deltaTime` để đảm bảo chuyển động mượt mà, không phụ thuộc vào tốc độ khung hình.
   - Cập nhật `xRotation` (lên/xuống) và giới hạn trong [-90°, 90°] để tránh xoay quá mức.
   - Cập nhật `YRotation` (trái/phải) mà không giới hạn để cho phép xoay tự do 360°.
   - Áp dụng cả hai góc xoay vào `transform.localRotation` để định hướng camera.

## Liên hệ vật lý
Script này không sử dụng công thức vật lý trực tiếp (như lực, vận tốc, hoặc gia tốc). Tuy nhiên, việc sử dụng `Time.deltaTime` đảm bảo chuyển động xoay của camera độc lập với tốc độ khung hình, tạo cảm giác mượt mà. Công thức tính góc xoay có thể được biểu diễn như sau:

$$
\Delta \theta_x = - \text{mouseY} \cdot \text{mouseSensitivity} \cdot \Delta t
$$
$$
\Delta \theta_y = \text{mouseX} \cdot \text{mouseSensitivity} \cdot \Delta t
$$
- Trong đó:
  - $\Delta \theta_x$: Góc xoay thay đổi theo trục x (lên/xuống).
  - $\Delta \theta_y$: Góc xoay thay đổi theo trục y (trái/phải).
  - $\text{mouseX}, \text{mouseY}$: Input từ chuột.
  - $\text{mouseSensitivity}$: Hệ số độ nhạy.
  - $\Delta t$: Thời gian giữa hai khung hình (`Time.deltaTime`).

Góc $\theta_x$ được giới hạn trong khoảng $[-90^\circ, 90^\circ]$:

$$
\theta_x = \text{Clamp}(\theta_x + \Delta \theta_x, -90^\circ, 90^\circ)
$$