---
tags:
  - Unity
  - Code
  - SurvialGame
---

# InteractableObject

## Mục đích
Lớp `InteractableObject` được sử dụng trong Unity để quản lý các đối tượng có thể tương tác trong cảnh, chẳng hạn như vật phẩm mà người chơi có thể nhặt. Script kiểm tra xem người chơi có trong phạm vi tương tác hay không thông qua `OnTriggerEnter` và `OnTriggerExit`, đồng thời xử lý hành động nhặt vật phẩm khi người chơi nhấn chuột trái. Đối tượng sẽ bị hủy sau khi được nhặt, mô phỏng việc thêm vào kho đồ (inventory).

## Biến và hàm quan trọng

### Biến
```csharp
public bool playerInRange;
```
- **Mô tả**: Cờ boolean công khai xác định xem người chơi có nằm trong phạm vi tương tác của đối tượng hay không.
- **Ý nghĩa**: Điều khiển khả năng tương tác với đối tượng, được cập nhật dựa trên sự kiện va chạm với người chơi.

```csharp
public string ItemName;
```
- **Mô tả**: Chuỗi công khai lưu trữ tên của vật phẩm, có thể được đặt trong Unity Inspector.
- **Ý nghĩa**: Cung cấp thông tin về vật phẩm để hiển thị trên UI (thông qua `SelectionManager`) hoặc sử dụng trong các hệ thống khác như kho đồ.

### Hàm
```csharp
public string GetItemName()
```
- **Mô tả**: Trả về giá trị của biến `ItemName`.
- **Ý nghĩa**: Cho phép các script khác (như `SelectionManager`) truy xuất tên vật phẩm để hiển thị trên UI.

```csharp
void Update()
```
- **Mô tả**: Hàm được gọi mỗi khung hình, kiểm tra điều kiện để nhặt vật phẩm:
  - Người chơi nhấn chuột trái (`Input.GetKeyDown(KeyCode.Mouse0)`).
  - `playerInRange` là `true`.
  - Đối tượng có tag là `"Item"`.
  - `SelectionManager.Instance.onTarget` là `true`.
  - Nếu các điều kiện được đáp ứng, in thông báo `"Item add to inventory"` vào console và hủy đối tượng.
- **Ý nghĩa**: Xử lý logic nhặt vật phẩm dựa trên đầu vào của người chơi và trạng thái tương tác.

```csharp
private void OnTriggerEnter(Collider other)
```
- **Mô tả**: Hàm được gọi khi một `Collider` khác đi vào vùng kích hoạt (`Trigger`) của đối tượng. Nếu `Collider` có tag `"Player"`, đặt `playerInRange = true`.
- **Ý nghĩa**: Phát hiện khi người chơi vào phạm vi tương tác của vật phẩm.

```csharp
private void OnTriggerExit(Collider other)
```
- **Mô tả**: Hàm được gọi khi một `Collider` rời khỏi vùng kích hoạt. Nếu `Collider` có tag `"Player"`, đặt `playerInRange = false`.
- **Ý nghĩa**: Phát hiện khi người chơi rời khỏi phạm vi tương tác của vật phẩm.

## Luồng hoạt động
1. **Khởi tạo**:
   - Script không có hàm `Start` hoặc `Awake`, nên các giá trị ban đầu của `playerInRange` và `ItemName` được thiết lập trong Unity Inspector hoặc mặc định là `false` và chuỗi rỗng.

2. **Sự kiện va chạm**:
   - Khi người chơi (có tag `"Player"`) đi vào vùng kích hoạt (`Trigger`) của đối tượng, `OnTriggerEnter` đặt `playerInRange = true`.
   - Khi người chơi rời khỏi vùng kích hoạt, `OnTriggerExit` đặt `playerInRange = false`.

3. **Mỗi khung hình (Update)**:
   - Kiểm tra xem người chơi có nhấn chuột trái (`Mouse0`) hay không.
   - Nếu các điều kiện sau được thỏa mãn:
     - `playerInRange` là `true`.
     - Đối tượng có tag `"Item"`.
     - `SelectionManager.Instance.onTarget` là `true` (tức là con trỏ chuột đang trỏ vào đối tượng, do `SelectionManager` xác định).
   - In thông báo `"Item add to inventory"` vào console và hủy đối tượng (`Destroy(gameObject)`).

4. **Truy xuất tên vật phẩm**:
   - Các script khác (như `SelectionManager`) có thể gọi `GetItemName()` để lấy `ItemName` và hiển thị trên UI.

## Liên hệ vật lý
Script sử dụng hệ thống va chạm của Unity thông qua `OnTriggerEnter` và `OnTriggerExit` để phát hiện người chơi trong phạm vi tương tác. Đối tượng cần có một `Collider` được đặt ở chế độ `Is Trigger` để kích hoạt các sự kiện này.

Không có công thức vật lý cụ thể trong script, nhưng phạm vi tương tác được xác định bởi kích thước và hình dạng của `Collider` (thường là `SphereCollider` hoặc `BoxCollider`) gắn trên đối tượng. Khoảng cách tương tác có thể được biểu diễn như:

$$
d = \|\vec{p}_{\text{player}} - \vec{p}_{\text{object}}\|
$$

- Trong đó:
  - $d$: Khoảng cách giữa người chơi và đối tượng.
  - $\vec{p}_{\text{player}}$: Vị trí của người chơi (`other.transform.position` trong `OnTriggerEnter/Exit`).
  - $\vec{p}_{\text{object}}$: Vị trí của đối tượng (`transform.position`).
  - Nếu $d$ nhỏ hơn bán kính hoặc kích thước của `Collider`, `OnTriggerEnter` được gọi; khi $d$ vượt quá, `OnTriggerExit` được gọi.

## Ghi chú
- Script yêu cầu đối tượng có tag `"Item"` để nhặt được, cần đảm bảo tag này được thiết lập trong Unity.
- `SelectionManager.Instance` phải tồn tại và hoạt động chính xác để kiểm tra `onTarget`, nếu không logic nhặt vật phẩm sẽ không hoạt động.
- Việc hủy đối tượng (`Destroy(gameObject)`) giả định vật phẩm chỉ được nhặt một lần; nếu cần tái sử dụng, có thể thay bằng vô hiệu hóa (`SetActive(false)`) hoặc logic kho đồ phức tạp hơn.
- `Debug.Log` hiện chỉ là placeholder; trong một hệ thống hoàn chỉnh, cần tích hợp với một hệ thống kho đồ thực tế.
- `Collider` của đối tượng phải được đặt là `Trigger` và có kích thước phù hợp để xác định phạm vi tương tác.