---
tags:
  - Unity
  - Code
  - SurvialGame
---
# AI_Movement

## Mục đích
Lớp `AI_Movement` được sử dụng trong Unity để điều khiển chuyển động ngẫu nhiên của một đối tượng AI (như NPC). Đối tượng sẽ di chuyển theo một trong bốn hướng chính (0°, 90°, -90°, 180°) trong một khoảng thời gian ngẫu nhiên, sau đó dừng lại trong một khoảng thời gian khác trước khi chọn hướng mới. Script này sử dụng `Animator` để kích hoạt hoạt ảnh chạy khi đối tượng di chuyển và dừng hoạt ảnh khi đối tượng đứng yên.

## Biến và hàm quan trọng

### Biến
```csharp
public float moveSpeed = 0.2f;
```
- **Mô tả**: Biến công khai điều chỉnh tốc độ di chuyển của AI. Giá trị mặc định là 0.2 đơn vị mỗi giây, có thể được điều chỉnh trong Unity Inspector.
- **Ý nghĩa**: Quyết định tốc độ di chuyển của AI khi ở trạng thái `isWalking`.

```csharp
Animator animator;
```
- **Mô tả**: Tham chiếu đến component `Animator` gắn trên cùng `GameObject`. Được sử dụng để điều khiển các trạng thái hoạt ảnh (ví dụ: chạy hoặc đứng yên).
- **Ý nghĩa**: Kết nối với hệ thống hoạt ảnh để phản ánh trạng thái di chuyển của AI.

```csharp
Vector3 stopPosition;
```
- **Mô tả**: Lưu trữ vị trí của AI khi nó dừng di chuyển.
- **Ý nghĩa**: Đảm bảo AI đứng yên tại vị trí hiện tại khi chuyển sang trạng thái chờ.

```csharp
float walkTime;
public float walkCounter;
float waitTime;
public float waitCounter;
```
- **Mô tả**:
  - `walkTime`: Thời gian tối đa AI di chuyển trước khi dừng, được khởi tạo ngẫu nhiên trong khoảng [3, 6] giây.
  - `walkCounter`: Bộ đếm thời gian di chuyển, giảm dần mỗi khung hình khi AI đang di chuyển.
  - `waitTime`: Thời gian tối đa AI đứng yên trước khi chọn hướng mới, được khởi tạo ngẫu nhiên trong khoảng [5, 7] giây.
  - `waitCounter`: Bộ đếm thời gian chờ, giảm dần mỗi khung hình khi AI đứng yên.
- **Ý nghĩa**: Điều khiển chu kỳ di chuyển và dừng của AI, đảm bảo hành vi không đồng bộ giữa các đối tượng AI.

```csharp
int WalkDirection;
```
- **Mô tả**: Biến xác định hướng di chuyển của AI (0: tiến, 1: phải, 2: trái, 3: lùi).
- **Ý nghĩa**: Quyết định góc xoay và hướng di chuyển của AI dựa trên giá trị ngẫu nhiên từ 0 đến 3.

```csharp
public bool isWalking;
```
- **Mô tả**: Cờ boolean xác định trạng thái của AI (true: đang di chuyển, false: đang đứng yên).
- **Ý nghĩa**: Điều khiển logic chuyển đổi giữa di chuyển và chờ, đồng thời kích hoạt hoặc vô hiệu hóa hoạt ảnh chạy.

### Hàm
```csharp
void Start()
```
- **Mô tả**: Hàm khởi tạo được gọi khi đối tượng được tạo trong Unity. Lấy tham chiếu `Animator`, thiết lập thời gian ngẫu nhiên cho `walkTime` và `waitTime`, khởi tạo bộ đếm, và gọi `ChooseDirection()` để chọn hướng ban đầu.
- **Ý nghĩa**: Đảm bảo AI bắt đầu với trạng thái và hướng ngẫu nhiên, tránh hiện tượng các AI di chuyển đồng bộ.

```csharp
void Update()
```
- **Mô tả**: Hàm được gọi mỗi khung hình, xử lý logic di chuyển hoặc chờ của AI:
  - Nếu `isWalking` là true: Cập nhật vị trí, góc xoay, và hoạt ảnh chạy; giảm `walkCounter`; dừng di chuyển khi `walkCounter` hết.
  - Nếu `isWalking` là false: Giảm `waitCounter`; gọi `ChooseDirection()` khi `waitCounter` hết.
- **Ý nghĩa**: Điều khiển luồng hoạt động chính của AI trong suốt thời gian chạy.

```csharp
public void ChooseDirection()
```
- **Mô tả**: Chọn ngẫu nhiên một hướng di chuyển (`WalkDirection`) trong khoảng [0, 3], đặt `isWalking` thành true, và đặt lại `walkCounter`.
- **Ý nghĩa**: Khởi tạo một chu kỳ di chuyển mới với hướng ngẫu nhiên.

## Luồng hoạt động
1. **Khởi tạo (Start)**:
   - Lấy tham chiếu đến `Animator`.
   - Thiết lập `walkTime` và `waitTime` ngẫu nhiên để tránh đồng bộ giữa các AI.
   - Khởi tạo `walkCounter` và `waitCounter`.
   - Gọi `ChooseDirection()` để chọn hướng di chuyển ban đầu.

2. **Mỗi khung hình (Update)**:
   - Nếu `isWalking`:
     - Kích hoạt hoạt ảnh chạy (`isRunning = true`).
     - Giảm `walkCounter` dựa trên `Time.deltaTime`.
     - Cập nhật góc xoay của AI dựa trên `WalkDirection` (0°, 90°, -90°, hoặc 180°).
     - Di chuyển AI theo hướng `transform.forward` với tốc độ `moveSpeed`.
     - Khi `walkCounter` <= 0, lưu vị trí hiện tại vào `stopPosition`, đặt `isWalking = false`, dừng hoạt ảnh chạy, và đặt lại `waitCounter`.
   - Nếu không `isWalking`:
     - Giảm `waitCounter` dựa trên `Time.deltaTime`.
     - Khi `waitCounter` <= 0, gọi `ChooseDirection()` để bắt đầu chu kỳ di chuyển mới.

3. **ChooseDirection**:
   - Chọn ngẫu nhiên `WalkDirection`, đặt `isWalking = true`, và đặt lại `walkCounter`.

## Liên hệ vật lý
Chuyển động của AI được thực hiện bằng cách cập nhật trực tiếp `transform.position` dựa trên hướng `transform.forward` và tốc độ `moveSpeed`. Công thức chuyển động có thể được biểu diễn như sau:

$$
\vec{p}_{t+1} = \vec{p}_t + \vec{f} \cdot v \cdot \Delta t
$$

- Trong đó:
  - $\vec{p}_{t+1}$: Vị trí mới của AI tại thời điểm $t+1$.
  - $\vec{p}_t$: Vị trí hiện tại của AI tại thời điểm $t$.
  - $\vec{f}$: Vector hướng của AI (`transform.forward`), phụ thuộc vào `WalkDirection`.
  - $v$: Tốc độ di chuyển (`moveSpeed`).
  - $\Delta t$: Thời gian giữa hai khung hình (`Time.deltaTime`).

Góc xoay được thiết lập cố định dựa trên `WalkDirection`:
$$
\theta_y = 
\begin{cases} 
0^\circ & \text{if } \text{WalkDirection} = 0 \\
90^\circ & \text{if } \text{WalkDirection} = 1 \\
-90^\circ & \text{if } \text{WalkDirection} = 2 \\
180^\circ & \text{if } \text{WalkDirection} = 3 
\end{cases}
$$

- Trong đó:
  - $\theta_y$: Góc xoay quanh trục y (trái/phải).
  - Góc được áp dụng trực tiếp vào `transform.localRotation` bằng `Quaternion.Euler`.

## Ghi chú
- Script không sử dụng `NavMeshAgent` mặc dù có `using UnityEngine.AI`, có thể đây là phần chưa được triển khai hoặc đã bị loại bỏ.
- Chuyển động của AI không kiểm tra va chạm hoặc địa hình, có thể dẫn đến việc AI đi xuyên tường hoặc ra khỏi khu vực mong muốn.
- Các giá trị `walkTime`, `waitTime`, và `moveSpeed` có thể được tinh chỉnh trong Inspector để thay đổi hành vi AI.