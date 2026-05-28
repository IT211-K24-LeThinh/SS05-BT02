| Chức năng | Method | URL | Query params (nếu có) | Status thành công | Status lỗi (ví dụ) |
|---|---|---|---|---|---|
| Lấy danh sách sách (có phân trang & lọc theo tác giả) | GET | `/books` | `page=1&limit=10&author=Nam Cao` | `200 OK` | `400 Bad Request` (sai tham số) |
| Thêm sách mới | POST | `/books` | Không có | `201 Created` | `400 Bad Request` (thiếu dữ liệu) |
| Cập nhật số lượng sách (chỉ 1 trường) | PATCH | `/books/1` | Không có | `200 OK` | `404 Not Found` (không tìm thấy sách) |
| Xóa sách | DELETE | `/books/1` | Không có | `204 No Content` | `404 Not Found` |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | GET | `/books/1/borrow-cards` | `page=1` | `200 OK` | `404 Not Found` |
| Tạo thẻ mượn mới | POST | `/borrow-cards` | Không có | `201 Created` | `400 Bad Request` |
| Trả sách (cập nhật ngày trả) | PATCH | `/borrow-cards/1` | Không có | `200 OK` | `404 Not Found` |