# Hướng dẫn Git cho nhóm — Đề tài Student Management

Cô chấm dựa trên lịch sử commit trên GitHub, nên mục tiêu của hướng dẫn này là giúp
lịch sử đó **phản ánh đúng** ai làm phần nào — vừa dễ quản lý code, vừa là bằng chứng
đóng góp thật của từng người (điều này bảo vệ chính bạn nếu sau này có tranh chấp điểm nhóm).

## 1. Khởi tạo repo chung (làm 1 lần)

Một bạn tạo repo trên GitHub (Private hoặc theo yêu cầu của cô), thêm bạn còn lại làm
**Collaborator** (Settings → Collaborators). Sau đó cả 2 người:

```bash
git clone <link-repo-nhom>
cd <ten-repo>
# copy toàn bộ code dự án (server/, client/, docs/, README.md...) vào đây
git add .
git commit -m "Tạo Entity"
git push
```

> Message `"Tạo Entity"` là message cô yêu cầu chính xác cho bước nộp Entity — giữ nguyên.

## 2. Chia việc thật sự cho 2 người (khuyến nghị)

Cách chia rõ ràng nhất là **chia theo module/entity**, mỗi người phụ trách vài module,
tự code, tự test, tự commit phần của mình. Ví dụ:

| Thành viên A | Thành viên B |
|---|---|
| Entity: Student, Teacher, Class | Entity: Subject, Enrollment, Note, StudentNote |
| Module Student, Teacher, Class (controller/service) | Module Subject, Enrollment, Note, StudentNote |
| Trang Frontend: Students, Teachers, Classes | Trang Frontend: Subjects, Notes, StudentDetail |
| README, phần thiết lập server | docs/class-diagram.md, phần thiết lập client |

Quy trình làm việc song song không đụng code nhau (dùng nhánh — branch):

```bash
# Mỗi người tự tạo nhánh riêng
git checkout -b feature/student-module     # bạn A
git checkout -b feature/subject-module     # bạn B

# Code xong phần của mình, commit bằng CHÍNH TÊN/EMAIL của mình
git add .
git commit -m "Thêm module Student: entity, controller, service"
git push origin feature/student-module

# Sau đó tạo Pull Request trên GitHub để merge vào nhánh main
# -> Lịch sử GitHub sẽ tự động ghi rõ ai commit gì, khi nào
```

Để commit hiện đúng tên bạn (quan trọng để cô thấy đúng người làm), mỗi người cấu hình
Git 1 lần trên máy mình:

```bash
git config --global user.name "Tên thật của bạn"
git config --global user.email "email-bạn-dùng-đăng-ký-github@gmail.com"
```

## 3. Cách commit từng phần nhỏ, thường xuyên

Đừng dồn hết code rồi commit 1 lần — vừa khó review, vừa nhìn vào lịch sử sẽ không thấy
được quá trình làm việc thật. Nên commit theo từng bước nhỏ có ý nghĩa:

```bash
git commit -m "Tạo Entity"
git commit -m "Thêm CRUD Student (controller, service, module)"
git commit -m "Thêm giao diện danh sách và thêm sinh viên"
git commit -m "Thêm chức năng xem điểm và ghi chú của sinh viên"
git commit -m "Sửa lỗi validate email khi tạo sinh viên"
```

Trước khi push, luôn `pull` để tránh conflict:

```bash
git pull --ff
git push
```

Nếu bị conflict (2 người sửa cùng 1 file), Git sẽ đánh dấu đoạn conflict trong file —
mở file đó lên, sửa lại cho đúng, rồi:

```bash
git add .
git commit -m "Giải quyết conflict module Student"
git push
```

## 4. Tình huống chỉ còn 1 người làm (bạn kia rời nhóm)

Đây là tình huống thực tế cần xử lý minh bạch, không nên "làm cho giống 2 người cùng làm"
bằng cách giả mạo tên/email tác giả trên các commit — nếu bị phát hiện (rất dễ phát hiện,
vì Git lưu cả email, và cô có thể hỏi vấn đáp bất kỳ phần nào) thì hậu quả sẽ nặng hơn
nhiều so với việc chỉ có 1 người làm.

Cách làm đúng và an toàn:

1. **Báo cáo tình huống với cô/giảng viên càng sớm càng tốt** — hầu hết giảng viên đều có
   phương án xử lý cho trường hợp bạn cùng nhóm nghỉ giữa chừng (làm đơn báo cáo, giảm khối
   lượng, hoặc tính điểm riêng theo đóng góp thực tế). Việc này bảo vệ bạn về mặt điểm số
   lẫn quy chế, tốt hơn nhiều so với việc tự "chữa cháy" một mình.
2. Nếu vẫn phải một mình hoàn thành toàn bộ, cứ **commit bình thường dưới đúng tên bạn**:
   ```bash
   git config --global user.name "Tên bạn"
   git config --global user.email "email-cua-ban@gmail.com"
   git add .
   git commit -m "Hoàn thiện module Subject, Enrollment, Note"
   git push
   ```
   Lịch sử commit chỉ có tên bạn — đó là sự thật, và hoàn toàn bình thường khi có
   thành viên rời nhóm. Nhiều giảng viên xem lịch sử Git chính là để phát hiện và
   **thông cảm** cho đúng tình huống này, không phải để "bắt lỗi" người làm một mình.
3. Vẫn nên commit **nhiều lần, chia nhỏ theo module** như hướng dẫn ở mục 3 — vừa dễ quản lý
   code của chính bạn, vừa cho thấy rõ quá trình làm việc thật sự (điều này có lợi cho bạn
   hơn nhiều so với 1 commit "up hết code" duy nhất).

## 5. Checklist trước khi nộp bài

- [ ] File `docs/class-diagram.md` đã được cả nhóm đọc và hiểu (có thể trình bày lại được)
- [ ] Tất cả Entity đã có trong `server/src/entities/`
- [ ] Đã commit với đúng message `"Tạo Entity"` theo yêu cầu đề bài
- [ ] `.env` **không** được commit lên Git (đã có trong `.gitignore`)
- [ ] `node_modules/` **không** được commit lên Git (đã có trong `.gitignore`)
- [ ] Copy link commit theo đúng định dạng cô yêu cầu:
      `https://github.com/<username>/<repo>/commit/<mã-commit>`
