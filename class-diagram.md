# Phân tích & Sơ đồ lớp (Class Diagram) — Đề tài Student Management

> File này ghi lại phần PHÂN TÍCH mà đề bài yêu cầu làm trước khi code Entity.
> Khi nộp bài / bị hỏi vấn đáp, đây là phần bạn cần **hiểu và trình bày lại được bằng lời của mình** —
> đừng chỉ đọc nguyên văn, hãy diễn giải theo cách hiểu của bạn.

## 1. Xác định thực thể (Entities) và lý do

Dựa trên đề tài "Quản lý sinh viên" (Student Management), nhóm xác định các đối tượng
nghiệp vụ chính sau:

| Thực thể | Vai trò trong hệ thống | Vì sao cần tách riêng |
|---|---|---|
| **Teacher** (Giáo viên) | Là giáo viên chủ nhiệm lớp hoặc cố vấn học tập (tutor) của sinh viên | Một giáo viên quản lý nhiều sinh viên/lớp → tách bảng để tránh lặp dữ liệu |
| **Class** (Lớp) | Lớp sinh hoạt mà sinh viên trực thuộc | Nhiều sinh viên chung 1 lớp, 1 lớp có 1 GVCN |
| **Student** (Sinh viên) | Thực thể trung tâm của hệ thống | Theo đúng mẫu STUDENT cô đưa ra (SID, SNAME, EMAIL, Tutor_id) |
| **Subject** (Môn học) | Danh mục môn học của nhà trường | Dùng chung cho nhiều sinh viên đăng ký |
| **Enrollment** (Đăng ký học phần / Điểm) | Bản ghi 1 sinh viên học 1 môn, kèm điểm số | Quan hệ N-N giữa Student và Subject cần bảng trung gian mới lưu được điểm |
| **Note** (Ghi chú / Deadline) | Nội dung công việc/nhắc việc cần làm | Tách riêng nội dung ghi chú khỏi việc "gán cho ai" |
| **StudentNote** | Bảng trung gian gán Note cho Student | Theo đúng mẫu đề bài; 1 note có thể gán cho nhiều SV, 1 SV có nhiều note |

## 2. Xác định mối quan hệ (Relationships)

- **Teacher (1) — (N) Student**: một giáo viên là cố vấn học tập của nhiều sinh viên
  (quan hệ qua khóa ngoại `Tutor_id` trong bảng `STUDENT`).
- **Teacher (1) — (N) Class**: một giáo viên có thể chủ nhiệm nhiều lớp
  (khóa ngoại `Tutor_id` trong bảng `LOP`).
- **Class (1) — (N) Student**: một lớp có nhiều sinh viên (khóa ngoại `CID` trong `STUDENT`).
- **Student (N) — (N) Subject** thông qua **Enrollment**: một sinh viên học nhiều môn,
  một môn có nhiều sinh viên học → cần bảng trung gian `DANGKY` lưu thêm thuộc tính
  riêng của quan hệ (điểm số, trạng thái).
- **Student (N) — (N) Note** thông qua **StudentNote**: một ghi chú/deadline có thể áp dụng
  cho nhiều sinh viên (ví dụ: deadline nộp đồ án chung cho cả lớp), một sinh viên có nhiều ghi chú.

## 3. Sơ đồ lớp (Mermaid Class Diagram)

```mermaid
classDiagram
    class Teacher {
        +string Tutor_id
        +string TNAME
        +string EMAIL
        +string PHONE
    }

    class Class {
        +string CID
        +string CNAME
        +string KHOA_HOC
        +string Tutor_id
    }

    class Student {
        +string SID
        +string SNAME
        +string EMAIL
        +string Tutor_id
        +string CID
        +string PHONE
        +Date CREATED_AT
    }

    class Subject {
        +string MID
        +string MNAME
        +int CREDIT
    }

    class Enrollment {
        +int ID
        +string SID
        +string MID
        +float SCORE
        +string STATUS
    }

    class Note {
        +int NID
        +string TITLE
        +string CONTENT
        +Date DEADLINE
        +string PRIORITY
        +boolean IS_DONE
    }

    class StudentNote {
        +int ID
        +string SID
        +int NID
        +Date ASSIGNED_AT
    }

    Teacher "1" --> "N" Student : cố vấn (Tutor_id)
    Teacher "1" --> "N" Class : chủ nhiệm (Tutor_id)
    Class "1" --> "N" Student : sĩ số (CID)
    Student "1" --> "N" Enrollment
    Subject "1" --> "N" Enrollment
    Student "1" --> "N" StudentNote
    Note "1" --> "N" StudentNote
```

> Mở file này trên GitHub hoặc trên VSCode (có cài extension Markdown Preview Mermaid Support)
> để xem sơ đồ được vẽ trực quan.

## 4. Ánh xạ sang Entity (TypeORM)

Mỗi class ở trên tương ứng 1-1 với 1 file entity trong `server/src/entities/`:

```
teacher.entity.ts      → bảng GIAOVIEN
class.entity.ts        → bảng LOP
student.entity.ts       → bảng STUDENT
subject.entity.ts      → bảng MONHOC
enrollment.entity.ts   → bảng DANGKY
note.entity.ts         → bảng NOTE
studentnote.entity.ts  → bảng STUDENTNOTE
```

Quan hệ được khai báo bằng decorator của TypeORM: `@ManyToOne`, `@OneToMany`, `@JoinColumn`.

## 5. Gợi ý khi thảo luận nhóm trước khi nộp

Khi 2 bạn ngồi thảo luận (đúng yêu cầu đề bài), nên trả lời được các câu hỏi sau —
đây cũng là các câu cô hay hỏi vấn đáp:

1. Tại sao Enrollment phải là 1 bảng riêng chứ không lưu điểm trực tiếp trong Student?
   *(Vì 1 sinh viên học nhiều môn, mỗi môn 1 điểm → không thể lưu nhiều điểm trong 1 cột)*
2. Tại sao StudentNote tách riêng khỏi Note?
   *(Vì 1 note có thể gán cho nhiều sinh viên — nếu nhét thẳng SID vào bảng Note thì
   1 note chỉ gán được cho đúng 1 sinh viên)*
3. Khóa chính (Primary Key) của từng bảng là gì, khóa ngoại (Foreign Key) là gì?
4. Nếu xóa 1 Teacher thì Student liên quan xử lý ra sao?
   *(Ở đây dùng `onDelete: 'SET NULL'` — sinh viên vẫn còn, chỉ mất thông tin cố vấn)*
