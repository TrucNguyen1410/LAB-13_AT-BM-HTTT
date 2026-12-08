# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

**Học phần:** An toàn và Bảo mật Thông tin
**Họ và tên:** Nguyễn Lê Anh Trúc
**MSSV:** 1150080078
**Lớp:** 11ĐHCNPM1

Bài thực hành xây dựng ứng dụng Java Swing (NetBeans + Maven) minh họa **trao đổi khóa
Diffie–Hellman** giữa Alice và Bob, dùng khóa chung để **mã hóa DES** (form DESCS) và để thiết
lập **kênh TCP Socket mã hóa AES-GCM** (Server/Client, cả bản dòng lệnh và bản giao diện).
Mọi sự kiện thao tác được ghi vào **Microsoft SQL Server** (chỉ ghi sự kiện, không ghi bản rõ /
khóa riêng / bí mật chung).

---

## 1. Cấu trúc thư mục

```
LAB13_1150080078_NguyenLeAnhTruc/
├─ LAB4_DHSocket/                 # Project Java NetBeans (Maven)
│  ├─ pom.xml
│  ├─ HUONG_DAN_DUNG_FORM.md      # bảng điều khiển + code sự kiện để dựng 8 form trong NetBeans
│  └─ src/main/java/week_04/
│     ├─ CryptoUtil.java          # DH, dẫn xuất khóa, DES, AES-GCM, HEX/Base64, vân tay SHA-256
│     ├─ LocalExchange.java       # trao đổi khóa công khai qua tệp data_lab4 (A.pub/B.pub/A.txt/B.txt)
│     ├─ FileTextIO.java          # mở/lưu tệp .txt (UTF-8) cho các form
│     ├─ DbConfig.java            # cấu hình & mở kết nối SQL Server
│     ├─ HistoryDao.java          # ghi/đọc bảng dbo.EventHistory (PreparedStatement)
│     ├─ SocketProtocol.java      # bắt tay DH trên socket + kênh gửi/nhận AES-GCM
│     ├─ socket_Server.java       # Server bản dòng lệnh (CLI)
│     ├─ socket_Client.java       # Client bản dòng lệnh (CLI)
│     ├─ ServerWorker.java        # chạy server ở luồng nền cho form Swing
│     └─ frm_*.java               # 8 JFrame Form (tạo trong NetBeans GUI Builder)
├─ 03_SQL_SERVER/
│  ├─ 01_Tao_CSDL.sql             # tạo database LAB4_DHSocket + bảng EventHistory
│  ├─ 02_Tao_User_SQL.sql         # tạo login lab4_user / LabUser@2026
│  └─ 03_Kiem_Tra.sql             # kiểm tra lịch sử sự kiện
├─ LAB4_HuongDan.pdf              # hướng dẫn thực hành gốc
└─ BaoCao_LAB4.docx               # báo cáo Word
```

> **Lưu ý về 8 form giao diện:** các lớp xử lý thuần đã đầy đủ và biên dịch được ngay.
> Riêng 8 `frm_*.java` là **JFrame Form** nên phải tạo bằng NetBeans GUI Builder
> (New → JFrame Form…) để NetBeans tự sinh `.form` và `initComponents()`. Bảng điều khiển và
> toàn bộ code sự kiện cần dán được ghi sẵn trong [`LAB4_DHSocket/HUONG_DAN_DUNG_FORM.md`](LAB4_DHSocket/HUONG_DAN_DUNG_FORM.md).

## 2. Phần mềm cần có

| Phần mềm | Ghi chú |
|---|---|
| JDK 17 trở lên | biên dịch & chạy project (pom đặt `maven.compiler.release=17`) |
| Apache NetBeans 20+ | mở project Maven, dùng GUI Builder |
| Maven (kèm trong NetBeans) | tự tải `mssql-jdbc 12.8.1.jre11` |
| SQL Server Express + SSMS | cổng **14333**, mật khẩu lab `LabUser@2026` |

> Diffie–Hellman, DES, AES-GCM và Socket đều có sẵn trong Java, chỉ cần thêm `mssql-jdbc`.

## 3. Hướng dẫn chạy

1. **Mở project:** NetBeans → *File → Open Project* → chọn thư mục `LAB4_DHSocket`
   (nhận diện qua `pom.xml`). Nhấp phải project → *Clean and Build* (Shift+F11) → *BUILD SUCCESS*.
2. **Dựng 8 form** theo [`HUONG_DAN_DUNG_FORM.md`](LAB4_DHSocket/HUONG_DAN_DUNG_FORM.md)
   (tạo JFrame Form, kéo-thả điều khiển, đổi tên biến, dán code sự kiện).
3. **Chuẩn bị SQL Server** (cho chức năng Lịch sử): mở SSMS (*Windows Authentication*), chạy lần
   lượt `03_SQL_SERVER/01_Tao_CSDL.sql` và `02_Tao_User_SQL.sql`. Bật TCP/IP, đặt **TCP Port = 14333**,
   bật *SQL Server and Windows Authentication mode*, khởi động lại dịch vụ.
4. **Chạy ứng dụng:** Run Project (F6) mở **frm_Menu**; hoặc chạy từng form bằng *Run File* (Shift+F6).

### Bài 4.1 – Diffie–Hellman (Alice – Bob – DESCS)
- Thứ tự đúng: **Alice** → *Alice's Key Generate*; **Bob** → *Bob's Key Generate*;
  **Alice** → *Bob's Key Display*, **Bob** → *Alice's Key Display*; cả hai → *Make Secret Key*
  (so ô **Vân tay SHA-256** phải trùng nhau) → *Encrypt Secret Key* (ô **Khóa DES** hai bên giống nhau).
- **DESCS:** *Open Alice's Key* → nhập Plaintext → *Encrypt*; xóa Plaintext → *Open Bob's Key* →
  *Decrypt* → bản rõ hiện lại đúng (hai khóa chung trùng nhau). Sửa 1 ký tự Key → *Decrypt* → báo lỗi.

### Bài 4.2 – Diffie–Hellman trên TCP Socket
- **Bản dòng lệnh:** Run File `socket_Server.java` (nghe cổng 12345) → Run File `socket_Client.java`
  → gõ thông điệp, gõ `exit` để thoát. Server in bản mã nhận được và bản rõ sau giải mã.
- **Bản giao diện:** từ frm_Menu mở *4.2 Socket Server* → *Start*, mở *4.2 Socket Client* →
  *Connect* → *Send to Server*. Vân tay khóa AES hai bên trùng nhau; mỗi lần kết nối lại có khóa mới.

### Phần 3 – Menu chính & Lịch sử SQL Server
- *Kết nối SQL Server* → *Test Connection* (mật khẩu `LabUser@2026`). Làm lại 4.1/4.2 rồi *Xem lịch sử*
  thấy các sự kiện GENERATE_KEY, MAKE_SECRET, ENCRYPT, START, CONNECT, SEND, RECEIVE…
- Trong SSMS chạy `03_SQL_SERVER/03_Kiem_Tra.sql` để đối chiếu.

## 4. Ghi chú an toàn
- **Khóa riêng** (private key) chỉ nằm trong bộ nhớ, không bao giờ ghi ra tệp.
- SQL Server **chỉ lưu sự kiện** (tác nhân, thao tác, SUCCESS/FAIL), không lưu bản rõ, khóa hay bí mật chung.
- DAO dùng **PreparedStatement** (tham số `?`) để tránh SQL Injection.
- Mật khẩu `LabUser@2026` chỉ dùng trên máy cá nhân khi thực hành.
