---
tags:
  - Doc
  - Unity
  - SurvialGame
---

##  Giới thiệu

Chào mừng bạn đến với hướng dẫn tạo cảnh quan 3D trong Unity! Trong series hướng dẫn phát triển game sinh tồn này, chúng ta sẽ cùng nhau tạo ra một môi trường game sống động, từ việc định hình địa hình cho đến thêm cây cối, cỏ và các chi tiết khác. Bài hướng dẫn này tập trung vào việc sử dụng Terrain Tool mạnh mẽ của Unity để xây dựng một cảnh quan rộng lớn và đẹp mắt, là nền tảng cho thế giới game của bạn.

Mục tiêu của bài hướng dẫn

- Hiểu và sử dụng các công cụ Terrain cơ bản trong Unity.
    
- Tạo và chỉnh sửa địa hình (núi, đồi, thung lũng).
    
- Thêm và vẽ các lớp texture lên địa hình.
    
- Trang trí cảnh quan với cây cối, cỏ và các chi tiết nhỏ.
    
- Cài đặt vật liệu Skybox để tạo bầu trời và hiệu ứng ánh sáng phù hợp.
    

Các bước thực hiện chi tiết

Dưới đây là các bước chi tiết để bạn có thể tự mình xây dựng cảnh quan trong Unity:

### 1. Chuẩn bị Assets

Trước khi bắt đầu, bạn nên tải xuống một số gói asset miễn phí hoặc trả phí từ Unity Asset Store để làm phong phú thêm môi trường của mình. Video gợi ý các gói sau:

- **Terrain Tools Sample Asset Pack:** Cung cấp nhiều loại brush và texture cho địa hình.
    
- **Fantasy Landscape:** Bao gồm cây cối, cỏ, mesh địa hình theo phong cách fantasy.
    
- **Fantasy Skybox:** Cung cấp nhiều loại skybox cho các thời điểm khác nhau trong ngày.
    

Sau khi tải về, hãy **Import** chúng vào dự án Unity của bạn.

### 2. Thêm và chỉnh sửa Texture cho Terrain

Để thêm một mặt phẳng địa hình mới vào dự án của bạn, hãy điều hướng đến **Hierarchy**, nhấp chuột phải, chọn **3D Object** rồi chọn **Terrain**.

1. **Chọn Terrain:** Trong cửa sổ Hierarchy, chọn đối tượng `Terrain` vừa tạo.
    
2. **Mở công cụ Paint Terrain:** Trong cửa sổ Inspector, bạn sẽ thấy các công cụ Terrain. Nhấp vào biểu tượng **cọ vẽ (Paint Terrain)** [[03:34](http://www.youtube.com/watch?v=99IecSRWA5Y&t=214)].
    
3. **Thêm lớp Texture đầu tiên (Grass):**
    
    - Chọn **Paint Texture** từ menu thả xuống.
        
    - Nhấp vào **Edit Terrain Layers** > **Add Layer...**.
        
    - Chọn một texture cỏ phù hợp (ví dụ: `Terrain Grass` từ gói Fantasy Skybox) [[04:00](http://www.youtube.com/watch?v=99IecSRWA5Y&t=240)]. Texture này sẽ tự động được áp dụng cho toàn bộ địa hình.
        
4. **Thêm các lớp Texture khác (Đường, Đá):**
    
    - Lặp lại bước trên để thêm các lớp texture khác (ví dụ: `Layer Ground Road` cho đường) [[05:00](http://www.youtube.com/watch?v=99IecSRWA5Y&t=300)].
        
    - Sau khi thêm, chọn texture mong muốn từ danh sách.
        
    - Chọn một **Brush** phù hợp và điều chỉnh **Brush Size** (kích thước cọ), **Opacity** (độ đậm nhạt) [[05:55](http://www.youtube.com/watch?v=99IecSRWA5Y&t=355)].
        
    - Bắt đầu vẽ lên địa hình để tạo các khu vực có texture khác nhau (ví dụ: tạo đường đi) [[06:20](http://www.youtube.com/watch?v=99IecSRWA5Y&t=380)].
        

### 3. Điêu khắc địa hình (Sculpting Terrain)

Để tạo núi, đồi, thung lũng:

1. **Chọn công cụ Raise or Lower Terrain:** Trong phần công cụ Terrain, chọn biểu tượng **cọ vẽ (Paint Terrain)** và chọn **Raise or Lower Terrain** từ menu thả xuống [[07:41](http://www.youtube.com/watch?v=99IecSRWA5Y&t=461)].
    
2. **Chọn Brush và điều chỉnh:**
    
    - Chọn một loại **Brush** phù hợp (ví dụ: brush có dạng tròn, mềm mại để tạo đồi, hoặc brush sắc cạnh để tạo núi) [[07:50](http://www.youtube.com/watch?v=99IecSRWA5Y&t=470)].
        
    - Điều chỉnh **Brush Size** và **Opacity** (độ mạnh của tác động). Opacity cao sẽ tạo ra sự thay đổi đột ngột, Opacity thấp sẽ tạo ra sự thay đổi mượt mà hơn.
        
3. **Điêu khắc:** Nhấp và giữ chuột trên địa hình để nâng cao (Raise) hoặc nhấn giữ **Shift** và nhấp chuột để hạ thấp (Lower) địa hình [[08:17](http://www.youtube.com/watch?v=99IecSRWA5Y&t=497)], [[11:07](http://www.youtube.com/watch?v=99IecSRWA5Y&t=667)].
    

### 4. Thêm chi tiết (Cỏ, Hoa)

1. **Chọn công cụ Paint Details:** Trong phần công cụ Terrain, chọn biểu tượng **cọ vẽ (Paint Trees)** và chọn **Paint Details** [[13:09](http://www.youtube.com/watch?v=99IecSRWA5Y&t=789)].
    
2. **Thêm Detail Mesh (Cỏ/Hoa):**
    
    - Nhấp vào **Edit Details** > **Add Grass Texture** (đối với cỏ) hoặc **Add Detail Mesh** (đối với các chi tiết 3D nhỏ như hoa, đá).
        
    - Chọn một mesh cỏ hoặc hoa từ gói asset của bạn (ví dụ: Grass Mesh) [[13:36](http://www.youtube.com/watch?v=99IecSRWA5Y&t=816)].
        
    - Điều chỉnh các thông số như **Min Width**, **Max Width**, **Min Height**, **Max Height** để tạo sự đa dạng về kích thước [[17:45](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1065)].
        
    - Nhấp **Add**.
        
3. **Vẽ chi tiết lên địa hình:**
    
    - Chọn mesh đã thêm.
        
    - Điều chỉnh **Brush Size**, **Opacity** và **Target Strength** [[14:17](http://www.youtube.com/watch?v=99IecSRWA5Y&t=857)].
        
    - Bắt đầu vẽ lên địa hình để phủ cỏ hoặc hoa.
        
    - Để xóa, nhấn giữ **Shift** và vẽ [[15:45](http://www.youtube.com/watch?v=99IecSRWA5Y&t=945)].
        
4. **Điều chỉnh hiệu ứng gió (Wind Settings):**
    
    - Để thay đổi cách gió tương tác với cỏ và cây, vào **Terrain** trong Inspector, sau đó tìm đến mục **Wind Settings** [[18:53](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1133)].
        
    - Điều chỉnh **Speed** và **Size** của gió để có hiệu ứng mong muốn [[19:00](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1140)].
        

### 5. Thêm cây cối (Trees)

Có hai cách để thêm cây:

#### Cách 1: Sử dụng công cụ Paint Trees (Không tương tác)

Cách này nhanh chóng và hiệu quả cho những cây chỉ mang tính trang trí.

1. **Chọn công cụ Paint Trees:** Trong phần công cụ Terrain, chọn biểu tượng **cọ vẽ (Paint Trees)** [[21:21](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1281)].
    
2. **Thêm loại cây:**
    
    - Nhấp vào **Edit Trees** > **Add Tree...**.
        
    - Chọn một loại cây từ gói asset của bạn (ví dụ: `Perk Tree`) [[21:42](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1302)].
        
    - Nhấp **Add**.
        
3. **Vẽ cây:**
    
    - Chọn loại cây đã thêm.
        
    - Điều chỉnh **Brush Size** và **Tree Density** (mật độ cây) [[21:53](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1313)].
        
    - Bắt đầu vẽ lên địa hình.
        
    - Để xóa, nhấn giữ **Shift** và vẽ [[22:14](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1334)].
        
    - Bạn cũng có thể sử dụng **Mass Place Trees** để phân bố cây ngẫu nhiên trên toàn bộ địa hình [[23:21](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1401)].
        

#### Cách 2: Kéo thả Prefab cây vào cảnh (Tương tác)

Nếu bạn muốn người chơi có thể tương tác với cây (chặt cây, thu thập tài nguyên), bạn cần sử dụng cách này.

1. **Xóa cây đã vẽ (nếu có):** Nếu bạn đã vẽ cây bằng công cụ Paint Trees và muốn chúng tương tác được, hãy xóa chúng đi bằng cách nhấn giữ Shift và vẽ [[24:45](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1485)].
    
2. **Kéo thả Prefab:** Mở thư mục chứa Prefab cây trong dự án của bạn (thường là trong các gói asset đã import).
    
3. **Kéo và thả từng Prefab cây vào Scene View:** Mỗi cây được thả vào sẽ trở thành một GameObject độc lập trong Hierarchy [[25:01](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1501)]. Điều này cho phép bạn gắn các script tương tác (ví dụ: script chặt cây) vào từng đối tượng cây riêng lẻ.
    

### 6. Cài đặt Skybox

Để tạo bầu trời và hiệu ứng ánh sáng cho cảnh quan:

1. **Mở cửa sổ Lightning Settings:** Trong menu Unity, chọn **Window** > **Rendering** > **Lightning** [[29:20](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1760)].
    
2. **Chọn Skybox Material:** Trong cửa sổ Lightning, tìm đến mục **Environment** và kéo thả vật liệu Skybox mong muốn (ví dụ: từ gói Fantasy Skybox) vào ô **Skybox Material** [[29:29](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1769)].
    
3. Bạn có thể điều chỉnh các cài đặt ánh sáng khác tại đây, cũng như bật/tắt **Fog** [[30:16](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1816)].
    

Lưu ý, mẹo hoặc lỗi thường gặp

- **Hiệu suất:** Vẽ quá nhiều chi tiết (cỏ, hoa) hoặc cây có thể ảnh hưởng đến hiệu suất game. Hãy cân nhắc điều chỉnh mật độ và khoảng cách vẽ.
    
- **Quản lý Assets:** Sắp xếp các texture, mesh, prefab của bạn vào các thư mục rõ ràng để dễ dàng quản lý.
    
- **Thử nghiệm và điều chỉnh:** Đừng ngại thử nghiệm với các loại brush, opacity và cài đặt khác nhau để đạt được hiệu ứng mong muốn. Việc thiết kế cảnh quan đòi hỏi thời gian và sự kiên nhẫn.
    
- **Kích thước Terrain:** Bạn có thể thay đổi kích thước của Terrain bằng cách chọn Terrain, sau đó vào biểu tượng cài đặt (bánh răng) trong Inspector và điều chỉnh **Terrain Width** và **Terrain Length** [[09:21](http://www.youtube.com/watch?v=99IecSRWA5Y&t=561)]. Hoặc bạn có thể tạo nhiều Terrain liền kề để mở rộng thế giới [[09:29](http://www.youtube.com/watch?v=99IecSRWA5Y&t=569)].
    

Kết luận / gợi ý mở rộng

Chúc mừng! Giờ đây bạn đã có thể tạo ra một cảnh quan 3D cơ bản và đẹp mắt trong Unity. Đây là một bước tiến quan trọng trong việc xây dựng thế giới game của riêng bạn.

**Gợi ý mở rộng:**

- **Thêm hiệu ứng Post-processing:** Sử dụng các gói Post Processing Stack để thêm các hiệu ứng như bloom, vignette, color grading, v.v., giúp cảnh quan trở nên ấn tượng hơn [[28:53](http://www.youtube.com/watch?v=99IecSRWA5Y&t=1733)].
    
- **Thêm hệ thống thời tiết:** Tích hợp hệ thống thời tiết (mưa, tuyết, sương mù) để tăng tính chân thực.
    
- **Thêm Water (Nước):** Tạo sông, hồ hoặc biển bằng cách sử dụng các tài nguyên nước từ Asset Store hoặc tự tạo.
    
- **Tối ưu hóa hiệu suất:** Tìm hiểu về LOD (Level of Detail) và Occlusion Culling để tối ưu hóa hiệu suất cho các cảnh quan lớn.
    

Hãy tiếp tục khám phá và sáng tạo với Terrain Tool của Unity để biến ý tưởng của bạn thành hiện thực!

[Video gốc: 3D Survival Game Tutorial | Unity | Part 2: Creating the Landscape, using the Terrain Tool](https://youtu.be/99IecSRWA5Y?si=xRLbUzaHngH9kIeY)