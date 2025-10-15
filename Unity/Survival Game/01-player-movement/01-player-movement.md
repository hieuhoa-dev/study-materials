---
tags:
  - Doc
  - Unity
  - SurvialGame
---

# Hướng dẫn Unity: Tạo nhân vật và di chuyển cơ bản cho game sinh tồn 3D

## Giới thiệu ngắn gọn

Chào mừng bạn đến với chuỗi hướng dẫn tạo game sinh tồn 3D trong Unity! Trong phần này, chúng ta sẽ bắt đầu với những kiến thức cơ bản nhất: **thiết lập project, tạo nhân vật và triển khai hệ thống di chuyển cùng góc nhìn chuột**. Hướng dẫn này giả định bạn đã có một số kinh nghiệm cơ bản với Unity và lập trình C#.

## Mục tiêu của bài hướng dẫn

Sau khi hoàn thành bài hướng dẫn này, bạn sẽ có thể:

- Thiết lập một project Unity 3D mới.
    
- Tạo một đối tượng Player cơ bản với Character Controller.
    
- Thiết lập camera góc nhìn thứ nhất (First-Person Camera).
    
- Thực hiện di chuyển nhân vật (đi tới, lùi, trái, phải) và nhảy.
    
- Điều khiển góc nhìn nhân vật bằng chuột.
    

## Các bước thực hiện chi tiết

### 1. Thiết lập Project và Tạo Terrain

1. **Tạo Project mới**:
    
    - Mở Unity Hub.
        
    - Nhấn **New Project**.
        
    - Chọn template **3D Core**.
        
    - Đặt tên project là "3D Survival Game" (hoặc bất kỳ tên nào bạn muốn).
        
    - Nhấn **Create Project**.
        
2. **Tạo Terrain**:
    
    - Trong cửa sổ **Hierarchy**, click chuột phải -> **3D Object** -> **Terrain**.
        
    - Đây sẽ là mặt đất để nhân vật đứng lên. Bạn có thể giữ nguyên cài đặt mặc định cho terrain ở bước này [[01:13](http://www.youtube.com/watch?v=Nxg0vQk05os&t=73)].
        

---

### 2. Tạo Player Object

1. **Tạo Empty Object cho Player**:
    
    - Trong cửa sổ **Hierarchy**, click chuột phải -> **Create Empty**.
        
    - Đặt tên đối tượng này là `Player` [[01:28](http://www.youtube.com/watch?v=Nxg0vQk05os&t=88)].
        
    - **Reset** vị trí của đối tượng `Player` về (0,0,0) bằng cách click vào biểu tượng bánh răng ở góc trên bên phải của component Transform và chọn "Reset".
        
2. **Tạo Cylinder làm đại diện hình ảnh**:
    
    - Trong cửa sổ **Hierarchy**, click chuột phải vào đối tượng `Player` -> **3D Object** -> **Cylinder**.
        
    - Đối tượng Cylinder này sẽ là hình ảnh tạm thời cho nhân vật của bạn.
        
    - Đảm bảo Cylinder nằm ngay giữa đối tượng `Player` [[02:02](http://www.youtube.com/watch?v=Nxg0vQk05os&t=122)].
        
    - **Xóa component Capsule Collider** trên Cylinder [[02:07](http://www.youtube.com/watch?v=Nxg0vQk05os&t=127)].
        
3. **Thêm Character Controller**:
    
    - Chọn đối tượng `Player` trong Hierarchy.
        
    - Trong cửa sổ **Inspector**, nhấn **Add Component**.
        
    - Tìm và chọn **Character Controller** [[02:14](http://www.youtube.com/watch?v=Nxg0vQk05os&t=134)].
        
    - **Điều chỉnh Radius và Height** của Character Controller:
        
        - **Radius**: Đặt thành `0.38` (để khớp với kích thước của Cylinder) [[02:37](http://www.youtube.com/watch?v=Nxg0vQk05os&t=157)].
            
        - **Height**: Mặc định là `2`.
            
        - Di chuyển **Center Y** thành `1` (để đảm bảo collider nằm chính giữa và chạm đất) [[02:51](http://www.youtube.com/watch?v=Nxg0vQk05os&t=171)].
            

---

### 3. Thiết lập Camera góc nhìn thứ nhất (First-Person Camera)

1. **Gắn Main Camera vào Player**:
    
    - Trong cửa sổ **Hierarchy**, kéo đối tượng `Main Camera` vào bên trong đối tượng `Player` [[03:42](http://www.youtube.com/watch?v=Nxg0vQk05os&t=222)].
        
    - Chọn `Main Camera`.
        
    - **Reset Transform** của `Main Camera` [[03:52](http://www.youtube.com/watch?v=Nxg0vQk05os&t=232)].
        
    - **Điều chỉnh vị trí của Camera**:
        
        - **Position Y**: Đặt thành `1.5` hoặc `1.7` (để camera ngang tầm mắt của nhân vật) [[03:58](http://www.youtube.com/watch?v=Nxg0vQk05os&t=238)].
            

---

### 4. Thêm Script điều khiển

Bạn sẽ cần hai script để điều khiển chuột và di chuyển nhân vật. Video cung cấp link pastebin cho các script này [[04:47](http://www.youtube.com/watch?v=Nxg0vQk05os&t=287)].

1. **Tạo thư mục Scripts**:
    
    - Trong cửa sổ **Project**, click chuột phải -> **Create** -> **Folder**.
        
    - Đặt tên thư mục là `Scripts` [[04:56](http://www.youtube.com/watch?v=Nxg0vQk05os&t=296)].
        
2. **Tạo Scripts C#**:
    
    - Trong thư mục `Scripts`, click chuột phải -> **Create** -> **C# Script**.
        
    - Tạo script tên là `MouseMovement` [[05:05](http://www.youtube.com/watch?v=Nxg0vQk05os&t=305)].
        
    - Tạo script tên là `PlayerMovement` [[05:05](http://www.youtube.com/watch?v=Nxg0vQk05os&t=305)].
        
3. **Copy mã nguồn**:
    
    - Mở hai script vừa tạo trong Visual Studio [[05:28](http://www.youtube.com/watch?v=Nxg0vQk05os&t=328)].
        
    - Truy cập các link pastebin (kiểm tra phần mô tả video nếu link không được cung cấp trực tiếp ở đây) và copy nội dung tương ứng vào từng script. **Lưu ý: Chỉ copy phần code bên trong class, không copy `using` statements và khai báo class ban đầu nếu chúng đã tồn tại** [[05:51](http://www.youtube.com/watch?v=Nxg0vQk05os&t=351)].
        
        - Đối với `MouseMovement.cs`:
            
            - Copy code từ Pastebin của MouseMovement vào file `MouseMovement.cs`, dán vào giữa cặp dấu `{}` của class `MouseMovement`.
                
        - Đối với `PlayerMovement.cs`:
            
            - Copy code từ Pastebin của PlayerMovement vào file `PlayerMovement.cs`, dán vào giữa cặp dấu `{}` của class `PlayerMovement`.
                
    - **Lưu cả hai script**.
        

---

### 5. Cấu hình Scripts trên Player

1. **Gán Scripts vào Player**:
    
    - Kéo và thả cả hai script `MouseMovement` và `PlayerMovement` từ thư mục `Scripts` vào đối tượng `Player` trong Hierarchy (hoặc vào cửa sổ Inspector của `Player`) [[07:14](http://www.youtube.com/watch?v=Nxg0vQk05os&t=434)].
        
    - Bạn sẽ thấy các biến public của script xuất hiện trong Inspector của `Player`.
        
2. **Cấu hình `MouseMovement`**:
    
    - **Mouse Sensitivity**: Giá trị mặc định là `100`. Bạn có thể tăng lên `200` hoặc hơn tùy theo sở thích để có cảm giác mượt mà hơn [[07:56](http://www.youtube.com/watch?v=Nxg0vQk05os&t=476)].
        
3. **Cấu hình `PlayerMovement`**:
    
    - **Speed**: Mặc định là `12` [[24:25](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1465)].
        
    - **Gravity**: Mặc định là `-19.62` (9.81 * 2) [[24:33](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1473)].
        
    - **Jump Height**: Mặc định là `3` [[24:25](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1465)].
        
    - **Step Offset**: Đặt khoảng `0.7` để nhân vật có thể leo lên các bậc nhỏ [[23:20](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1400)].
        
    - **Ground Check**:
        
        - Trong đối tượng `Player`, click chuột phải -> **Create Empty**. Đặt tên là `GroundCheck` [[25:16](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1516)].
            
        - Kéo đối tượng `GroundCheck` này vào ô **Ground Check** trong component `PlayerMovement` trên `Player` [[25:34](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1534)].
            
        - **Đặt vị trí của `GroundCheck`**:
            
            - Chọn `GroundCheck`.
                
            - **Position Y**: Đặt thành `-0.9` (hoặc thấp hơn một chút so với chân nhân vật) [[26:33](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1593)].
                
        - **Ground Distance**: Giữ `0.4` [[26:21](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1581)].
            
    - **Ground Mask**:
        
        - Trong cửa sổ **Inspector** của `PlayerMovement` script, click vào ô **Ground Mask**.
            
        - Chọn **Add Layer...** [[42:18](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2538)].
            
        - Tạo một Layer mới tên là `Ground` [[42:26](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2546)].
            
        - Quay lại `PlayerMovement` script trên `Player`, click lại vào ô **Ground Mask** và chọn layer `Ground` bạn vừa tạo [[42:36](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2556)].
            
    - **Controller**:
        
        - Kéo component **Character Controller** từ đối tượng `Player` (nằm ngay dưới Transform) vào ô **Controller** trong component `PlayerMovement` trên `Player` [[36:21](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2181)].
            

---

### 6. Gán Layer cho Terrain

Để tính năng nhảy và kiểm tra mặt đất hoạt động, bạn cần gán layer `Ground` cho terrain.

1. Chọn đối tượng `Terrain` trong Hierarchy.
    
2. Trong cửa sổ **Inspector**, click vào menu thả xuống **Layer**.
    
3. Chọn layer `Ground` bạn vừa tạo [[42:18](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2538)].
    
    - Khi được hỏi "Do you want to change children layers as well?", chọn **No, this object only**.
        

---

### 7. Chạy thử và điều chỉnh

1. Nhấn nút **Play** trong Unity Editor [[43:21](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2601)].
    
2. Kiểm tra:
    
    - Bạn có thể điều khiển góc nhìn bằng chuột (nhìn lên, xuống, trái, phải) [[20:58](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1258)].
        
    - Nhân vật có thể di chuyển bằng các phím W, A, S, D [[38:25](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2305)].
        
    - Nhân vật có thể nhảy bằng phím Space [[43:21](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2601)].
        
    - Kiểm tra giới hạn góc nhìn dọc (không nhìn được quá 90 độ lên hoặc xuống) [[21:13](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1273)].
        

---

## Lưu ý, mẹo hoặc lỗi thường gặp

- **Vị trí Camera**: Đảm bảo camera được đặt đúng vị trí "mắt" của nhân vật để có trải nghiệm góc nhìn thứ nhất tốt nhất.
    
- **Ground Check**: Vị trí của đối tượng `GroundCheck` và giá trị `Ground Distance` rất quan trọng. Nếu `GroundCheck` quá cao hoặc `Ground Distance` quá lớn, nhân vật có thể "nhảy" khi đang lơ lửng trên không.
    
- **Layer `Ground`**: Luôn đảm bảo tất cả các đối tượng mà nhân vật có thể đứng lên (terrain, platform, cầu thang) đều được gán layer `Ground` để hệ thống nhảy hoạt động chính xác [[43:04](http://www.youtube.com/watch?v=Nxg0vQk05os&t=2584)].
    
- **Mouse Sensitivity**: Nếu góc nhìn quá nhanh hoặc quá chậm, hãy điều chỉnh biến `Mouse Sensitivity` trong Inspector của script `MouseMovement` trên đối tượng `Player` [[22:12](http://www.youtube.com/watch?v=Nxg0vQk05os&t=1332)].
    
- **Character Controller**: Character Controller là một cách tuyệt vời để di chuyển nhân vật mà không cần quan tâm đến các va chạm vật lý phức tạp với Rigidbody cho các game góc nhìn thứ nhất đơn giản.
    

---

## Kết luận / gợi ý mở rộng

Chúc mừng! Bạn đã hoàn thành việc thiết lập hệ thống di chuyển và góc nhìn cơ bản cho nhân vật trong game sinh tồn 3D của mình. Đây là nền tảng vững chắc để phát triển game.

Trong các phần tiếp theo của series, bạn có thể học cách:

- Tạo môi trường game chi tiết hơn với cây cối, cỏ, v.v.
    
- Thêm các tương tác với môi trường.
    
- Triển khai hệ thống tồn kho, craft đồ, v.v.
    

Tiếp tục khám phá và thử nghiệm với các giá trị khác nhau trong Inspector để hiểu rõ hơn về cách chúng ảnh hưởng đến hành vi của nhân vật nhé!

---

[Video gốc: 3D Survival Game Tutorial | Unity | Part 1: Getting Started & Player Movement ](https://youtu.be/Nxg0vQk05os?si=usO2QGkAsbP4Vus0)