# Hướng dẫn dựng 8 JFrame Form trong NetBeans (Lab 4)

Các lớp xử lý thuần (CryptoUtil, LocalExchange, FileTextIO, DbConfig, HistoryDao,
SocketProtocol, socket_Server, socket_Client, ServerWorker) đã có sẵn trong
`src/main/java/week_04/` và biên dịch được ngay.

Phần GUI (8 form) phải **tạo bằng NetBeans GUI Builder** (New → JFrame Form…) vì NetBeans
tự sinh tệp `.form` và hàm `initComponents()`. Tài liệu này ghi lại **đúng bảng điều khiển**
và **đúng đoạn mã sự kiện** của PDF để bạn kéo-thả rồi dán vào.

> Quy ước chung cho MỌI form (trừ frm_Menu):
> - Chọn JFrame → Properties: `defaultCloseOperation = DISPOSE`, `title` = tiêu đề ghi dưới.
> - Tab Source: ngay dưới dòng `package week_04;` thêm `import javax.swing.JOptionPane;`
> - Trong constructor, ngay sau `initComponents();` thêm `setLocationRelativeTo(null);`
> - Đoạn mã của mỗi nút CHỈ là phần thân hàm → dán vào giữa `{ }` của hàm
>   `btn_xxxActionPerformed`, xóa dòng `// TODO` trước đó.

---

## 1. frm_KetNoiSQL  — title: `Kết nối Microsoft SQL Server`

Điều khiển (Bảng 4.3): Label tiêu đề `KẾT NỐI MICROSOFT SQL SERVER` (Segoe UI 18 Bold);
`txt_server`=127.0.0.1; `txt_port`=14333; `txt_database`=LAB4_DHSocket; `txt_user`=lab4_user;
`txt_password` (Password Field, trống); Button `btn_test`=Test Connection;
Button `btn_history`=Xem lịch sử; Label `lbl_status`=Chưa kết nối.

**btn_test:**
```java
    try {
        int port = Integer.parseInt(txt_port.getText().trim());
        DbConfig.set(txt_server.getText().trim(), port, txt_database.getText().trim(),
                txt_user.getText().trim(), txt_password.getPassword());
        lbl_status.setText("<html>" + DbConfig.test() + "</html>");
    } catch (Exception ex) {
        DbConfig.clear();
        lbl_status.setText("<html>Kết nối thất bại: " + ex.getMessage() + "</html>");
        JOptionPane.showMessageDialog(this, ex.getMessage(),
                "Không kết nối được SQL Server", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_history:** (tạo sau khi đã có frm_LichSu)
```java
    new frm_LichSu().setVisible(true);
```

---

## 2. frm_LichSu  — title: `Lịch sử thao tác (SQL Server)`

Điều khiển (Bảng 4.4): Label tiêu đề `LỊCH SỬ THAO TÁC - BẢNG DBO.EVENTHISTORY` (Segoe UI 18 Bold);
Table `tbl_history`; Button `btn_refresh`=Tải lại; Label `lbl_status`=Đang tải…

**Constructor** (thêm 2 dòng sau setLocationRelativeTo):
```java
    public frm_LichSu() {
        initComponents();
        setLocationRelativeTo(null);
        tbl_history.setModel(HistoryDao.emptyModel());
        loadData();
    }
```

**Hàm loadData** (dán ngay SAU dấu `}` đóng của constructor):
```java
    /** Đọc 50 dòng mới nhất từ SQL Server và hiện lên JTable. */
    private void loadData() {
        try {
            tbl_history.setModel(HistoryDao.loadLatest(50));
            lbl_status.setText("Đã tải " + tbl_history.getRowCount() + " dòng mới nhất từ dbo.EventHistory.");
        } catch (java.sql.SQLException ex) {
            lbl_status.setText("Không đọc được lịch sử: " + ex.getMessage());
        }
    }
```

**btn_refresh:**
```java
    loadData();
```

---

## 3. frm_Alice  — title: `Alice - Diffie-Hellman`

Điều khiển (Bảng 4.5): Label tiêu đề `ALICE - TRAO ĐỔI KHÓA DIFFIE-HELLMAN` (Segoe UI 18 Bold);
Button `btn_generate`=Alice's Key Generate; Text Area `txt_mykey` (lineWrap, rows=2, editable off);
Button `btn_display`=Bob's Key Display; Text Area `txt_peerkey` (lineWrap, rows=2, editable off);
Button `btn_secret`=Make Secret Key; Text Area `txt_secret` (lineWrap, rows=2, editable off);
Text Field `txt_fingerprint` (editable off); Button `btn_encryptkey`=Encrypt Secret Key;
Text Field `txt_deskey` (editable off); Label `lbl_status`=Sẵn sàng.

**Phần đầu tệp (thêm import + field):**
```java
package week_04;

import java.security.KeyPair;
import java.security.PublicKey;
import javax.swing.JOptionPane;

public class frm_Alice extends javax.swing.JFrame {

    private KeyPair myKeys;      // cặp khóa DH của Alice (khóa riêng chỉ nằm trong bộ nhớ)
    private PublicKey peerKey;   // khóa công khai của Bob
    private byte[] secret;       // bí mật chung

    public frm_Alice() {
        initComponents();
        setLocationRelativeTo(null);
    }
    // ...
```

**btn_generate:**
```java
    try {
        myKeys = CryptoUtil.generateDhKeyPair();               // Alice chọn tham số p, g
        LocalExchange.savePublicKey("A.pub", myKeys.getPublic());
        txt_mykey.setText(CryptoUtil.toBase64(myKeys.getPublic().getEncoded()));
        txt_mykey.setCaretPosition(0);
        secret = null;
        txt_secret.setText("");
        txt_fingerprint.setText("");
        txt_deskey.setText("");
        lbl_status.setText("<html>Đã tạo khóa Alice, lưu " + LocalExchange.path("A.pub") + " "
                + HistoryDao.tryInsert("Alice", "GENERATE_KEY", "SUCCESS") + "</html>");
    } catch (Exception ex) {
        HistoryDao.tryInsert("Alice", "GENERATE_KEY", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_display:**
```java
    try {
        peerKey = LocalExchange.loadPublicKey("B.pub");
        txt_peerkey.setText(CryptoUtil.toBase64(peerKey.getEncoded()));
        txt_peerkey.setCaretPosition(0);
        lbl_status.setText("Đã đọc khóa công khai của Bob. " + HistoryDao.tryInsert("Alice", "READ_B.PUB", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Alice", "READ_B.PUB", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_secret:**
```java
    if (myKeys == null || peerKey == null) {
        JOptionPane.showMessageDialog(this, "Cần bấm Alice's Key Generate và Bob's Key Display trước.");
        return;
    }
    try {
        secret = CryptoUtil.sharedSecret(myKeys.getPrivate(), peerKey);
        txt_secret.setText(CryptoUtil.toHex(secret));
        txt_secret.setCaretPosition(0);
        txt_fingerprint.setText(CryptoUtil.fingerprint(secret));
        lbl_status.setText("Bí mật chung " + secret.length + " byte. " + HistoryDao.tryInsert("Alice", "MAKE_SECRET", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Alice", "MAKE_SECRET", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_encryptkey:**
```java
    if (secret == null) {
        JOptionPane.showMessageDialog(this, "Hãy bấm Make Secret Key trước.");
        return;
    }
    try {
        String desKey = CryptoUtil.toHex(CryptoUtil.deriveDesKey(secret));
        LocalExchange.saveText("A.txt", desKey);
        txt_deskey.setText(desKey);
        lbl_status.setText("<html>Đã lưu khóa DES vào " + LocalExchange.path("A.txt") + " "
                + HistoryDao.tryInsert("Alice", "SAVE_A.TXT", "SUCCESS") + "</html>");
    } catch (Exception ex) {
        HistoryDao.tryInsert("Alice", "SAVE_A.TXT", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

---

## 4. frm_Bob  — title: `Bob - Diffie-Hellman`

Cách nhanh: trong Projects nhấp phải `frm_Alice.java` → Copy → Paste → Refactor Copy… →
New Name = `frm_Bob`. Sau đó sửa text: tiêu đề `BOB - TRAO ĐỔI KHÓA DIFFIE-HELLMAN`,
`btn_generate`=Bob's Key Generate, `btn_display`=Alice's Key Display, các label public key và
ghi chú A.pub/B.pub/B.txt. Rồi thay thân 4 hàm sự kiện bằng:

**btn_generate:**
```java
    try {
        PublicKey aliceKey = LocalExchange.loadPublicKey("A.pub");
        myKeys = CryptoUtil.generateDhKeyPair(aliceKey);       // Bob dùng CÙNG p, g của Alice
        LocalExchange.savePublicKey("B.pub", myKeys.getPublic());
        txt_mykey.setText(CryptoUtil.toBase64(myKeys.getPublic().getEncoded()));
        txt_mykey.setCaretPosition(0);
        secret = null;
        txt_secret.setText("");
        txt_fingerprint.setText("");
        txt_deskey.setText("");
        lbl_status.setText("<html>Đã tạo khóa Bob, lưu " + LocalExchange.path("B.pub") + " "
                + HistoryDao.tryInsert("Bob", "GENERATE_KEY", "SUCCESS") + "</html>");
    } catch (Exception ex) {
        HistoryDao.tryInsert("Bob", "GENERATE_KEY", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_display:**
```java
    try {
        peerKey = LocalExchange.loadPublicKey("A.pub");
        txt_peerkey.setText(CryptoUtil.toBase64(peerKey.getEncoded()));
        txt_peerkey.setCaretPosition(0);
        lbl_status.setText("Đã đọc khóa công khai của Alice. " + HistoryDao.tryInsert("Bob", "READ_A.PUB", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Bob", "READ_A.PUB", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_secret:**
```java
    if (myKeys == null || peerKey == null) {
        JOptionPane.showMessageDialog(this, "Cần bấm Bob's Key Generate và Alice's Key Display trước.");
        return;
    }
    try {
        secret = CryptoUtil.sharedSecret(myKeys.getPrivate(), peerKey);
        txt_secret.setText(CryptoUtil.toHex(secret));
        txt_secret.setCaretPosition(0);
        txt_fingerprint.setText(CryptoUtil.fingerprint(secret));
        lbl_status.setText("Bí mật chung " + secret.length + " byte. " + HistoryDao.tryInsert("Bob", "MAKE_SECRET", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Bob", "MAKE_SECRET", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_encryptkey:**
```java
    if (secret == null) {
        JOptionPane.showMessageDialog(this, "Hãy bấm Make Secret Key trước.");
        return;
    }
    try {
        String desKey = CryptoUtil.toHex(CryptoUtil.deriveDesKey(secret));
        LocalExchange.saveText("B.txt", desKey);
        txt_deskey.setText(desKey);
        lbl_status.setText("<html>Đã lưu khóa DES vào " + LocalExchange.path("B.txt") + " "
                + HistoryDao.tryInsert("Bob", "SAVE_B.TXT", "SUCCESS") + "</html>");
    } catch (Exception ex) {
        HistoryDao.tryInsert("Bob", "SAVE_B.TXT", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

---

## 5. frm_DESCS  — title: `DESCS - DES với khóa Diffie-Hellman`

Điều khiển (Bảng 4.6): Label tiêu đề `MÃ HÓA DES BẰNG KHÓA CHUNG DIFFIE-HELLMAN` (Segoe UI 18 Bold);
Text Field `txt_key`; Button `btn_alicekey`=Open Alice's Key; Button `btn_bobkey`=Open Bob's Key;
Text Area `txt_plaintext` (lineWrap, rows=3); Text Area `txt_ciphertext` (lineWrap, rows=3);
Button `btn_encrypt`=Encrypt; Button `btn_decrypt`=Decrypt; Button `btn_save`=Save to File;
Button `btn_open`=Open File; Label `lbl_status`.

**btn_alicekey:**
```java
    try {
        txt_key.setText(LocalExchange.loadText("A.txt"));
        lbl_status.setText("Đã nạp khóa DES của Alice từ A.txt.");
    } catch (Exception ex) {
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_bobkey:**
```java
    try {
        txt_key.setText(LocalExchange.loadText("B.txt"));
        lbl_status.setText("Đã nạp khóa DES của Bob từ B.txt.");
    } catch (Exception ex) {
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_encrypt:**
```java
    String plaintext = txt_plaintext.getText();
    try {
        txt_ciphertext.setText(CryptoUtil.encryptDes(plaintext, txt_key.getText()));
        lbl_status.setText("Đã mã hóa DES. " + HistoryDao.tryInsert("DESCS", "ENCRYPT", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("DESCS", "ENCRYPT", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_decrypt:**
```java
    try {
        txt_plaintext.setText(CryptoUtil.decryptDes(txt_ciphertext.getText(), txt_key.getText()));
        lbl_status.setText("Đã giải mã DES. " + HistoryDao.tryInsert("DESCS", "DECRYPT", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("DESCS", "DECRYPT", "FAIL");
        JOptionPane.showMessageDialog(this, "Giải mã thất bại (sai khóa hoặc bản mã hỏng): " + ex.getMessage(),
                "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_save:**
```java
    String path = FileTextIO.saveText(this, txt_ciphertext, "descs_ciphertext.txt");
    if (path != null) {
        lbl_status.setText("Đã lưu: " + path);
    }
```

**btn_open:**
```java
    String path = FileTextIO.openText(this, txt_ciphertext);
    if (path != null) {
        lbl_status.setText("Đã mở: " + path);
    }
```

---

## 6. frm_socket_Server  — title: `Socket Server - DH + AES-GCM`

Điều khiển (Bảng 4.8): Label tiêu đề `TCP SOCKET SERVER (DIFFIE-HELLMAN + AES-GCM)` (Segoe UI 18 Bold);
Text Field `txt_port`=12345; Button `btn_start`=Start; Button `btn_stop`=Stop;
Text Area `txt_log` (lineWrap, rows=3, editable off); Label `lbl_status`=Server chưa chạy.

**Phần đầu tệp:**
```java
package week_04;

import javax.swing.JOptionPane;
import javax.swing.SwingUtilities;

public class frm_socket_Server extends javax.swing.JFrame {

    private ServerWorker worker;   // server chạy ở luồng nền

    public frm_socket_Server() {
        initComponents();
        setLocationRelativeTo(null);
        btn_stop.setEnabled(false);
    }
    // ...
```

**Hàm log** (dán ngay SAU dấu `}` đóng của constructor):
```java
    /** Thêm một dòng vào ô nhật ký (an toàn khi gọi từ luồng nền). */
    private void log(String line) {
        SwingUtilities.invokeLater(() -> txt_log.append(line + "\n"));
    }
```

**btn_start:**
```java
    try {
        int port = Integer.parseInt(txt_port.getText().trim());
        worker = new ServerWorker(port, this::log);
        worker.start();
        btn_start.setEnabled(false);
        btn_stop.setEnabled(true);
        lbl_status.setText("Đang chạy ở cổng " + port + ". " + HistoryDao.tryInsert("Server", "START " + port, "SUCCESS"));
    } catch (Exception ex) {
        JOptionPane.showMessageDialog(this, "Không mở được cổng: " + ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_stop:**
```java
    if (worker != null) {
        worker.stop();
    }
    btn_start.setEnabled(true);
    btn_stop.setEnabled(false);
    lbl_status.setText("Đã dừng server. " + HistoryDao.tryInsert("Server", "STOP", "SUCCESS"));
```

---

## 7. frm_socket_Client  — title: `Socket Client - DH + AES-GCM`

Điều khiển (Bảng 4.9): Label tiêu đề `TCP SOCKET CLIENT (DIFFIE-HELLMAN + AES-GCM)` (Segoe UI 18 Bold);
Text Field `txt_host`=127.0.0.1; Text Field `txt_port`=12345; Button `btn_connect`=Connect;
Button `btn_disconnect`=Disconnect; Text Area `txt_message` (lineWrap, rows=3);
Button `btn_send`=Send to Server; Text Area `txt_log` (lineWrap, rows=3, editable off); Label `lbl_status`=Chưa kết nối.

**Phần đầu tệp:**
```java
package week_04;

import java.net.Socket;
import javax.swing.JOptionPane;

public class frm_socket_Client extends javax.swing.JFrame {

    private SocketProtocol.Channel channel;   // null = chưa kết nối

    public frm_socket_Client() {
        initComponents();
        setLocationRelativeTo(null);
        btn_send.setEnabled(false);
        btn_disconnect.setEnabled(false);
    }
    // ...
```

**btn_connect:**
```java
    try {
        String host = txt_host.getText().trim();
        int port = Integer.parseInt(txt_port.getText().trim());
        Socket socket = new Socket(host, port);
        channel = SocketProtocol.client(socket);          // bắt tay Diffie-Hellman
        txt_log.append("Đã kết nối " + host + ":" + port + " | vân tay khóa AES = " + channel.keyFingerprint() + "\n");
        btn_connect.setEnabled(false);
        btn_send.setEnabled(true);
        btn_disconnect.setEnabled(true);
        lbl_status.setText("Đã kết nối. " + HistoryDao.tryInsert("Client", "CONNECT " + host + ":" + port, "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Client", "CONNECT", "FAIL");
        JOptionPane.showMessageDialog(this, "Không kết nối được (Server đã Start chưa?): " + ex.getMessage(),
                "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_send:**
```java
    String message = txt_message.getText();
    if (message.isEmpty()) {
        JOptionPane.showMessageDialog(this, "Hãy nhập thông điệp.");
        return;
    }
    try {
        String ciphertext = channel.send(message);
        txt_log.append("Đã gửi ciphertext: " + ciphertext + "\n");
        lbl_status.setText("Đã gửi " + message.length() + " ký tự. " + HistoryDao.tryInsert("Client", "SEND", "SUCCESS"));
    } catch (Exception ex) {
        HistoryDao.tryInsert("Client", "SEND", "FAIL");
        JOptionPane.showMessageDialog(this, ex.getMessage(), "Lỗi", JOptionPane.ERROR_MESSAGE);
    }
```

**btn_disconnect:**
```java
    try {
        channel.close();
    } catch (Exception ex) {
        // bỏ qua lỗi khi đóng
    }
    channel = null;
    txt_log.append("Đã ngắt kết nối.\n");
    btn_connect.setEnabled(true);
    btn_send.setEnabled(false);
    btn_disconnect.setEnabled(false);
    lbl_status.setText("Đã ngắt kết nối. " + HistoryDao.tryInsert("Client", "DISCONNECT", "SUCCESS"));
```

---

## 8. frm_Menu  — title: `LAB 4 - Diffie-Hellman và Socket`  (giữ EXIT_ON_CLOSE)

Điều khiển (Bảng 4.10): Label tiêu đề `LAB 4 - DIFFIE-HELLMAN VÀ TCP SOCKET` (Segoe UI 20 Bold);
Button `btn_alice`=4.1 Alice; `btn_bob`=4.1 Bob; `btn_descs`=4.1 DESCS;
`btn_server`=4.2 Socket Server; `btn_client`=4.2 Socket Client; `btn_sql`=Kết nối SQL Server;
`btn_history`=Xem lịch sử.

```java
    // btn_alice
    new frm_Alice().setVisible(true);
    // btn_bob
    new frm_Bob().setVisible(true);
    // btn_descs
    new frm_DESCS().setVisible(true);
    // btn_server
    new frm_socket_Server().setVisible(true);
    // btn_client
    new frm_socket_Client().setVisible(true);
    // btn_sql
    new frm_KetNoiSQL().setVisible(true);
    // btn_history
    new frm_LichSu().setVisible(true);
```

Sau khi đủ 8 form: Run Project (F6) sẽ mở frm_Menu.
