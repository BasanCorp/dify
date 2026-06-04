# HƯỚNG DẪN THAY THẾ LOGO VÀ THƯƠNG HIỆU DIFY THÀNH TỔ BỘ MÔN HÀN
### Dành cho Dự án Bản quyền của Trường Cao đẳng Cơ điện Hà Nội (HCEM) - Khoa Cơ khí - Tổ Bộ môn Hàn

Để "Việt hóa" và chuyển đổi toàn bộ giao diện của nền tảng Dify (bao gồm trang đăng nhập, bảng điều khiển quản trị, và giao diện WebApp chatbot chia sẻ với sinh viên) thành thương hiệu của **Tổ Bộ môn Hàn - HCEM**, Thầy/Cô và đội ngũ kỹ thuật cần thay thế các tệp logo và cập nhật các dòng văn bản cấu hình trong mã nguồn dưới đây.

---

## 🖼️ PHẦN 1: CÁC FILE LOGO VÀ FAVICON CẦN THAY THẾ
Tất cả các tệp hình ảnh logo của Dify nằm trong thư mục: `web/public/logo/` và `web/public/`.

### 1. Thay thế các Logo chính thức (trong `web/public/logo/`)
Hãy chuẩn bị logo Tổ Bộ môn Hàn (hoặc logo HCEM) và xuất ra các định dạng tương ứng dưới đây để ghi đè:

| Đường dẫn tệp tin | Kích thước | Tác dụng hiển thị | Gợi ý thay thế |
| :--- | :---: | :--- | :--- |
| `web/public/logo/logo.svg` | SVG | Logo chính của Dify (hiển thị ở trang Đăng nhập và góc trên bên trái Dashboard). | Thay thế bằng logo HCEM dạng định dạng **SVG** vector. |
| `web/public/logo/logo-site.png` | `144 x 56 px` | Logo hiển thị trên menu điều hướng chính của trang quản trị. | Thay thế bằng logo HCEM (nền trong suốt, màu xanh/đen). |
| `web/public/logo/logo-site-dark.png` | `144 x 56 px` | Logo hiển thị khi người dùng bật chế độ tối (Dark Mode). | Thay thế bằng logo HCEM (nền trong suốt, màu trắng sáng). |
| `web/public/logo/logo-monochrome-white.svg` | SVG | Logo đơn sắc màu trắng sử dụng ở một số chân trang và bảng điều khiển. | Thay thế bằng logo HCEM bản đơn sắc màu trắng (SVG). |

### 2. Thay thế Logo trong Khung Chat WebApp (gửi cho HSSV)
Đây là các logo hiển thị trên giao diện trò chuyện mà học sinh sinh viên sẽ nhìn thấy trực tiếp:

| Đường dẫn tệp tin | Kích thước | Tác dụng hiển thị |
| :--- | :---: | :--- |
| `web/public/logo/logo-embedded-chat-avatar.png` | `80 x 80 px` | Ảnh đại diện (Avatar) mặc định của Chatbot ở góc dưới màn hình hoặc trong khung chat. |
| `web/public/logo/logo-embedded-chat-header.png` | `82 x 20 px` | Logo nằm trên thanh tiêu đề của cửa sổ chat WebApp. |
| `web/public/logo/logo-embedded-chat-header@2x.png` | `164 x 40 px` | Logo tiêu đề chat cho màn hình độ phân giải cao (Retina). |
| `web/public/logo/logo-embedded-chat-header@3x.png` | `246 x 60 px` | Logo tiêu đề chat cho các thiết bị di động đời mới. |

### 3. Thay thế biểu tượng Favicon (biểu tượng tab trình duyệt)
Các file này nằm trực tiếp trong thư mục `web/public/`:
* **Favicon chính**: `web/public/favicon.ico` (kích thước `32x32 px` hoặc `48x48 px`).
* **Apple Touch Icon**: `web/public/apple-touch-icon.png` (kích thước `180x180 px`, dùng cho thiết bị iOS).
* **Các Icon Android/PWA**: Thay thế các file `icon-72x72.png`, `icon-96x96.png`, `icon-192x192.png`, `icon-512x512.png` bằng icon có hình mặt nạ hàn hoặc logo HCEM tương ứng.

---

## 📝 PHẦN 2: THAY ĐỔI CÁC DÒNG VĂN BẢN THƯƠNG HIỆU TRONG CODE

### 1. Thay đổi chân trang "POWERED BY DIFY" ở WebApp Chatbot
Khi sinh viên trò chuyện, ở dưới cùng khung chat thường hiển thị dòng chữ "POWERED BY Dify".
* **File cần chỉnh sửa**: `web/app/components/custom/custom-web-app-brand/components/powered-by-brand.tsx`
* **Dòng số 23**:
  ```tsx
  // Gốc:
  <div className="system-2xs-medium-uppercase text-text-tertiary">POWERED BY</div>
  
  // Sửa thành:
  <div className="system-2xs-medium-uppercase text-text-tertiary">SẢN PHẨM CỦA</div>
  ```
* **Dòng số 26**:
  ```tsx
  // Gốc:
  : <DifyLogo size="small" />}
  
  // Sửa để hiển thị chữ "TỔ BỘ MÔN HÀN - HCEM" thay cho Logo Dify mặc định:
  : <span className="font-bold text-xs text-text-secondary">TỔ BỘ MÔN HÀN - HCEM</span>}
  ```

---

### 2. Thay đổi Tiêu đề WebApp hiển thị trên trình duyệt (HTML Title)
Khi mở ứng dụng trên điện thoại hoặc máy tính, tiêu đề tab trình duyệt sẽ mặc định hiển thị chữ "Dify".
* **File cần chỉnh sửa 1**: `web/app/layout.tsx` (Dòng số 46):
  ```tsx
  // Gốc:
  <meta name="apple-mobile-web-app-title" content="Dify" />
  
  // Sửa thành:
  <meta name="apple-mobile-web-app-title" content="Tổ Bộ Môn Hàn - HCEM" />
  ```

* **File cần chỉnh sửa 2**: `web/public/manifest.json` (Cấu hình WebApp di động):
  ```json
  // Gốc:
  "name": "Dify",
  "short_name": "Dify",
  "description": "Build Production Ready Agentic AI Solutions",
  
  // Sửa thành:
  "name": "Trợ lý ảo Tổ Bộ môn Hàn - HCEM",
  "short_name": "Bộ môn Hàn HCEM",
  "description": "Hệ thống hỗ trợ học tập và thực hành hàn thuộc Khoa Cơ khí - Cao đẳng Cơ điện Hà Nội",
  ```

---

### 3. Thay đổi các nhãn dịch tiếng Việt (Localization)
Các nhãn dịch hiển thị trên giao diện người dùng tiếng Việt nằm trong thư mục `web/i18n/vi-VN/`.

* **Trang Đăng nhập / Chào mừng (`web/i18n/vi-VN/login.json`)**:
  * Dòng 46: `"explore": "Khám phá Dify"` -> Đổi thành `"explore": "Khám phá Trợ Lý Hàn HCEM"`
  * Dòng 50: `"go": "Đi đến Dify"` -> Đổi thành `"go": "Đăng nhập hệ thống"`
  * Dòng 115: `"welcome": "Chào mừng bạn đến với Dify, vui lòng đăng nhập để tiếp tục."` 
    -> Đổi thành: `"welcome": "Hệ thống hỗ trợ học tập & thực hành hàn - Tổ Bộ môn Hàn - Khoa Cơ khí - HCEM. Vui lòng đăng nhập để tiếp tục."`

* **Trang quản trị chính (`web/i18n/vi-VN/common.json`)**:
  * Dòng 3-4: Thay thế các nhãn `"Dify {{version}}..."` thành `"Hệ thống Trợ lý Hàn HCEM {{version}}..."`
  * Dòng 44: `"account.langGeniusAccount": "Tài khoản Dify"` -> Đổi thành `"Tài khoản nội bộ HCEM"`

* **Xóa dòng chữ quảng cáo thương hiệu ở Chatbot chia sẻ (`web/i18n/vi-VN/custom.json`)**:
  * Dòng 20: `"webapp.removeBrand": "Xóa \"Được hỗ trợ bởi Dify\""`
    -> Đổi thành: `"webapp.removeBrand": "Ẩn thông tin thương hiệu Tổ Bộ môn"`

---

## 🛠️ HƯỚNG DẪN KỸ THUẬT CHO QUẢN TRỊ VIÊN ĐỂ ÁP DỤNG THAY ĐỔI
Sau khi thay thế các tệp logo hình ảnh và chỉnh sửa văn bản trong mã nguồn:

1. **Nếu đang chạy trực tiếp từ mã nguồn (Local Source Code)**:
   * Chạy lệnh đóng gói lại frontend:
     ```bash
     cd web
     pnpm build
     ```
2. **Nếu đang chạy bằng Docker Compose**:
   * Thầy/Cô cần build lại docker image cho phần `web` (frontend) để áp dụng các thay đổi trong mã nguồn:
     ```bash
     docker compose down
     docker compose build web
     docker compose up -d
     ```
