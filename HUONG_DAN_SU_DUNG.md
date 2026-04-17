# 📘 CẨM NANG SỬ DỤNG SPEEDCONCEPT 2.2.x

Chào mừng bạn đến với tài liệu hướng dẫn sử dụng Plugin **SpeedConcept** trên AutoCAD. Bộ plugin này được thiết kế theo đúng triết lý "Real-time Jig" (vẽ xem trước theo thời gian thực), tất cả đều minh bạch và tương tác trực tiếp, giúp Kiến trúc sư/Thiết kế nội thất đẩy tốc độ khai triển lên mức tối đa.

---

### 🔑 TỔNG HỢP TOÀN BỘ DANH SÁCH LỆNH (ĐẦY ĐỦ NHẤT)

| Tên Lệnh | Phím Tắt | Chức năng chính | Bản quyền |
| :--- | :--- | :--- | :--- |
| `SC_WALL` | `SCW` | Vẽ Tường (Đường thẳng, Cong, Chữ nhật). Khóa dính vào Layer hiện hành. | ✅ Miễn phí |
| `SC_JOIN` | `SCJ` | Nối 2 bức tường vuông góc, tự động cắt bỏ phần thừa (Fillet). | 🔒 Pro |
| `SC_DOOR` | `SCD` | Đi viền mép tường, đục lỗ chèn Cửa Đi, Cửa Mở Xếp, Cửa Lùa, Cửa Sổ. | 🔒 Pro |
| `SC_CABINET` | `SCC` | Vẽ hệ Tủ Quần Áo, Kệ đợt thẳng, Tủ Lavabo chậu rửa, Kệ Tivi. | 🔒 Pro |
| `SC_FURNITURE` | `SCF` | Mở Thư viện Nội Thất, nhúng Sofa, Giường, Tab, Bàn ốp sát tường. | 🔒 Pro |
| `SC_SPEEDDIM` | `SDD` | Kéo Dim (kích thước) thông minh theo điểm neo tự động. | 🔒 Pro |
| `SC_LICENSE` | `SCL` | Kiểm tra kết nối Máy chủ, hiển thị UID bảo mật và Trạng thái Pro. | - |
| `SC_HELP` | `SCH` | Khởi chạy bảng trợ giúp tắt ngay trong màn hình AutoCAD. | - |

---

### 1. 🧱 LỆNH VỀ TƯỜNG (SCW / SCJ)

*   **SC_WALL (SCW):** Gọi lệnh, nhập bề dày tường (ví dụ 110, 220), lựa chọn cách vẽ (Line, Arc, Rect). Bức tường sinh ra hoàn toàn tuân thủ theo Màu và Nét của Layer hiện năng.
*   **SC_JOIN (SCJ):** Dùng để xử lý nút giao ngã tư, ngã ba của các nét tường rời rạc. Chỉ cần quét chuột qua 2 đoạn Polyline tường, lệnh sẽ tự động vuốt cắt (Boolean) để tường nối vuông vức hoàn mỹ.

### 2. 🚪 LỆNH LẮP CỬA (SCD) VÀ CÁC PHÍM TẮT ĐỘC QUYỀN

Cửa của SpeedConcept là loại cửa Động lực học (Dynamic). Khi bạn đang rà chuột ốp cửa vào một bức tường, cửa sẽ chiếu tia và tự dọn dẹp (đục) Tường.

> [!IMPORTANT]
> **Các Phím tắt cực mạnh trong lúc trỏ chuột gắp Cửa (SCD):**
> *   **Phím `J` (Justify):** Thay đổi vị trí Gắn tâm theo _chiều ngang_ (Căn Trái, Căn Giữa, Căn Phải lỗ cửa).
> *   **Phím `K` (Depth Justify):** Thay đổi vị trí ôm lề theo _độ dày_ tường (Thụt vào trong, ra ngoài, canh giữa).
> *   **Phím `F` (hoặc Lên/Xuống):** Flip Outside-In - Lật úp bản lề cửa móp sang mặt trong hoặc mặt ngoài của tường.
> *   **Phím `S` (hoặc Trái/Phải):** Swing Left/Right - Lật hướng cánh cửa mở tạt sang trái hoặc phải.
> *   **Phím `T` (Type Toggle):** Cuốn xoay vòng các kiểu (Type) Cửa (Cửa đi, Cửa lùa...) ngay trên thời gian thực mà không cần thoát lệnh!

### 3. 🛋️ LỆNH NỘI THẤT (SCF) VÀ CĂN GÓC TỰ ĐỘNG

Gọi `SCF`, chọn phân loại (Giường, Sofa L, Tab Đầu Giường Vuông/Tròn, Bàn Ăn, Thiết Bị Vệ Sinh...). Đồ nội thất luôn được Auto-Block chặt chẽ và gán cứng về `Layer 0` như chuẩn nguyên bản.

> [!TIP]
> **Các Phím tắt tuyệt kỹ gắp đặt Nội thất (SCF):**
> *   **Phím `R` (Rotate):** Quay cứng góc 90 độ tại chỗ.
> *   **Phím `A` (Align to Wall):** Tự động phát ra xung dò tìm bức Tường gần con chuột nhất, và tự động chốt góc Block song song ôm sát góc vách tường đó.
> *   **Phím `J` (Base Point):** Dịch chuyển điểm neo đặt trỏ chuột trên Block (Sang mép mút Trái, nhảy về tâm Giữa, lướt sang mép Phải) giúp bạn ốp sát nách giường, tủ vào góc không bị lệch ly nào.

### 4. 🗄️ LỆNH HỆ TỦ CABIN (SCC)

### 4. 🗄️ LỆNH HỆ TỦ CABIN (SCC)

**Lệnh Tủ thông minh (SCC):** Gọi giao diện chèn Tủ bằng cách kéo quét 2 điểm (Giống lệnh RECTANG). Tủ lập tức sinh ra vật lý sắc nét và tự động đóng Block Group. 
Nhấn phím số để linh hoạt chuyển đổi chủng loại ngay cả khi chưa thả chuột:
*   **`1` (Tủ Quần Áo):** Khung bao ngoài, nẹp hông trong. Sinh ra sào treo quần áo và **tự động rải hàng loạt các móc áo** xen kẽ góc nghiêng 15 độ.
*   **`2` (Tủ Kệ đợt):** Tự động chia các hộc gỗ dọc/ngang với kích thước lý tưởng ~500mm, và đánh dấu chéo X mượt mà cho mỗi hộc mở.
*   **`3` (Lavabo Vuông) / `4` (Lavabo Tròn):** Thông minh nhận diện chiều dài: Từ 1m2 trở lên tự động nhân bản thành hệ **2 bồn chậu**. Vẽ chi tiết từ thân Vòi cong, núm xả thoát nước, đến vành chậu.
*   **`5` (Kệ Tivi):** Quét 1 hệ tủ vách, Plugin sẽ **tự động phân tích** nội suy ra kích thước màn hình Tivi to nhất có thể lọt lòng (từ 32inch lên đến 100inch màn phẳng), chừa khoảng hở lề 10% rồi vẽ luôn combo Chân đế + Màn hình + dán Text `TV XX"`.
*   **`A` (Auto):** Hệ thống quét sâu và rộng: Nếu bạn vẽ sâu quá 550 tự biến thành Tủ Áo, sâu >350 biến thành Lavabo, còn cạn quá sẽ tự quy hết thành Kệ đợt.

### 5. 📏 TỰ ĐỘNG KÍCH THƯỚC ĐA CHIỀU (SDD)

**Lệnh Kéo Kích: (SDD):** Đánh Dim tốc độ cao tự vỡ mắt (Auto Layer 0). Bấm **`M`** (Mode) để đổi giữa 2 chế độ:
*   **Chế độ Realtime Laser:** Bạn cầm chuột và kéo một tia Laser. Tia này quét căt ngang qua bất cứ vách tường, mép cửa nào, thì một dây lệnh Dim lập tức phóng ra và nướng các con số chuẩn xác kẹp giữa các mũi giao cắt đó. (Nhấn **M** để nắn hướng Dim tùy ý theo cạnh chéo hoặc X, Y).
*   **Chế độ Super Auto Dim:** Chế độ hạng nặng. Bạn cứ việc quét chọn bôi xanh toàn bộ công trình (Tường, Cửa, Nội thất). Nhấn **`L`** (Layers) để quyết định nhả ra 1, 2 hay 3 lớp kích thước:
    *   **Tier 1 (Lỗ rỗng):** Bắt toàn bộ nhịp điệu chi tiết của mép cửa, đỉnh góc. Thuật toán cụm Text-Clustering sẽ tự động so le, chẻ chữ đẩy lên xuống đối với các kích thước quá ngắn để không bao giờ bị đè rối vào nhau!
    *   **Tier 2 (Khoảng nhịp):** Đánh Dim tim/nhịp của các block nguyên khối.
    *   **Tier 3 (Phủ bì):** Bo một vòng DIM tổng kích thước cực đại, bọc trọn toàn bộ khuôn viên công trình.

---

### ⚙️ QUY TRÌNH BUILD DÀNH CHO DEVELOPER 

Bạn không cần mở Visual Studio cho mỗi lần nâng cấp:
1. Chạy file **`force_install.ps1`** dưới quyền Admin: Để dịch đuôi DLL ép tải thẳng lên AutoCAD đang nóng (Test tính năng tức thời).
2. Chạy file **`BUILD_RELEASE.ps1`** trong `/Packaging`: Hệ thống khởi động Inno Setup nhả cỗ máy dập ra file Cài Đặt `Setup.exe` gói gọn gàng.
