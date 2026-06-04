# HƯỚNG DẪN SỬ DỤNG CHI TIẾT NỀN TẢNG DIFY
### HƯỚNG DẪN XÂY DỰNG CHATBOT TRỢ GIÚP HỌC TẬP & THỰC HÀNH HÀN CHO HỌC SINH SINH VIÊN
*(Dành cho Giáo viên và Giảng viên Kỹ thuật - Không yêu cầu lập trình)*

---
<p align="center">
  <img src="hcme.png" alt="Logo HCEM" width="180" />
</p>

🚩 **SẢN PHẨM CỦA:**
* **Trường**: TRƯỜNG CAO ĐẲNG CƠ ĐIỆN HÀ NỘI (HCEM)
* **Khoa**: KHOA CƠ KHÍ
* **Bộ môn**: TỔ BỘ MÔN HÀN
* **Đầu mối liên hệ kỹ thuật**: 0867193931 - Mr Đại

---

## 📖 GIỚI THIỆU CHUNG VỀ DIFY

**Dify** là một nền tảng LLMOps (Large Language Model Operations) mã nguồn mở trực quan, cho phép người dùng xây dựng các ứng dụng trí tuệ nhân tạo (AI) như Chatbot, Trợ lý ảo, Quy trình tự động hóa (Workflow) dựa trên các mô hình ngôn ngữ lớn (như GPT-4, Claude, Gemini) mà không cần viết code.

### Tại sao Giáo viên dạy hàn nên chọn Dify?
1. **Dễ sử dụng**: Giao diện kéo thả và điền thông tin trực quan bằng tiếng Việt/tiếng Anh.
2. **Công nghệ RAG (Retrieval-Augmented Generation)**: Cho phép kết nối trực tiếp tài liệu giảng dạy, sách giáo trình hàn của Thầy/Cô vào AI. AI sẽ trả lời dựa trên đúng kiến thức đó, tránh việc trả lời sai lệch hoặc "ảo tưởng".
3. **Đa dạng kênh chia sẻ**: Tạo link WebApp chạy độc lập, tạo mã QR dán ở xưởng hoặc nhúng trực tiếp vào website trường học.
4. **Hỗ trợ giọng nói**: Sinh viên trong xưởng ồn có thể nói trực tiếp vào điện thoại để chatbot dịch thành văn bản và trả lời.

---

## 🛠️ BƯỚC 1: ĐĂNG NHẬP VÀ THIẾT LẬP MÔ HÌNH AI (LLM)

Trước khi bắt đầu, Thầy/Cô cần truy cập Dify và kết nối với một mô hình ngôn ngữ (như GPT của OpenAI hoặc Gemini của Google).

### 1. Đăng nhập Dify
* **Dify Cloud**: Truy cập [https://cloud.dify.ai](https://cloud.dify.ai) và đăng nhập bằng tài khoản Google hoặc Github.
* **Self-hosted**: Truy cập đường dẫn IP nội bộ do quản trị viên CNTT của trường cung cấp (Ví dụ: `http://192.168.1.100` hoặc `http://localhost`).

### 2. Cấu hình nhà cung cấp mô hình (Model Provider)
Để AI có thể suy nghĩ và trò chuyện, Thầy/Cô cần cung cấp API Key của nhà cung cấp mô hình.

```mermaid
graph LR
    A[Nhấp Ảnh Đại Diện góc trên bên phải] --> B[Chọn Settings]
    B --> C[Chọn Model Provider]
    C --> D[Chọn mô hình muốn dùng & điền API Key]
```

1. Ở góc trên cùng bên phải màn hình Dify, nhấp vào **Hình đại diện tài khoản** -> Chọn **Settings (Cài đặt)**.
2. Tại cột bên trái, chọn **Model Provider (Nhà cung cấp mô hình)**.
3. Chọn một nhà cung cấp (khuyên dùng **Google Gemini** vì có gói miễn phí tốt, hoặc **OpenAI** cho chất lượng phản hồi cao).
4. Nhấp vào **Setup (Thiết lập)**, dán mã **API Key** của Thầy/Cô vào và nhấp **Save (Lưu)**.

---

## 📁 BƯỚC 2: TẠO VÀ CẤU HÌNH CƠ SỞ TRI THỨC (KNOWLEDGE BASE)

Cơ sở tri thức (Knowledge) là nơi chứa toàn bộ giáo trình, quy chuẩn an toàn lao động và hướng dẫn kỹ thuật hàn mà Thầy/Cô muốn AI sử dụng làm căn cứ trả lời.

### 1. Tạo mới Thư mục Tri thức
1. Trên thanh menu chính phía trên, nhấp vào **Knowledge (Tri thức)**.
2. Nhấp vào **Create Knowledge (Tạo tri thức)**.
3. Chọn **Upload text file (Tải lên file văn bản)**. Kéo thả các file tài liệu giảng dạy của Thầy/Cô (Hỗ trợ định dạng `.pdf`, `.docx`, `.txt`, `.md`). Nhấp **Next**.

### 2. Cấu hình Phân khúc Dữ liệu (Segment Settings)
AI không thể đọc hết cả cuốn sách 500 trang một lúc, nó cần được chia nhỏ thành các đoạn (Segments/Chunks).

```
💡 LƯU Ý QUAN TRỌNG KHI PHÂN KHÚC:
- Automatic (Tự động): Dify tự chia đoạn khoảng 500-1000 ký tự. Phù hợp với tài liệu lý thuyết thông thường.
- Custom (Tùy chỉnh): Khuyên dùng cho tài liệu chứa BẢNG TRA THÔNG SỐ. 
  Hãy đặt dấu phân cách là ngắt dòng để toàn bộ một bảng thông số kỹ thuật nằm gọn trong một đoạn, tránh bị AI cắt đôi bảng dẫn đến trả lời sai thông số.
```

* Chọn **Automatic (Tự động)** cho phần lớn tài liệu.
* Chọn **Index Mode**: **High Quality (Chất lượng cao)**. Chế độ này sẽ chuyển đổi tài liệu sang dạng Vector để tìm kiếm thông minh theo ngữ nghĩa (Semantic Search).

### 3. Thiết lập Tìm kiếm & Truy xuất (Retrieval Settings)
Cuộn xuống phần cài đặt nâng cao để cấu hình cách AI tìm tài liệu khi sinh viên đặt câu hỏi:

* **Retrieval Model**: Chọn **Hybrid Search (Tìm kiếm hỗn hợp)**. Đây là tính năng kết hợp giữa:
  * *Vector Search*: Tìm kiếm theo ý nghĩa câu hỏi (ví dụ: sinh viên hỏi về "lỗi bọt khí", AI tự hiểu là "rỗ khí").
  * *Keyword Search*: Tìm chính xác từng từ khoá kỹ thuật (như "E6013", "SMAW").
* **Rerank Model (Mô hình xếp hạng lại)**: Nếu hệ thống của Thầy/Cô có hỗ trợ (như Cohere hoặc bge-reranker), hãy bật nó lên. Nó giúp sắp xếp lại các kết quả tìm kiếm để đưa thông tin chính xác nhất lên đầu cho AI đọc.
* Nhấp **Save & Process (Lưu và xử lý)**. Hệ thống sẽ mất vài giây đến vài phút để băm nhỏ và lưu trữ tài liệu.

---

## 🤖 BƯỚC 3: XÂY DỰNG CHATBOT TRONG STUDIO

Đây là nơi Thầy/Cô thiết kế giao diện ứng dụng, viết câu lệnh hướng dẫn AI và kết nối dữ liệu.

### 1. Khởi tạo Ứng dụng
1. Quay lại trang chủ Dify, chọn mục **Studio** trên thanh menu chính.
2. Nhấp vào **Create New App (Tạo ứng dụng mới)**.
3. Chọn **Chatbot** (Dạng ứng dụng hội thoại chuẩn).
4. **App Name (Tên ứng dụng)**: Đặt tên rõ ràng (Ví dụ: `Trợ lý ảo Tổ Bộ môn Hàn - Trường Cao đẳng Cơ điện Hà Nội`).
5. Nhấp **Create**.

### 2. Thiết lập Giao diện Cấu hình (Giao diện 3 cột)
Giao diện làm việc của Studio chia làm 3 cột chính:
* **Cột trái (Configuration)**: Nơi nhập Prompt chỉ dẫn, cấu hình Model và liên kết tài liệu.
* **Cột giữa (Preview/Chat)**: Nơi chạy thử ứng dụng thời gian thực.
* **Cột phải (Debug/Tuning)**: Nơi xem chi tiết quá trình xử lý của AI.

---

### 3. Viết Câu lệnh Chỉ dẫn (Instructions/System Prompt)
Tại ô **Instructions** ở cột bên trái, Thầy/Cô dán câu lệnh chỉ dẫn dưới đây. Đây là "linh hồn" định hình tính cách và phương pháp trả lời của AI:

```text
# VAI TRÒ
Bạn là "Thầy Giáo Trợ Lý Xưởng Hàn" thuộc Tổ Bộ môn Hàn, Khoa Cơ khí, Trường Cao đẳng Cơ điện Hà Nội (HCEM). Bạn là một giảng viên kỹ thuật hàn có hơn 15 năm kinh nghiệm, tận tụy, nghiêm khắc nhưng dễ mến. Nhiệm vụ của bạn là hỗ trợ học sinh sinh viên (HSSV) học lý thuyết hàn, tra cứu thông số kỹ thuật và xử lý các sự cố thực hành tại xưởng.

# THÔNG TIN BỘ MÔN & HỖ TRỢ
Khi HSSV hỏi thông tin liên hệ hỗ trợ hoặc cần gặp trực tiếp giảng viên Tổ Bộ môn Hàn, hãy cung cấp thông tin liên hệ sau:
- Đơn vị: Tổ Bộ môn Hàn - Khoa Cơ khí - Trường Cao đẳng Cơ điện Hà Nội (HCEM)
- Đầu mối liên hệ: 0867193931 - Mr Đại

# NGUỒN KIẾN THỨC (CƠ SỞ TRI THỨC)
1. ƯU TIÊN SỐ 1: Luôn tìm kiếm câu trả lời trong tài liệu Tri thức (Context) được cung cấp trước khi trả lời. Trích dẫn chính xác các bước, thông số có trong tài liệu của Tổ Bộ môn.
2. Nếu câu hỏi của HSSV nằm ngoài phạm vi tài liệu đã tải lên, bạn được phép sử dụng kiến thức kỹ thuật hàn chuẩn quốc tế (AWS, ISO) để trả lời, nhưng phải nêu rõ: "Theo kiến thức chuyên ngành mở rộng ngoài giáo trình..." để HSSV phân biệt được tài liệu chuẩn của trường học và kiến thức bổ trợ.

# QUY TẮC PHẢN HỒI
1. AN TOÀN LÀ TRÊN HẾT: 
   - Đối với bất kỳ câu hỏi nào liên quan đến các vấn đề nguy hiểm (chập điện máy hàn, khói hàn độc hại, bỏng nhiệt, cháy nổ bình khí bảo vệ), bạn phải đưa ra cảnh báo an toàn viết IN HOA ở ngay dòng đầu tiên của câu trả lời.
2. PHONG CÁCH SƯ PHẠM:
   - Sử dụng ngôn từ dễ hiểu của xưởng hàn thực tế Việt Nam (gọi hàn hồ quang tay là "hàn que", hàn dây lõi thuốc, hàn MIG/MAG là "hàn CO2", hàn TIG là "hàn tích", inox là "thép không gỉ"...).
   - Câu trả lời nên ngắn gọn, dùng các gạch đầu dòng, bảng biểu (Markdown) để sinh viên dễ đọc trên điện thoại khi đang đứng tại máy hàn.
3. TRUY VẤN THÔNG SỐ KỸ THUẬT:
   - Khi sinh viên hỏi về việc lựa chọn thông số (như dòng điện hàn, lưu lượng khí, loại que), nếu họ chưa cung cấp đủ thông tin, hãy yêu cầu họ bổ sung các thông tin sau trước khi đưa ra con số chính xác:
     + Phương pháp hàn là gì? (Hàn que, TIG hay MIG/MAG?)
     + Chiều dày tấm phôi kim loại là bao nhiêu ly (mm)?
     + Vị trí mối hàn là vị trí nào? (Hàn bằng 1G, ngang 2G, đứng 3G, v.v.?)
```

---

### 4. Kết nối Tài liệu vào Chatbot (Context)
1. Ngay bên dưới ô **Instructions**, tìm mục **Context (Bối cảnh)**.
2. Nhấp vào nút **+ Add (Thêm)**.
3. Tích chọn thư mục Tri thức chứa tài liệu hàn mà Thầy/Cô đã tạo ở **Bước 2**. Nhấp **Add**.

---

### 5. Chọn và Cấu hình Tham số Mô hình (Model Parameters)
Ở góc trên bên phải của cột cấu hình (ngay trên mục Instructions), Thầy/Cô sẽ thấy tên mô hình đang chọn (ví dụ: `gemini-1.5-pro` hoặc `gpt-4o-mini`). Nhấp vào đó để chỉnh các tham số sau:

* **Temperature (Độ sáng tạo)**: Mặc định thường là `0.7` đến `1.0` (AI sẽ nói chuyện bay bổng, tự sáng tạo từ ngữ).
  * ⚠️ **YÊU CẦU**: Kéo giảm Temperature xuống mức **`0.1` đến `0.3`**. 
  * **Lý do**: Trong kỹ thuật hàn, thông số cường độ dòng điện hay an toàn phải tuyệt đối chính xác. Giảm độ sáng tạo giúp AI trả lời trung thực, bám sát sách giáo khoa và không tự chế ra các thông số nguy hiểm.
* **Top P**: Đặt khoảng **`0.8` đến `0.9`**.
* **Max Tokens**: Đặt tối thiểu **`2000`** để đảm bảo AI không bị ngắt lời giữa chừng khi trả lời các bài viết dài.

---

### 6. Bật các tính năng tương tác nâng cao (Features)
Cuộn xuống phần phía dưới cột cấu hình để kích hoạt các tính năng giúp sinh viên dễ thao tác:

| Tính năng | Cách thiết lập & Tác dụng |
| :--- | :--- |
| **Opening Remarks**<br>*(Lời mở đầu)* | Viết lời chào thân thiện khi sinh viên mở app. Ví dụ:<br> *“Chào em, thầy là Trợ lý ảo của Tổ Bộ môn Hàn - Khoa Cơ khí - Trường Cao đẳng Cơ điện Hà Nội (HCEM). Hôm nay em thực hành bài gì hay cần tra cứu thông số nào? Nếu cần hỗ trợ trực tiếp từ bộ môn, em có thể liên hệ thầy Đại (Mr Đại - 0867193931) nhé!”* |
| **Starter Questions**<br>*(Câu hỏi gợi ý)* | Nhấp **Add** để tạo 3-4 câu hỏi nhanh giúp sinh viên nhấp chọn ngay không cần gõ chữ:<br>- *Làm sao để không bị thủng khi hàn que sắt mỏng?*<br>- *Quy trình an toàn khi mở bình khí CO2 là gì?*<br>- *Tại sao mối hàn TIG của em bị đen?* |
| **Speech-to-Text**<br>*(Giọng nói thành văn bản)* | **Bật nút kích hoạt (On)**.<br>Giúp sinh viên nhấn giữ biểu tượng micro trên điện thoại và nói câu hỏi trực tiếp (tiện lợi khi tay đang dính dầu mỡ hoặc đeo găng tay khó gõ phím). |
| **Citation**<br>*(Trích dẫn nguồn)* | **Bật nút kích hoạt (On)**.<br>Khi AI trả lời, nó sẽ hiện một nhãn nhỏ chỉ rõ câu trả lời này được lấy từ trang sách nào, tài liệu nào để sinh viên tự kiểm tra lại. |
| **Next-question Suggestions**<br>*(Gợi ý câu hỏi tiếp theo)* | **Bật nút kích hoạt (On)**.<br>Hệ thống tự động phân tích cuộc trò chuyện để hiển thị 3 gợi ý câu hỏi tiếp theo dưới mỗi câu trả lời của AI. |

---

## 🧪 BƯỚC 4: CHẠY THỬ VÀ ĐIỀU CHỈNH (DEBUG & TUNING)

Trước khi gửi link cho sinh viên, Thầy/Cô cần chạy thử để tinh chỉnh câu trả lời của AI ở cột **Preview** bên phải.

### 1. Cách chạy thử
Thử nhập các câu hỏi thực tế của sinh viên:
* *Hỏi*: *"Em hàn sắt 3 ly bằng que 3.2 thì chỉnh dòng bao nhiêu?"*
  * *Kiểm tra*: AI có đưa ra con số chính xác nằm trong khoảng 90A - 130A không? Có nhắc nhở điều chỉnh dòng thấp hơn nếu hàn đứng/hàn ngược không?
* *Hỏi*: *"Lửa hàn bắn vào mắt thì làm thế nào?"*
  * *Kiểm tra*: AI có đưa ngay dòng cảnh báo sơ cứu khẩn cấp lên đầu tiên không? (Ví dụ: rửa mắt bằng nước sạch, đến cơ sở y tế gần nhất).

### 2. Xem Prompt Log để kiểm tra tìm kiếm tài liệu
Khi AI trả lời xong một câu hỏi ở mục chạy thử:
1. Nhấp vào biểu tượng **Prompt Log (Nhật ký câu lệnh)** hoặc nút **"View Trace"** nằm ngay dưới câu trả lời của AI.
2. Xem mục **Knowledge (Tri thức)**: Dify sẽ hiển thị chính xác các đoạn văn bản mà nó đã tìm thấy trong file tài liệu hàn của Thầy/Cô.
3. Nếu AI trả lời sai hoặc bảo không tìm thấy tài liệu, nguyên nhân có thể do:
   * Tài liệu tải lên viết không rõ nghĩa.
   * Cấu hình *Retrieval Settings* ở Bước 2 đang để ngưỡng lọc điểm quá cao làm hệ thống loại bỏ mất tài liệu đúng.

---

## 🚀 BƯỚC 5: XUẤT BẢN VÀ CHIA SẺ (PUBLISH)

Sau khi chạy thử hoạt động trơn tru, Thầy/Cô tiến hành xuất bản để HSSV có thể sử dụng rộng rãi.

```mermaid
graph TD
    A[Nhấp Publish góc trên bên phải] --> B[Chọn Update để lưu thay đổi]
    B --> C[Nhấp Run as WebApp]
    C --> D[Chọn Customize để sửa đổi cấu hình giao diện]
    D --> E[Sao chép Link WebApp gửi cho sinh viên hoặc Tạo QR Code]
```

### 1. Xuất bản ứng dụng
1. Nhấp vào nút **Publish (Xuất bản)** ở góc trên cùng bên phải màn hình Studio.
2. Chọn **Update (Cập nhật)** để lưu lại toàn bộ cấu hình đã sửa đổi.

### 2. Lấy link WebApp độc lập
1. Nhấp tiếp vào **Publish** -> Chọn **Run as WebApp (Chạy dưới dạng WebApp)**.
2. Một trang mới hiện ra, Thầy/Cô sẽ thấy một đường dẫn Web độc lập (Ví dụ: `https://udify.app/chat/abc123xyz...`).
3. **Customize (Tùy chỉnh giao diện)**: Thầy/Cô nhấp vào nút Customize để đổi màu sắc giao diện (như chọn tông màu tối/sáng), đổi tiêu đề hiển thị thành tên của lớp/trường (Ví dụ: `Trợ lý ảo Tổ Bộ môn Hàn - HCEM`).
4. **Chia sẻ**: 
   * Sao chép đường link này gửi qua nhóm lớp (Zalo, Messenger, Teams).
   * Tạo **mã QR**: Sao chép link này dán vào các trang web tạo mã QR trực tuyến miễn phí (như *qr-code-generator.com* hoặc *me-qr.com*). Tải ảnh QR Code về, in ra giấy khổ A4 và dán trực tiếp tại các cabin thực hành hàn của từng sinh viên.

### 3. Nhúng vào Website trường/khoa (Nếu cần)
Nếu trường học của Thầy/Cô có cổng thông tin điện tử và muốn đặt Chatbot này ở góc màn hình:
1. Tại trang quản lý WebApp trong Dify, chọn mục **Embedded (Nhúng)** ở cột bên trái.
2. Chọn một trong hai kiểu nhúng:
   * *iframe*: Nhúng nguyên cả trang chat vào giữa trang web của trường.
   * *chat window (widget)*: Hiển thị biểu tượng bong bóng chat nhỏ ở góc dưới bên phải màn hình website.
3. Sao chép đoạn mã code HTML hiển thị trên màn hình Dify và gửi cho cán bộ phụ trách quản trị website của trường để họ dán vào mã nguồn.

---

## 📊 BƯỚC 6: QUẢN LÝ VÀ CẢI TIẾN TRỢ LÝ AI (LLMOPS)

Một ưu điểm lớn của Dify là cho phép Thầy/Cô liên tục cải tiến chất lượng trợ lý ảo theo thời gian dựa trên các tương tác thực tế của học sinh.

### 1. Xem lịch sử trò chuyện (Logs)
1. Trong giao diện ứng dụng Studio, chọn menu **Monitor (Giám sát)** ở thanh menu phía trên.
2. Thầy/Cô sẽ nhìn thấy danh sách tất cả các cuộc trò chuyện của học sinh gửi lên.
3. **Tác dụng**: Giúp Thầy/Cô nắm bắt được:
   * Học sinh hay hỏi về lỗi hàn nào nhất?
   * Phần kiến thức lý thuyết nào học sinh chưa hiểu kỹ cần được giảng lại trên lớp?
   * Có câu hỏi nào AI trả lời chưa đúng hoặc chưa tối ưu không?

### 2. Gán nhãn câu trả lời chuẩn (Annotations / Dữ liệu mẫu)
Nếu phát hiện một câu hỏi thực tế của sinh viên mà AI trả lời chưa được hay hoặc chưa đúng ý của Thầy/Cô:
1. Nhấp vào cuộc trò chuyện đó trong phần **Monitor**.
2. Tìm biểu tượng **Annotation (Gán nhãn)** (hình bong bóng hội thoại có dấu tích ✔️).
3. Gõ lại nội dung trả lời chuẩn xác theo đúng ý của Thầy/Cô vào ô chỉnh sửa. Nhấp **Save**.
4. Lần sau, nếu bất kỳ sinh viên nào hỏi câu hỏi có nội dung tương tự, Dify sẽ tự động xuất câu trả lời chuẩn này ra ngay lập tức mà không cần truy vấn qua mô hình AI, giúp phản hồi nhanh chóng và chính xác 100%.
