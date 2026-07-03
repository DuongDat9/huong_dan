# Student Management — Đồ án Quản lý Sinh viên

Dự án Full-stack: **NestJS + TypeORM + MySQL** (backend) và **React (Vite)** (frontend).

```
student_management/
├── server/           # Backend API (NestJS)
│   └── src/
│       ├── entities/     # Các Entity (Student, Teacher, Class, Subject, Enrollment, Note, StudentNote)
│       ├── student/       # module CRUD Sinh viên
│       ├── teacher/       # module CRUD Giáo viên
│       ├── class/         # module CRUD Lớp
│       ├── subject/       # module CRUD Môn học
│       ├── enrollment/    # module CRUD Đăng ký học phần / Điểm
│       ├── note/          # module CRUD Ghi chú / Deadline
│       ├── studentnote/   # module gán Ghi chú cho Sinh viên
│       ├── app.module.ts
│       └── main.ts
├── client/           # Frontend (React + Vite)
│   └── src/
│       ├── api/client.js   # hàm gọi API
│       ├── pages/          # các trang: Sinh viên, Lớp, Môn học, Giáo viên, Ghi chú
│       └── App.jsx
├── docs/
│   └── class-diagram.md   # Phân tích + sơ đồ lớp (đọc trước khi code Entity)
├── docker-compose.yml     # (tuỳ chọn) chạy nhanh MySQL bằng Docker
└── README.md
```

---

## 1. Yêu cầu môi trường

- **Node.js** ≥ 18 (khuyến nghị 20). Kiểm tra: `node -v`
- **npm** (đi kèm Node.js)
- **MySQL Server** ≥ 8.0 (hoặc dùng Docker — xem mục 2b)
- Git

## 2. Cài đặt Database

### Cách A — Cài MySQL trực tiếp trên máy

1. Cài MySQL Server (MySQL Installer trên Windows, hoặc `brew install mysql` trên Mac).
2. Mở MySQL Workbench / CLI, tạo database rỗng:
   ```sql
   CREATE DATABASE student_management;
   ```
3. Ghi nhớ username/password để cấu hình ở bước 3.

### Cách B — Dùng Docker (khỏi cài MySQL, nhanh gọn)

Nếu máy đã có Docker Desktop:

```bash
docker compose up -d
```

Lệnh này tự tạo MySQL với:
- host: `localhost`, port: `3306`
- user: `root`, password: `root`
- database: `student_management` (đã tạo sẵn)

## 3. Cài đặt & chạy Backend (server)

```bash
cd server
npm install
cp .env.example .env
```

Mở file `.env` vừa tạo, chỉnh lại đúng thông tin MySQL của bạn:

```
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=          # điền password MySQL của bạn (Docker ở trên là "root")
DB_DATABASE=student_management
PORT=3000
```

Chạy server (chế độ dev, tự reload khi sửa code):

```bash
npm run start:dev
```

Nếu chạy đúng, terminal hiện:
```
🚀 Server đang chạy tại: http://localhost:3000/api
```

TypeORM đã bật `synchronize: true` nên **bảng trong database sẽ tự động được tạo** theo Entity —
không cần viết tay câu lệnh CREATE TABLE.

Kiểm tra nhanh API bằng trình duyệt hoặc Postman:
```
GET http://localhost:3000/api/students
```
→ trả về mảng rỗng `[]` nếu chưa có dữ liệu (nghĩa là kết nối DB đã thành công).

## 4. Cài đặt & chạy Frontend (client)

Mở terminal **mới** (giữ server đang chạy ở terminal cũ):

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

Terminal sẽ hiện đường link dạng `http://localhost:5173`. Mở trình duyệt vào link đó.

Giao diện gồm 5 trang (menu bên trái): **Sinh viên, Lớp, Môn học, Giáo viên, Ghi chú/Deadline**.
Nên nhập dữ liệu theo thứ tự: **Giáo viên → Lớp → Môn học → Sinh viên → Ghi chú**
(vì Sinh viên cần chọn Lớp/Giáo viên đã tồn tại).

## 5. Các API chính (để test bằng Postman nếu cần)

| Method | Endpoint | Chức năng |
|---|---|---|
| GET/POST | `/api/teachers` | Danh sách / thêm giáo viên |
| GET/PATCH/DELETE | `/api/teachers/:id` | Xem/sửa/xóa 1 giáo viên |
| GET/POST | `/api/classes` | Danh sách / thêm lớp |
| GET/POST | `/api/subjects` | Danh sách / thêm môn học |
| GET/POST | `/api/students` | Danh sách / thêm sinh viên |
| GET | `/api/students/:id` | Chi tiết sinh viên (kèm điểm + ghi chú) |
| GET/POST | `/api/enrollments` | Danh sách / thêm điểm |
| GET/POST | `/api/notes` | Danh sách / thêm ghi chú |
| GET/POST | `/api/student-notes` | Gán ghi chú cho sinh viên |

## 6. Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `ECONNREFUSED` khi start server | Chưa bật MySQL, hoặc sai `DB_HOST`/`DB_PORT` | Kiểm tra MySQL đã chạy chưa: `docker ps` hoặc mở MySQL Workbench |
| `Access denied for user` | Sai `DB_USERNAME`/`DB_PASSWORD` trong `.env` | Sửa lại đúng thông tin |
| `Unknown database 'student_management'` | Chưa tạo database | Chạy `CREATE DATABASE student_management;` |
| Client gọi API bị lỗi CORS | Server chưa chạy, hoặc `VITE_API_BASE` sai | Kiểm tra server đang chạy ở port 3000, kiểm tra file `client/.env` |
| Port 3000 hoặc 5173 đã bị chiếm | App khác đang dùng port đó | Đổi `PORT` trong `server/.env`, hoặc tắt app đang chiếm port |

## 7. Trước khi làm phần Entity — đọc `docs/class-diagram.md`

Đề bài yêu cầu **thảo luận, phân tích ra sơ đồ lớp trước khi code Entity**. File
[`docs/class-diagram.md`](./docs/class-diagram.md) đã có sẵn phần phân tích + sơ đồ lớp
(dạng Mermaid) để 2 bạn cùng đọc, hiểu, và **chuẩn bị trình bày lại bằng lời của mình**
khi cô hỏi — đừng học thuộc lòng, hãy hiểu vì sao thiết kế như vậy.

## 8. Quy trình làm việc nhóm với Git

Xem chi tiết ở [`GIT-WORKFLOW.md`](./GIT-WORKFLOW.md) — hướng dẫn cách 2 người chia việc
commit hợp lý, và cách xử lý nếu chỉ còn 1 người làm.
