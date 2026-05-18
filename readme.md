# Bài tập 2: HTTP Request / Response và các thành phần

## 1. Thành phần của HTTP Request

### Request

```http
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{
   "ten": "Laptop",
   "gia": 15000000,
   "tonkho": 10
}
```

### Các thành phần:

- **Method:** `POST`
    - Dùng để gửi dữ liệu và tạo mới tài nguyên.

- **URL:** `/api/sanpham`
    - Endpoint API nhận dữ liệu sản phẩm.

### Headers:

- **Host: example.com**
    - Xác định domain server nhận request.

- **Content-Type: application/json**
    - Cho biết dữ liệu gửi lên có định dạng JSON.

- **Authorization: Bearer abc123**
    - Chứa token xác thực người dùng.

- **Content-Length: 48**
    - Kích thước dữ liệu body gửi lên.

### Body:

```json
{
  "ten": "Laptop",
  "gia": 15000000,
  "tonkho": 10
}
```

- Chứa dữ liệu sản phẩm client gửi lên server.

---

# 2. Thành phần của HTTP Response

### Response

```http
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101
```

### Các thành phần:

- **Status Line:** `HTTP/1.1 201 Created`
    - Server xử lý thành công và đã tạo tài nguyên mới.

### Headers:

- **Date**
    - Thời gian server trả response.

- **Content-Type**
    - Kiểu dữ liệu trả về là JSON.

- **Location**
    - Đường dẫn của tài nguyên vừa tạo.

### Status Code 201

- Thuộc nhóm: `2xx Success`
- Ý nghĩa:
    - Request thành công và server đã tạo mới dữ liệu.

---

# 3. Nếu GET sản phẩm không tồn tại

Nếu client gửi:

```http
GET /api/sanpham/999
```

nhưng sản phẩm không tồn tại thì server thường trả:

```http
404 Not Found
```

### Ý nghĩa:

- Server không tìm thấy tài nguyên được yêu cầu.

---

# 4. Mã lỗi khi server gặp lỗi không xác định

Server sẽ trả:

```http
500 Internal Server Error
```

### Ý nghĩa:

- Server gặp lỗi trong quá trình xử lý request.
- Đây là mã lỗi thuộc nhóm `5xx Server Error`.