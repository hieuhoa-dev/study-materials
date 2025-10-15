---
tags:
  - Doc
  - Regex
---

---
# 📘 Tài liệu học Regex

## 1. Giới thiệu

**Regex (Regular Expression)** là một ngôn ngữ dùng để tìm kiếm, so khớp và xử lý chuỗi văn bản dựa trên mẫu (pattern). Regex thường được dùng trong:

- Tìm kiếm văn bản (search).
    
- Thay thế nội dung (replace).
    
- Kiểm tra dữ liệu đầu vào (validation, ví dụ: email, số điện thoại).
    
- Phân tích và tách chuỗi (string parsing).
    

---

## 2. Cú pháp cơ bản

|Ký hiệu|Ý nghĩa|Ví dụ|Kết quả|
|---|---|---|---|
|`.`|Bất kỳ ký tự nào (trừ newline)|`a.c`|Khớp `abc`, `axc`, nhưng không khớp `ac`|
|`^`|Bắt đầu chuỗi|`^hello`|Khớp `hello world` nhưng không khớp `say hello`|
|`$`|Kết thúc chuỗi|`world$`|Khớp `hello world`|
|`*`|Lặp 0 hoặc nhiều lần|`ab*`|Khớp `a`, `ab`, `abb`, `abbb`|
|`+`|Lặp ít nhất 1 lần|`ab+`|Khớp `ab`, `abb`, nhưng không khớp `a`|
|`?`|0 hoặc 1 lần|`ab?`|Khớp `a`, `ab`|
|`{n}`|Lặp đúng n lần|`a{3}`|Khớp `aaa`|
|`{n,}`|Lặp ít nhất n lần|`a{2,}`|Khớp `aa`, `aaa`, `aaaa...`|
|`{n,m}`|Lặp từ n đến m lần|`a{2,4}`|Khớp `aa`, `aaa`, `aaaa`|
|`[]`|Một ký tự trong tập|`[abc]`|Khớp `a`, `b`, hoặc `c`|
|`[^]`|Ngoại trừ trong tập|`[^abc]`|Khớp mọi ký tự trừ `a`, `b`, `c`|
|`\d`|Số (digit) [0-9]|`\d{2}`|Khớp `12`, `45`|
|`\w`|Ký tự chữ và số [a-zA-Z0-9_]|`\w+`|Khớp `hello123`|
|`\s`|Khoảng trắng (space, tab, newline)|`\s+`|Khớp , `\t`, `\n`|
|`\D`|Không phải số|`\D+`|Khớp `abc`|
|`\W`|Không phải chữ/số|`\W+`|Khớp `@#$`|
|`\S`|Không phải khoảng trắng|`\S+`|Khớp `hello`|
|`|`|Hoặc (OR)|`cat|
|`()`|Nhóm|`(abc)+`|Khớp `abc`, `abcabc`|

---

## 3. Các ví dụ thông dụng

### 3.1. Kiểm tra Email

```regex
^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$
```

- `^[\w.-]+` : bắt đầu bằng chữ, số, dấu gạch dưới, chấm, hoặc gạch ngang.
    
- `@` : có ký tự @.
    
- `[\w.-]+` : tên miền.
    
- `\.[a-zA-Z]{2,}$` : đuôi miền (ít nhất 2 ký tự).
    

Ví dụ khớp: `abc@gmail.com`, `user.name@domain.co`

---

### 3.2. Kiểm tra số điện thoại (10 chữ số)

```regex
^\d{10}$
```

Ví dụ khớp: `0987654321`

---

### 3.3. Kiểm tra mật khẩu mạnh

```regex
^(?=.*[A-Z])(?=.*[a-z])(?=.*\d)(?=.*[@$!%*?&]).{8,}$
```

- `(?=.*[A-Z])` : ít nhất 1 chữ hoa.
    
- `(?=.*[a-z])` : ít nhất 1 chữ thường.
    
- `(?=.*\d)` : ít nhất 1 số.
    
- `(?=.*[@$!%*?&])` : ít nhất 1 ký tự đặc biệt.
    
- `.{8,}` : tối thiểu 8 ký tự.
    

Ví dụ khớp: `Passw0rd!`

---

### 3.4. Tách từ trong câu

```regex
\w+
```

Áp dụng với: `"Xin chào, tôi tên là Hoa"`  
→ Kết quả: `["Xin", "chào", "tôi", "tên", "là", "Hoa"]`

---

## 4. Nhóm và tham chiếu

- `(abc)` : nhóm ký tự.
    
- `(?:abc)` : nhóm nhưng không lưu (non-capturing).
    
- `\1`, `\2` : tham chiếu nhóm đã bắt.
    

Ví dụ:

```regex
(\w+) \1
```

Khớp từ lặp lại: `"hello hello"`, `"abc abc"`

---

## 5. Flags (cờ)

- `i` : không phân biệt hoa/thường.
    
- `g` : tìm tất cả kết quả.
    
- `m` : nhiều dòng (`^` và `$` áp dụng cho mỗi dòng).
    

Ví dụ (JavaScript):

```js
"Hello World".match(/hello/i)  // ["Hello"]
```

---

## 6. Công cụ luyện tập Regex

- [regex101.com](https://regex101.com/) – test regex trực tuyến.
    
- [regexr.com](https://regexr.com/) – giao diện dễ dùng, có giải thích.
    

---

## 7. Lộ trình học

1. Nắm vững cú pháp cơ bản (`. ^ $ * + ? [] {}`).
    
2. Học nhóm `()` và toán tử `|`.
    
3. Luyện tập với các bài tập kiểm tra email, số điện thoại, tách chuỗi.
    
4. Làm quen với lookahead/lookbehind (`(?=...)`, `(?<=...)`).
    
5. Áp dụng Regex vào thực tế (validation, search, replace).
    
