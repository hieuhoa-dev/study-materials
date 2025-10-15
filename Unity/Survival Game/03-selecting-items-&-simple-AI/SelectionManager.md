---
tags:
  - Unity
  - Code
  - SurvialGame
---
# SelectionManager

## Mục đích
Lớp `SelectionManager` được sử dụng trong Unity để quản lý việc chọn và tương tác với các đối tượng trong cảnh thông qua con trỏ chuột. Script sử dụng raycasting từ camera chính để phát hiện các đối tượng có thành phần `InteractableObject`. Khi con trỏ chuột trỏ vào một đối tượng có thể tương tác và người chơi ở trong phạm vi, nó hiển thị giao diện người dùng (UI) với thông tin về đối tượng đó. Script này được thiết kế theo mô hình Singleton để đảm bảo chỉ có một instance duy nhất trong cảnh.

## Biến và hàm quan trọng

### Biến
```csharp
public static SelectionManager Instance { set; get; }
```
- **Mô tả**: Biến tĩnh để lưu trữ instance duy nhất của `SelectionManager` (mô hình Singleton).
- **Ý nghĩa**: Cho phép các script khác truy cập vào `SelectionManager` mà không cần tham chiếu trực tiếp, đảm bảo chỉ có một instance tồn tại.

```csharp
public bool onTarget;
```
- **Mô tả**: Cờ boolean công khai xác định xem con trỏ chuột có đang trỏ vào một đối tượng có thể tương tác (`InteractableObject`) và người chơi có trong phạm vi tương tác hay không.
- **Ý nghĩa**: Điều khiển trạng thái hiển thị UI và logic tương tác với đối tượng.

```csharp
public GameObject interaction_Info_UI;
```
- **Mô tả**: Tham chiếu đến `GameObject` của UI hiển thị thông tin về đối tượng tương tác.
- **Ý nghĩa**: Cho phép bật/tắt UI để hiển thị thông tin như tên đối tượng khi con trỏ chuột trỏ vào.

```csharp
TMP_Text interaction_text;
```
- **Mô tả**: Tham chiếu đến thành phần `TMP_Text` (TextMeshPro) trong `interaction_Info_UI` để hiển thị tên của đối tượng tương tác.
- **Ý nghĩa**: Cập nhật nội dung văn bản trên UI dựa trên thông tin từ `InteractableObject`.

### Hàm
```csharp
private void Start()
```
- **Mô tả**: Hàm khởi tạo được gọi khi đối tượng được tạo. Đặt `onTarget` thành `false` và lấy tham chiếu đến `TMP_Text` từ `interaction_Info_UI`.
- **Ý nghĩa**: Khởi tạo trạng thái ban đầu và thiết lập tham chiếu cho UI.

```csharp
void Awake()
```
- **Mô tả**: Hàm được gọi trước `Start` để thực hiện mô hình Singleton. Nếu đã tồn tại một instance khác, hủy đối tượng hiện tại; nếu không, gán instance hiện tại cho `Instance`.
- **Ý nghĩa**: Đảm bảo chỉ có một `SelectionManager` trong cảnh, tránh xung đột.

```csharp
void Update()
```
- **Mô tả**: Hàm được gọi mỗi khung hình, thực hiện raycasting từ vị trí con trỏ chuột trên màn hình để kiểm tra đối tượng tương tác:
  - Tạo một tia (`Ray`) từ camera chính dựa trên vị trí chuột.
  - Nếu tia chạm vào một đối tượng (`RaycastHit`), kiểm tra xem đối tượng có thành phần `InteractableObject` và `playerInRange` là `true` hay không.
  - Nếu đúng, cập nhật `onTarget`, hiển thị UI với tên đối tượng.
  - Nếu không, đặt `onTarget` thành `false` và ẩn UI.
- **Ý nghĩa**: Xử lý logic chọn đối tượng và cập nhật UI theo thời gian thực dựa trên vị trí chuột.

## Luồng hoạt động
1. **Khởi tạo (Awake)**:
   - Kiểm tra xem đã có instance của `SelectionManager` hay chưa. Nếu có, hủy đối tượng hiện tại; nếu không, gán đối tượng hiện tại làm `Instance`.

2. **Khởi tạo (Start)**:
   - Đặt `onTarget = false`.
   - Lấy tham chiếu đến `TMP_Text` từ `interaction_Info_UI` để chuẩn bị hiển thị văn bản.

3. **Mỗi khung hình (Update)**:
   - Tạo một tia từ camera chính qua vị trí con trỏ chuột (`Input.mousePosition`).
   - Thực hiện raycasting để kiểm tra va chạm với đối tượng trong cảnh.
   - Nếu tia chạm vào một đối tượng:
     - Lấy `InteractableObject` từ đối tượng va chạm.
     - Nếu đối tượng có `InteractableObject` và `playerInRange` là `true`:
       - Đặt `onTarget = true`.
       - Cập nhật văn bản UI với tên đối tượng (`interactable.GetItemName()`).
       - Hiển thị `interaction_Info_UI`.
     - Nếu không, đặt `onTarget = false` và ẩn UI.
   - Nếu tia không chạm vào đối tượng nào:
     - Đặt `onTarget = false` và ẩn UI.

## Liên hệ vật lý
Script sử dụng raycasting để xác định đối tượng mà con trỏ chuột trỏ tới. Công thức raycasting có thể được mô tả như sau:

$$
\vec{r}(t) = \vec{o} + t \cdot \vec{d}
$$

- Trong đó:
  - $\vec{r}(t)$: Vị trí của điểm trên tia tại tham số $t$.
  - $\vec{o}$: Điểm gốc của tia (vị trí của camera chính, lấy từ `Camera.main.transform.position`).
  - $\vec{d}$: Hướng của tia, được tính từ `Camera.main.ScreenPointToRay(Input.mousePosition)`.
  - $t$: Khoảng cách từ gốc tia đến điểm va chạm (nếu có).

Raycasting được thực hiện thông qua `Physics.Raycast`, trả về `RaycastHit` chứa thông tin về đối tượng va chạm (nếu có), bao gồm `hit.transform` để truy cập đối tượng.

## Ghi chú
- Script giả định rằng các đối tượng tương tác có thành phần `InteractableObject` với phương thức `GetItemName()` và biến `playerInRange`.
- `interaction_Info_UI` phải có thành phần `TMP_Text` để hiển thị văn bản, nếu không sẽ gây lỗi.
- Raycasting sử dụng `Physics.Raycast` mà không giới hạn khoảng cách hoặc layer, có thể cần tinh chỉnh để tối ưu hiệu suất hoặc tập trung vào các layer cụ thể.
- Mô hình Singleton đảm bảo tính duy nhất của `SelectionManager`, nhưng cần đảm bảo rằng `GameObject` gắn script không bị hủy trong quá trình chuyển cảnh (có thể cần `DontDestroyOnLoad` nếu muốn giữ instance qua các cảnh).