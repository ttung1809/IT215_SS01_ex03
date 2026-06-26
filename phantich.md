## Phần 1: Báo cáo phân tích

### 1. Input của bài toán

* Danh sách sinh viên:

```python
students = [
    {"id": 1, "name": "An", "status": "active"},
    {"id": 2, "name": "Binh", "status": "inactive"},
    {"id": 3, "name": "Cuong", "status": "active"},
    {"id": 4, "name": "Dung", "status": "pending"}
]
```

* Request:

  * HTTP Method: **GET**
  * Endpoint: **`/students/active`**

---

### 2. Output mong muốn

Nếu có sinh viên đang học:

```json
{
    "message": "Danh sách sinh viên đang học",
    "data": [
        {
            "id": 1,
            "name": "An",
            "status": "active"
        },
        {
            "id": 3,
            "name": "Cuong",
            "status": "active"
        }
    ]
}
```

Nếu không có sinh viên đang học:

```json
{
    "message": "Không có sinh viên đang học",
    "data": []
}
```

---

### 3. Điều kiện xác định sinh viên đang học

Một sinh viên được xem là đang học khi:

```python
status == "active"
```

---

### 4. Các bước xử lý API `GET /students/active`

1. Tạo API bằng `@app.get("/students/active")`.
2. Duyệt toàn bộ danh sách `students`.
3. Lọc những sinh viên có `status == "active"`.
4. Nếu danh sách sau khi lọc rỗng:

   * Trả về:

   ```json
   {
       "message": "Không có sinh viên đang học",
       "data": []
   }
   ```
5. Nếu có dữ liệu:

   * Trả về:

   ```json
   {
       "message": "Danh sách sinh viên đang học",
       "data": [...]
   }
   ```

---

# Phần 2: Triển khai code

```python
from fastapi import FastAPI

app = FastAPI()

students = [
    {"id": 1, "name": "An", "status": "active"},
    {"id": 2, "name": "Binh", "status": "inactive"},
    {"id": 3, "name": "Cuong", "status": "active"},
    {"id": 4, "name": "Dung", "status": "pending"}
]


@app.get("/students/active")
def get_active_students():
    active_students = []

    for student in students:
        if student["status"] == "active":
            active_students.append(student)

    if not active_students:
        return {
            "message": "Không có sinh viên đang học",
            "data": []
        }

    return {
        "message": "Danh sách sinh viên đang học",
        "data": active_students
    }
```

---

## Kết quả khi gọi `GET /students/active`

```json
{
    "message": "Danh sách sinh viên đang học",
    "data": [
        {
            "id": 1,
            "name": "An",
            "status": "active"
        },
        {
            "id": 3,
            "name": "Cuong",
            "status": "active"
        }
    ]
}
```