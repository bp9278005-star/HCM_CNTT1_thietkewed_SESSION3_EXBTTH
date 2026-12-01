# BÀI LÀM: WIREFRAME & MICROCOPY MÀN HÌNH HỒ SƠ HỘI VIÊN

---

## KHU VỰC 1: ĐẶC TẢ WIREFRAME & HƯỚNG DẪN DỰNG (FIGJAM / GIẤY)

### 1.1. Thông số khung vẽ & lưới 12 cột (quy tắc 8pt)
- **Khung vẽ (Canvas):** Desktop `1440px` chiều rộng (chiều cao tự điều chỉnh theo nội dung, khuyến nghị `1024px` hoặc `1200px` cho màn hình chính).
- **Lưới 12 cột:**
  - Lề trái / phải (`Margin`): `80px` mỗi bên.
  - Khoảng cách giữa các cột (`Gutter`): `24px`.
  - Độ rộng mỗi cột (`Column width`):
    $$\text{Column width} = \frac{1440 - (2 \times 80) - (11 \times 24)}{12} = \frac{1440 - 160 - 264}{12} = \frac{1016}{12} \approx 84.67\text{px}$$
- **Phân bổ cột:**
  - **Cột trái (4 cột):** Tóm tắt hồ sơ (chiều rộng vùng nội dung $= 4 \times 84.67 + 3 \times 24 = 410.67\text{px}$).
  - **Cột phải (8 cột):** Cách cột trái `24px` (chiều rộng vùng nội dung $= 8 \times 84.67 + 7 \times 24 = 845.33\text{px}$), gồm:
    - **Khối xác thực** (phía trên).
    - **Khối quyền lợi** (phía dưới).
- **Khoảng cách & kích thước bắt buộc:**
  - Đệm trong thẻ / khối (`Padding`): `24px`.
  - Khoảng cách giữa các trường nhập / dòng mục (`Gap` nhỏ): `16px`.
  - Khoảng cách giữa các khối lớn (`Block gap`): `48px`.
  - Chiều cao ô nhập (`Input height`) và nút (`Button height`): `48px`.

### 1.2. Bảng màu thang xám & độ tương phản
> *Lưu ý: Chỉ dùng thang xám, không dùng màu sắc sặc sỡ. Ghi rõ mã màu cạnh mỗi mảng màu trên FigJam.*

- **Nền chính / nền thẻ:** `#FFFFFF` (Trắng).
- **Nền phụ / vùng tải ảnh / dải lưới mờ:** `#F5F5F5` hoặc `#EBEBEB` (xám rất nhạt để phân tách vùng/đường dóng).
- **Chữ chính / tiêu đề / nhãn nổi bật:** `#1A1A1A` hoặc `#000000` (tương phản cao trên nền trắng).
- **Chữ phụ / mô tả / ghi chú:** `#595959` (đạt tỷ lệ tương phản `7,00:1` trên nền trắng).
- **Viền ô nhập, viền thẻ/nút:** `#757575` (đạt tỷ lệ tương phản `4,61:1` trên nền trắng).

### 1.3. Bốn cấp chữ (Typography scale)
> *Ghi rõ cỡ chữ (`px`) cạnh mỗi cấp chữ trên bản vẽ.*

1. **Tiêu đề màn hình:** `32px` (Bold / SemiBold — điểm nổi bật 1 theo F-Pattern).
2. **Tiêu đề khối:** `24px` đậm (`Bold`).
3. **Nội dung:** `16px` (`Regular` / `Medium`).
4. **Ghi chú / nhãn phụ:** `12px` (`Regular` / `Medium`).

### 1.4. Bố cục F-Pattern & cấu trúc 3 khối bắt buộc

#### Điểm nổi bật theo F-Pattern
- **Điểm 1 (đầu trục ngang trên cùng):** Tiêu đề màn hình (`32px`): **"Hồ sơ hội viên"**.
- **Điểm 2 (trục quét ngang tiếp theo / vùng hành động chính):** Nút gửi (`48px` chiều cao, viền `#757575` hoặc nền xám đậm `#262626` chữ `#FFFFFF`) đặt rõ ràng trong khối xác thực bên phải.

#### Khối 1: Tóm tắt hồ sơ (4 cột trái, padding `24px`, viền `#757575`)
- Tiêu đề khối (`24px` đậm): `Tóm tắt hồ sơ`
- Khung ảnh đại diện (hình vuông hoặc tròn, ghi kích thước `px` cạnh khung, ví dụ `96px x 96px`).
- Họ tên hội viên (`16px`).
- Mã hội viên (`16px` hoặc `12px` nhãn + `16px` mã).
- Nhãn đối tượng (`12px` / `16px`, ví dụ: `Học sinh - Sinh viên` hoặc `Thành viên phổ thông`).

#### Khối 2: Khối xác thực (8 cột phải — phía trên, padding `24px`, viền `#757575`)
- Tiêu đề khối (`24px` đậm): `Xác thực thẻ HSSV & độ tuổi`
- **Nhãn trạng thái hồ sơ:** Luôn có chữ + ký hiệu/biểu tượng đơn giản (không chỉ phân biệt bằng sắc độ xám).
- **Ô ngày sinh** (chiều cao `48px`, viền `#757575`) kèm **dòng giải thích** (`12px`, màu `#595959`, nêu quy tắc đủ 18 tuổi cho phim T18: ngày sinh không muộn hơn ngày xem trừ 18 năm).
- **Vùng tải ảnh thẻ** kèm **dòng ghi định dạng cho phép** ngay cạnh/bên trong (`12px`, màu `#595959`: `JPG hoặc PNG, tối đa 5MB, thấy rõ ảnh và họ tên, không mất góc thẻ`).
- **Hàng nút hành động** (cách nhau `16px`):
  - Nút chính: **Gửi hồ sơ** (hoặc **Gửi lại hồ sơ**), chiều cao `48px`.
  - Nút phụ: **Xem điều khoản**, chiều cao `48px`, viền `#757575`.

#### Khối 3: Khối quyền lợi (8 cột phải — phía dưới, cách khối trên `48px`, padding `24px`, viền `#757575`)
- Tiêu đề khối (`24px` đậm): `Quyền lợi hội viên`
- Khoảng cách giữa các dòng: `16px` (`16px` cỡ chữ):
  1. **Ưu đãi ngày thường:** Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu (sau khi xác thực HSSV; cuối tuần không giảm).
  2. **Phụ thu ghế VIP:** Phụ thu ghế VIP 15.000đ không áp dụng giảm giá.
  3. **Quy định phim T18:** Kiểm tra giấy tờ tùy thân / đủ 18 tuổi (ngày sinh không muộn hơn ngày xem trừ 18 năm).

---

### 1.5. Bốn trạng thái của khối xác thực (yêu cầu mục 4.3)
> *Vẽ màn hình chính ở trạng thái **Chưa gửi**, sau đó vẽ riêng 3 biến thể khối xác thực còn lại. Mỗi trạng thái khác nhau ở: (1) Nhãn + ký hiệu, (2) Dòng thông báo, (3) Nút hành động.*

1. **Trạng thái 1 — Chưa gửi (trên màn hình chính):**
   - **Nhãn & ký hiệu:** `[○] Chưa gửi`
   - **Dòng thông báo / hướng dẫn:** Vùng tải ảnh trống kèm hướng dẫn tải ảnh thẻ HSSV (`JPG/PNG`, `< 5MB`, rõ ảnh, họ tên, đủ 4 góc) và nhập ngày sinh.
   - **Nút hành động:** Nút chính **Gửi hồ sơ** ở trạng thái **mở** (có thể bấm); nút phụ **Xem điều khoản**.

2. **Trạng thái 2 — Chờ duyệt (vẽ riêng khối xác thực):**
   - **Nhãn & ký hiệu:** `[◷] Chờ duyệt`
   - **Dòng thông báo:** *"Hồ sơ ảnh thẻ HSSV đã được tiếp nhận và đang chờ rạp kiểm duyệt. Bạn sẽ nhận thông báo khi hoàn tất."*
   - **Nút hành động:** Nút chính **Đang chờ duyệt** ở trạng thái **vô hiệu hóa / khóa** (hoặc **Cập nhật ảnh** nếu cho phép đổi trước khi duyệt); nút phụ **Xem điều khoản**.

3. **Trạng thái 3 — Đã xác thực (vẽ riêng khối xác thực):**
   - **Nhãn & ký hiệu:** `[✓] Đã xác thực`
   - **Dòng thông báo:** *"Thẻ HSSV đã được xác thực. Ưu đãi giảm 20% giá vé cơ bản (Thứ Hai - Thứ Sáu) đã sẵn sàng áp dụng."*
   - **Nút hành động:** Nút chính ở trạng thái **hoàn tất / khóa** (ví dụ: **Đã xác thực**); nút phụ **Xem điều khoản** (hoặc **Cập nhật thẻ** nếu hết hạn).

4. **Trạng thái 4 — Cần bổ sung (vẽ riêng khối xác thực):**
   - **Nhãn & ký hiệu:** `[!] Cần bổ sung`
   - **Dòng thông báo (nêu lý do cụ thể & cách sửa — áp dụng microcopy đã kiểm):** *"Ảnh thẻ bị mất góc và mờ thông tin. Vui lòng chụp lại rõ ảnh, họ tên, đủ 4 góc thẻ (JPG/PNG, dưới 5MB) rồi gửi lại."*
   - **Nút hành động:** Nút chính **Gửi lại hồ sơ** ở trạng thái **mở**; nút phụ **Xem điều khoản**.

---

### 1.6. Hai biến thể dòng kết quả ngày sinh (yêu cầu mục 4.5)
> *Chỉ vẽ 2 dòng kết quả riêng biệt (không vẽ lại cả màn hình), giả định ngày hôm nay là `20/11/2026`.*

- **Hội viên A (Ngày sinh `15/03/2008` — 18 tuổi 8 tháng tại `20/11/2026`):**
  - `[✓] Đủ điều kiện xem phim T18 (18 tuổi 8 tháng tính đến 20/11/2026).`
- **Hội viên B (Ngày sinh `02/12/2008` — 17 tuổi 11 tháng tại `20/11/2026`, tròn 18 tuổi vào `02/12/2026`):**
  - `[!] Chưa đủ điều kiện xem phim T18 (hiện 17 tuổi 11 tháng). Bạn sẽ đủ 18 tuổi vào ngày 02/12/2026.`

---

## KHU VỰC 2: KIỂM BẢN NHÁP AI & PROMPT C.R.A.F.T

### 2.1. Bảng phân tích lỗi bản nháp AI

| Bản nháp của AI | Lỗi số liệu / nghiệp vụ | Lỗi nguyên tắc Heuristic |
| :--- | :--- | :--- |
| **Nhãn quyền lợi:**<br>*"Sinh viên được giảm 25% giá vé mọi ngày trong tuần."* | - **Sai mức giảm:** Quy tắc là giảm **20%** giá vé cơ bản, không phải **25%**.<br>- **Sai ngày áp dụng:** Chỉ áp dụng **Thứ Hai đến Thứ Sáu**, **cuối tuần không giảm** (AI viết "mọi ngày trong tuần").<br>- **Thiếu điều kiện:** Không nêu rõ áp dụng cho *giá vé cơ bản* và *phụ thu ghế VIP 15.000đ không được giảm* (cần cân nhắc đủ ý trong giới hạn ký tự). | - **Heuristic #1 (Visibility of system status / thông tin trạng thái & điều kiện rõ ràng):** Cung cấp thông tin ưu đãi sai lệch so với trạng thái/quy tắc thực tế của hệ thống, dễ gây hiểu nhầm quyền lợi hội viên.<br>- **Heuristic #5 (Error prevention / phòng ngừa lỗi):** Không làm rõ điều kiện áp dụng (ngày trong tuần, vé cơ bản vs ghế VIP), dẫn đến người dùng đặt vé cuối tuần hoặc chọn ghế VIP kỳ vọng được giảm giá và gặp sai lệch khi thanh toán. |
| **Thông báo từ chối:**<br>*"Lỗi 403: dữ liệu ảnh không hợp lệ."* | - **Thiếu lý do cụ thể theo quy tắc:** Quy tắc yêu cầu trạng thái *Cần bổ sung* phải nêu lý do cụ thể (ví dụ: mất góc thẻ, mờ ảnh/họ tên, sai định dạng JPG/PNG hoặc vượt quá 5MB). | - **Heuristic #9 (Help users recognize, diagnose, and recover from errors / nhận diện, chẩn đoán và khắc phục lỗi):** Dùng mã kỹ thuật mơ hồ (`Lỗi 403`) và cụm từ chung chung *"dữ liệu ảnh không hợp lệ"*, không giải thích nguyên nhân cụ thể và không hướng dẫn cách khắc phục (cách chụp/tải lại ảnh đúng chuẩn). |

---

### 2.2. Prompt chuẩn C.R.A.F.T

```text
C - Context (Bối cảnh & Quy tắc nghiệp vụ):
Bạn là UX Writer cho hệ thống ứng dụng/website của chuỗi rạp chiếu phim. Hệ thống có màn hình Hồ sơ hội viên HSSV và kiểm tra độ tuổi xem phim T18.
Quy tắc nghiệp vụ bắt buộc:
- Quyền lợi sau khi xác thực HSSV: Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu. Cuối tuần không giảm. Phụ thu ghế VIP 15.000đ không được giảm.
- Ảnh thẻ hợp lệ: Định dạng JPG hoặc PNG, dung lượng dưới 5MB, thấy rõ ảnh và họ tên, không mất góc thẻ.
- Trạng thái Cần bổ sung: Phải nêu lý do cụ thể và hướng dẫn cách sửa dễ hiểu cho người dùng phổ thông, tuyệt đối không dùng mã lỗi kỹ thuật như "Lỗi 403".
- Giọng văn: Tiếng Việt rõ ràng, lịch sự, thân thiện, trực diện, không máy móc.

R - Role (Vai trò):
Đóng vai Chuyên viên UX Writer chuyên viết microcopy giao diện sản phẩm số tại Việt Nam.

A - Action (Hành động):
Viết lại 2 đoạn microcopy cho giao diện màn hình Hồ sơ hội viên:
1. Nhãn quyền lợi (mô tả ngắn gọn ưu đãi giảm 20% giá vé cơ bản Thứ Hai - Thứ Sáu, cuối tuần không giảm, phụ thu VIP 15.000đ không giảm).
2. Thông báo từ chối / Cần bổ sung (nêu lý do cụ thể như mất góc thẻ hoặc mờ ảnh/họ tên và hướng dẫn cách chụp/tải lại ảnh hợp lệ).

F - Format (Định dạng & Giới hạn):
Trình bày dạng danh sách đánh số 1 và 2.
- Giới hạn độ dài Nhãn quyền lợi: TỐI ĐA 70 ký tự (tính cả khoảng trắng và dấu câu).
- Giới hạn độ dài Thông báo từ chối: TỐI ĐA 100 ký tự (tính cả khoảng trắng và dấu câu).
- Kèm theo số lượng ký tự thực tế của từng câu trong ngoặc đơn ở cuối mỗi dòng.

T - Tone (Giọng văn):
Thân thiện, rõ ràng, dễ hiểu, hướng dẫn hành động tích cực (không đổ lỗi hay dùng thuật ngữ kỹ thuật).
```

---

### 2.3. Kết quả trả về mẫu & kiểm đếm số ký tự

1. **Nhãn quyền lợi:**
   `Giảm 20% vé cơ bản T2-T6 (cuối tuần không giảm, VIP 15k không giảm).`
   - **Số ký tự:** `69` ký tự *(đạt chuẩn $\le 70$ ký tự)*.

2. **Thông báo từ chối (Cần bổ sung):**
   `Ảnh mất góc hoặc mờ tên. Chụp rõ ảnh, đủ 4 góc (JPG/PNG <5MB) rồi gửi lại.`
   - **Số ký tự:** `78` ký tự *(đạt chuẩn $\le 100$ ký tự)*.

---

## KHU VỰC 3: GHI CHÚ THIẾT KẾ HEURISTIC (YÊU CẦU MỤC 4.6)

### Ghi chú Heuristic #1 — Hiển thị trạng thái hệ thống (Visibility of System Status)
- **Áp dụng trên bản vẽ:** Đặt **nhãn trạng thái kèm ký hiệu** (`[○] Chưa gửi`, `[◷] Chờ duyệt`, `[✓] Đã xác thực`, `[!] Cần bổ sung`) ngay đầu khối xác thực ở cả 4 biến thể, kết hợp dòng thông báo trạng thái rõ ràng và thay đổi trạng thái nút hành động.
- **Lý do:** Giúp hội viên luôn biết chính xác hồ sơ đã được gửi chưa, đang chờ duyệt hay đã hoàn tất, khắc phục tình trạng gửi ảnh xong không biết hệ thống đã nhận hay chưa. Không dựa vào sắc độ xám đơn thuần để đảm bảo khả năng tiếp cận.

### Ghi chú Heuristic #5 — Phòng ngừa lỗi (Error Prevention)
- **Áp dụng trên bản vẽ:** Đặt **dòng quy định định dạng ảnh** (`JPG hoặc PNG, dưới 5MB, thấy rõ ảnh và họ tên, không mất góc thẻ`) ngay cạnh vùng tải ảnh, và **dòng giải thích điều kiện tuổi T18** ngay dưới ô nhập ngày sinh trước khi người dùng thao tác gửi.
- **Lý do:** Ngăn chặn các lỗi phổ biến ngay từ đầu (tải sai định dạng/quá dung lượng/mất góc thẻ, hoặc nhập sai/nhầm lẫn điều kiện tuổi xem phim T18) trước khi hồ sơ được gửi đi.

### Ghi chú Heuristic #9 — Giúp người dùng nhận diện, chẩn đoán và khắc phục lỗi (Help Users Recognize, Diagnose, and Recover from Errors)
- **Áp dụng trên bản vẽ:** Ở trạng thái **Cần bổ sung** (và kịch bản ngày sinh chưa đủ tuổi), thay thế mã lỗi kỹ thuật mơ hồ bằng **thông báo nêu đúng nguyên nhân** (ví dụ: ảnh mất góc, mờ thông tin) và **hướng dẫn hành động cụ thể** (chụp lại rõ ảnh, đủ 4 góc, JPG/PNG `< 5MB`, nhấn **Gửi lại hồ sơ**).
- **Lý do:** Giúp hội viên hiểu ngay vấn đề nằm ở đâu và biết chính xác phải làm gì tiếp theo để tự khắc phục lỗi một cách nhanh chóng.

---

## DANH SÁCH CHẤM ĐIỂM CẦN GHI SỐ ĐO TRÊN FIGJAM / BẢN VẼ
Trước khi xuất link FigJam (`Anyone with the link can view`), hãy kiểm tra đã ghi rõ các số đo sau trên canvas:
- Khung `1440px`, lề `80px`, rãnh `24px`, lưới `12 cột` (cột trái `4` cột, cột phải `8` cột).
- Khoảng cách đệm trong thẻ `24px`, khoảng cách giữa các trường/dòng `16px`, khoảng cách giữa các khối lớn `48px`.
- Chiều cao ô nhập và nút `48px`.
- Cỡ chữ 4 cấp: `32px`, `24px` đậm, `16px`, `12px`.
- Mã màu thang xám: `#595959` (chữ phụ), `#757575` (viền ô nhập/nút), cùng các mảng nền/chữ xám tương ứng.