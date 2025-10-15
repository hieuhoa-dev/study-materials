---
tags:
  - Unity
  - Code
  - SurvialGame
---

# PlayerMovement

## Mục đích
Lớp `PlayerMovement` điều khiển chuyển động của nhân vật người chơi trong không gian 3D, sử dụng `CharacterController` của Unity. Code xử lý các hành vi cơ bản như di chuyển ngang (trái/phải, tiến/lùi), nhảy, và áp dụng trọng lực để mô phỏng rơi tự do. Nó cũng kiểm tra xem nhân vật có đang chạm đất hay không để đảm bảo các hành vi như nhảy chỉ được thực hiện khi hợp lệ.

---

## Biến và hàm quan trọng

### Biến
```csharp
public CharacterController controller;
```
- **Mô tả**: Tham chiếu đến component `CharacterController` gắn trên GameObject, được sử dụng để điều khiển chuyển động không dựa vào vật lý (physics-based).
- **Ý nghĩa**: Cho phép di chuyển nhân vật một cách mượt mà, xử lý va chạm với môi trường mà không cần `Rigidbody`.

```csharp
public float speed = 12f;
```
- **Mô tả**: Biến công khai điều chỉnh tốc độ di chuyển ngang của nhân vật. Giá trị mặc định là 12 đơn vị/giây, có thể chỉnh trong Unity Inspector.
- **Ý nghĩa**: Quyết định tốc độ di chuyển của nhân vật khi nhận input từ người chơi.

```csharp
public float gravity = -9.81f * 2;
```
- **Mô tả**: Biến công khai biểu thị gia tốc trọng trường, được nhân đôi so với giá trị thực tế (-9.81 m/s²) để tạo cảm giác rơi nhanh hơn.
- **Ý nghĩa**: Quy định tốc độ nhân vật rơi khi không chạm đất, mô phỏng trọng lực.

```csharp
public float jumpHeight = 3f;
```
- **Mô tả**: Biến công khai xác định độ cao tối đa khi nhân vật nhảy. Giá trị mặc định là 3 đơn vị.
- **Ý nghĩa**: Quyết định lực ban đầu để nhân vật nhảy lên.

```csharp
public Transform groundCheck;
```
- **Mô tả**: Tham chiếu đến một `Transform` xác định vị trí kiểm tra xem nhân vật có chạm đất hay không.
- **Ý nghĩa**: Được sử dụng để đặt vị trí của một hình cầu kiểm tra va chạm với mặt đất.

```csharp
public float groundDistance = 0.4f;
```
- **Mô tả**: Bán kính của hình cầu kiểm tra va chạm với mặt đất.
- **Ý nghĩa**: Xác định khoảng cách tối đa từ `groundCheck` để coi nhân vật là đang chạm đất.

```csharp
public LayerMask groundMask;
```
- **Mô tả**: Lớp (Layer) được sử dụng để xác định các đối tượng được coi là "mặt đất".
- **Ý nghĩa**: Đảm bảo chỉ các đối tượng thuộc layer được chọn (ví dụ: "Ground") được tính là mặt đất khi kiểm tra va chạm.

```csharp
Vector3 velocity;
```
- **Mô tả**: Lưu trữ vận tốc hiện tại của nhân vật, chủ yếu dùng để quản lý chuyển động theo trục y (nhảy và rơi).
- **Ý nghĩa**: Cho phép áp dụng trọng lực và lực nhảy một cách liên tục.

```csharp
bool isGrounded;
```
- **Mô tả**: Biến boolean xác định liệu nhân vật có đang chạm đất hay không.
- **Ý nghĩa**: Ngăn nhân vật nhảy khi đang ở trên không, đồng thời giúp reset vận tốc rơi khi chạm đất.

### Hàm
```csharp
void Update()
```
- **Mô tả**: Hàm được gọi mỗi khung hình, xử lý toàn bộ logic chuyển động của nhân vật bao gồm kiểm tra mặt đất, nhận input di chuyển, nhảy, và áp dụng trọng lực.
- **Ý nghĩa**: Là hàm chính điều khiển hành vi chuyển động của nhân vật trong game.

---

## Luồng hoạt động
1. **Kiểm tra chạm đất**:
   - Mỗi khung hình, hàm `Physics.CheckSphere` sử dụng vị trí của `groundCheck`, bán kính `groundDistance`, và `groundMask` để xác định xem nhân vật có đang chạm đất (`isGrounded = true`) hay không.
   - Nếu nhân vật chạm đất và vận tốc theo trục y âm (đang rơi), vận tốc y được đặt lại về `-2f` để tránh tích lũy vận tốc rơi từ các khung hình trước.

2. **Nhận input di chuyển**:
   - Input từ người chơi được lấy qua `Input.GetAxis("Horizontal")` (trái/phải) và `Input.GetAxis("Vertical")` (tiến/lùi).
   - Vector chuyển động (`move`) được tính bằng cách kết hợp các trục `transform.right` (trục x) và `transform.forward` (trục z) dựa trên input.

3. **Di chuyển nhân vật**:
   - `CharacterController.Move` được gọi để di chuyển nhân vật theo vector `move`, nhân với `speed` và `Time.deltaTime` để đảm bảo chuyển động mượt mà, độc lập với tốc độ khung hình.

4. **Xử lý nhảy**:
   - Nếu người chơi nhấn nút "Jump" (`Input.GetButtonDown("Jump")`) và nhân vật đang chạm đất (`isGrounded`), vận tốc y được tính theo công thức nhảy để tạo lực đẩy lên.

5. **Áp dụng trọng lực**:
   - Gia tốc trọng lực được cộng dồn vào `velocity.y` mỗi khung hình, mô phỏng hiện tượng rơi tự do.
   - `CharacterController.Move` được gọi lần nữa để áp dụng vận tốc theo trục y (bao gồm nhảy hoặc rơi).

---

## Liên hệ vật lý

### Công thức nhảy
Khi người chơi nhấn nút nhảy và nhân vật đang chạm đất, vận tốc ban đầu theo trục y được tính như sau:

$$
v_y = \sqrt{2 \cdot h \cdot |g|}
$$

- Trong đó:
  - $v_y$: Vận tốc ban đầu theo trục y (được gán cho `velocity.y`).
  - $h$: Độ cao nhảy (`jumpHeight`, mặc định là 3).
  - $g$: Gia tốc trọng trường (`gravity`, mặc định là -19.62 m/s², do nhân đôi -9.81).
  - $|g|$: Giá trị tuyệt đối của gia tốc trọng trường.

**Liên hệ với code**:
```csharp
velocity.y = Mathf.Sqrt(jumpHeight * -2f * gravity);
```
- Công thức trong code sử dụng `-2f * gravity` vì `gravity` là số âm, nên `-2f * gravity` tương đương với $2 \cdot |g|$.

### Công thức trọng lực
Gia tốc trọng lực được áp dụng liên tục mỗi khung hình:

$$
v_y = v_y + g \cdot \Delta t
$$

- Trong đó:
  - $v_y$: Vận tốc theo trục y (`velocity.y`).
  - $g$: Gia tốc trọng trường (`gravity`).
  - $\Delta t$: Thời gian giữa hai khung hình (`Time.deltaTime`).

**Liên hệ với code**:
```csharp
velocity.y += gravity * Time.deltaTime;
```
- Câu lệnh này cộng dồn gia tốc trọng lực vào vận tốc y, khiến nhân vật rơi dần khi ở trên không.

### Công thức di chuyển ngang
Chuyển động ngang được tính dựa trên input người chơi và tốc độ:

$$
\vec{d} = (\text{transform.right} \cdot x + \text{transform.forward} \cdot z) \cdot s \cdot \Delta t
$$

- Trong đó:
  - $\vec{d}$: Vector chuyển động của nhân vật (`move` trong code).
  - $x$: Input ngang từ người chơi (`Input.GetAxis("Horizontal")`).
  - $z$: Input dọc từ người chơi (`Input.GetAxis("Vertical")`).
  - $s$: Tốc độ di chuyển (`speed`).
  - $\Delta t$: Thời gian giữa hai khung hình (`Time.deltaTime`).

**Liên hệ với code**:
```csharp
Vector3 move = transform.right * x + transform.forward * z;
controller.Move(move * speed * Time.deltaTime);
```
- Vector `move` được tạo từ input và sau đó nhân với `speed` và `Time.deltaTime` để đảm bảo chuyển động mượt mà.

---

## Tổng kết
Lớp `PlayerMovement` cung cấp một hệ thống chuyển động hoàn chỉnh cho nhân vật người chơi trong Unity, bao gồm di chuyển ngang, nhảy, và rơi tự do. Code sử dụng `CharacterController` để xử lý va chạm và chuyển động một cách hiệu quả, đồng thời áp dụng các công thức vật lý đơn giản để mô phỏng hành vi tự nhiên. Các biến công khai như `speed`, `jumpHeight`, và `gravity` cho phép dễ dàng tùy chỉnh trong Unity Inspector.