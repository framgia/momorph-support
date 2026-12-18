# Hướng dẫn sử dụng Ứng dụng liên kết

> Tên trên màn hình: **Ứng dụng liên kết**. Tài liệu này gọi tắt là **app**.
> Ảnh minh hoạ là thiết kế giao diện tiếng Nhật và có thể khác giao diện thật đôi chút. Tên nút tiếng Việt ghi ở chú thích dưới mỗi ảnh.

## 1. Ứng dụng liên kết là gì? {#about}

**Ứng dụng liên kết là một trang web riêng của team, mở thẳng từ board MoMorph**, ví dụ trang xem mockup, trang release note, trang demo hay trang để khách review.

Bình thường, sang một trang web khác thì bạn phải đăng nhập lại. Mở từ MoMorph thì **không cần**: MoMorph báo cho app biết bạn là ai, bạn vào thẳng.

App giúp team làm 3 việc:

| | Việc | Bạn thấy gì |
|---|---|---|
| 1 | **AI gửi trang HTML sang app** (mockup, release note…) | Trên board xuất hiện một **thẻ** có ảnh thu nhỏ của trang đó |
| 2 | **Bấm thẻ để mở** | App mở ở tab mới, bạn đã đăng nhập sẵn |
| 3 | **Comment qua lại** | Comment viết trong app hiện lên board, và ngược lại |

## 2. Một ví dụ cụ thể {#examples}

> Team đang làm màn **"Danh sách đơn hàng"**. Dự án có app liên kết tên `demo`.

```
 ① Bạn nhờ AI:  "Làm màn danh sách đơn hàng rồi gửi lên app demo, đặt thẻ ở page Order"
        │
        ▼
 ② AI gửi file HTML ──▶ app "demo" lưu lại thành bản v1
        │
        ▼
 ③ Trên page "Order" của board xuất hiện một thẻ:
        ┌──────────────────────────────┐
        │  [ảnh thu nhỏ màn đơn hàng]  ↗ │  ← nút "Mở trong ứng dụng"
        │                              │
        │  🔗 demo.example.com          │
        └──────────────────────────────┘
        │
        ▼
 ④ QA bấm thẻ ──▶ app mở ở tab mới, không phải đăng nhập
        │
        ▼
 ⑤ Chị Linh comment trong app: "Nút Lọc bị lệch"
    ──▶ comment hiện trên thẻ ở board, kèm dòng "qua ứng dụng demo"
        │
        ▼
 ⑥ AI sửa và gửi lại ──▶ CÙNG thẻ đó, hiện badge "Đã cập nhật lên v2"
    (không sinh thêm thẻ mới; bản v1 vẫn được app giữ)
```

**Ví dụ 2: release note.** Cách làm giống hệt, chỉ khác nội dung là release note thay vì mockup.

```
 ① Trước buổi release, bạn nhờ AI:
    "Tổng hợp thay đổi của sprint 12 thành release note, gửi lên app demo, đặt thẻ ở page Release"
        │
        ▼
 ② App "demo" lưu release note thành bản v1 ──▶ page "Release" có thẻ "Release note sprint 12"
        │
        ▼
 ③ PO và khách bấm thẻ để đọc, comment góp ý ngay trong app:
    "Mục 3 nên ghi rõ ảnh hưởng tới người dùng cũ"
        │
        ▼
 ④ AI sửa theo góp ý và gửi lại ──▶ cùng thẻ đó hiện "Đã cập nhật lên v2"
    Ai mở thẻ cũng luôn thấy bản mới nhất, không phải gửi lại link
```

Mẹo: đặt tên rõ cho từng release (ví dụ "Release note sprint 12"). Gửi lại **cùng một release note** thì thành bản mới; release sau là **một release note mới**, sẽ có thẻ riêng.

## 3. Ai làm được gì {#roles}

| Bạn là | Bạn làm được |
|---|---|
| **Mọi thành viên** (`project_admin`, `member`, `viewer`) | Xem danh sách app, mở app, comment, thu hồi quyền mình đã cấp |
| **Quản trị viên dự án** (`project_admin`) | Như trên, cộng thêm: thêm, sửa, xoá, tạm khoá, mở khoá app |
| **Người nhờ AI** (hoặc tự dùng CLI) gửi mockup | Gửi mockup sang app, đặt thẻ lên page mình có quyền sửa |
| **Đội phát triển app** | Dựng app theo yêu cầu kết nối của MoMorph (mục 7) |

## 4. Dành cho mọi thành viên {#members}

### 4.1 Mở app {#open-app}

**Cách 1: từ thẻ trên board.** Bấm vào thẻ, hoặc bấm nút ↗ **"Mở trong ứng dụng"** ở góc phải trên của thẻ.

**Cách 2: từ cài đặt dự án.**
1. Mở **Cài đặt dự án** → nhóm **Liên kết** → tab **Ứng dụng liên kết**.
2. Ở dòng của app, bấm **Mở**.

Màn hình hiện **"Đang chuyển sang ứng dụng…"** một chút, rồi app mở ở tab mới.

### 4.2 Lần đầu mở: màn xác nhận {#consent}

Lần đầu mở một app, MoMorph hỏi bạn có đồng ý cho app biết một số thông tin không:

![Màn xác nhận khi mở app lần đầu](images/v2/linked-apps-consent.vi.png){ width="720" }
*Màn xác nhận lần đầu: danh sách quyền app được và không được làm, ô **"Lần sau mở ứng dụng này không cần xác nhận"**, nút **Mở ứng dụng**.*

- Bấm **Mở ứng dụng** để đồng ý và vào app.
- Giữ ô **"Lần sau mở ứng dụng này không cần xác nhận"** thì từ lần sau MoMorph mở thẳng app, không hỏi lại. Bỏ chọn thì lần nào mở cũng hỏi.

### 4.3 Comment {#comments}

- **Trong app:** comment bạn viết hiện lên thẻ tương ứng trên board, dưới tên bạn, kèm dòng **"qua ứng dụng demo"**.
- **Trên board:** khung nhập comment của thẻ có dòng nhắc **"Comment trên thẻ này được chia sẻ với demo.example.com"**. App đọc được các comment này.
- Comment do AI viết có nhãn **AI** ở chỗ avatar.

### 4.4 Thẻ trên board đang ở trạng thái nào? {#card-status}

| Thẻ hiện | Nghĩa là | Bạn làm gì |
|---|---|---|
| Ảnh thu nhỏ bình thường | Mọi thứ ổn | Bấm để mở |
| Badge **"Đã cập nhật lên v3"** | Mockup này đã được gửi 3 lần, thẻ luôn mở bản mới nhất | Bấm để xem bản mới |
| **"Không tải được ảnh thu nhỏ"** (nền xám) | App không trả được ảnh, hoặc app đã bị xoá | Thử nút ↗ ở góc phải trên; không mở được thì báo quản trị viên |
| **"Ứng dụng này đang tạm dừng"** | Quản trị viên đang tạm khoá app | Chờ mở khoá |
| **"Không thể mở ứng dụng này"** | Bạn không phải thành viên của dự án chứa app này | Nhờ quản trị viên thêm bạn vào dự án |

![Các trạng thái của thẻ](images/v2/linked-apps-card-states.vi.png){ width="720" }
*① Bình thường · ② AI vừa gửi bản sửa, cùng thẻ hiện badge **v3** · ③ Không tải được ảnh thu nhỏ · ④ Người xem không phải thành viên.*

### 4.5 Thu hồi quyền đã cấp {#revoke}

Muốn app thôi biết thông tin của bạn thì vào tab **Ứng dụng liên kết** → bấm **⋯** ở cuối dòng của app → **Thu hồi quyền truy cập**.

App mất quyền ngay. Lần sau bạn mở, MoMorph hỏi lại từ đầu.

## 5. Gửi mockup sang app (nhờ AI) {#send}

Điều kiện: app có trạng thái **Đã kết nối** và hiện dòng **"Gửi HTML đến ứng dụng qua API"**.

**Cách dễ nhất: nói với Claude Code**, khi MoMorph đã được nối với dự án (`momorph connect`):

> "Gửi artifact này lên MoMorph, app `demo`, đặt thẻ ở page `Order`"

Claude dùng skill `mm-send-artifact` và báo lại: đây là bản thứ mấy, đường link, thẻ được đặt mới hay dùng lại thẻ cũ.

**Hoặc tự chạy lệnh:**

```bash
momorph app send ./order-list.html --project <ID dự án> --app demo --page "Order"
```

Những điều nên nhớ:

- **Gửi lại cùng một mockup thì thành bản mới** (v2, v3…), không sinh thẻ trùng. App vẫn giữ các bản cũ.
- Không ghi `--page` thì chỉ gửi sang app, không đặt thẻ.
- Chỉ đặt thẻ được lên page **bạn có quyền sửa** và **không phải page bị hạn chế quyền xem** (page chỉ một số người được xem).
- File tối đa khoảng **2 MB**.

## 6. Dành cho quản trị viên dự án {#admins}

### 6.1 Thêm một app {#add-app}

Trước khi bắt đầu, hãy xin **đội phát triển app** 4 thứ: URL của app, URL bắt đầu đăng nhập, URL chuyển hướng, và **khoá công khai** (một đoạn JSON).

**Bước 1. Mở form**
Cài đặt dự án → **Liên kết** → **Ứng dụng liên kết** → **Thêm ứng dụng**.

**Bước 2. Điền form**

| Ô | Điền gì | Ví dụ |
|---|---|---|
| **Mã định danh** | Tên ngắn, chữ thường, số, dấu gạch ngang. **Không đổi được về sau.** | `demo` |
| **URL của ứng dụng** | Chỉ `https://` + tên miền, khác tên miền của MoMorph | `https://demo.example.com` |
| **URL bắt đầu đăng nhập** | Do đội app cung cấp, cùng tên miền ở trên | `https://demo.example.com/momorph/login` |
| **URL chuyển hướng** | Do đội app cung cấp, cùng tên miền ở trên | `https://demo.example.com/momorph/callback` |
| **Khoá công khai (JWK)** | Dán đoạn JSON đội app gửi. **Tuyệt đối không dán khoá bí mật.** | `{"kty":"EC","crv":"P-256","kid":"key-1",…}` |
| **Mục ứng dụng nhận** *(tuỳ chọn)* | Chọn **"Cho phép gửi HTML đến ứng dụng qua API"** nếu muốn AI gửi mockup sang | |

![Form thêm ứng dụng](images/v2/linked-apps-add-form.vi.png){ width="720" }
*Form thêm ứng dụng, gồm ba nhóm **Thông tin cơ bản**, **Đăng nhập**, **Khoá công khai** và ô **Mục ứng dụng nhận**. Nút **Cấp ID ứng dụng** ở góc dưới bên phải.*

Bấm **Cấp ID ứng dụng**.

**Bước 3. Gửi ID cho đội app và chờ họ cấu hình**

Màn hình hiện **ID ứng dụng** và **ID dự án**. Gửi cả hai cho đội phát triển app để họ thêm vào cấu hình của app.

![Màn đã cấp ID ứng dụng](images/v2/linked-apps-app-id-issued.vi.png){ width="720" }
*Màn **Đã cấp ID ứng dụng**: các bước đội app cần làm, **ID ứng dụng**, **ID dự án** và nút **Xác minh và thêm**.*

> ⚠️ **Đừng đóng màn hình này.** Đóng hoặc chuyển sang màn khác thì lần đăng ký bị huỷ và ID đó không dùng được nữa. ID cũng hết hạn sau **24 giờ**.

**Bước 4. Xác minh**

Khi đội app báo đã xong, bấm **Xác minh và thêm**.

- Thành công: app vào danh sách với trạng thái **Đã kết nối**. Xong.
- Thất bại: màn hình hiện 3 lý do hay gặp. Chụp màn hình đó gửi đội app, chờ họ sửa, rồi bấm xác minh lại (vẫn dùng cùng ID).

**Bước 5. Thử**

Bấm **Mở** ở dòng của app, xem có vào được app với đúng tên của bạn không.

### 6.2 Ý nghĩa các trạng thái {#statuses}

| Trạng thái | Nghĩa là | Làm gì |
|---|---|---|
| 🟢 **Đã kết nối** | Dùng được bình thường | — |
| ⚪ **Chưa kết nối** | Cấu hình phía app chưa đúng, hoặc đã lâu MoMorph không kiểm tra được app | Nhờ đội app kiểm tra, rồi xác minh lại |
| 🟠 **Đang tạm khoá** | Bạn (hoặc quản trị viên khác) đã tạm khoá | Bấm **Mở khoá** khi muốn dùng lại |
| 🔴 **Giới hạn IP** | Dự án đang bật giới hạn IP nên không dùng được app | Xem cài đặt giới hạn IP của dự án |

![Danh sách app với đủ các trạng thái](images/v2/linked-apps-list-statuses.vi.png){ width="720" }
*Từ trên xuống: **Đã kết nối** (có nút Mở) · **Giới hạn IP** (nút Mở bị tắt) · **Đang tạm khoá** · **Chưa kết nối**.*

> MoMorph tự kiểm tra app **mỗi giờ**. Nếu app lỗi kéo dài, trạng thái chuyển sang **Chưa kết nối** và không tự trở lại: cần xác minh lại.

### 6.3 Sửa, tạm khoá, xoá {#manage}

Ở dòng của app, bấm **⋯** (menu **Thao tác**):

| Việc | Khi nào dùng | Kết quả |
|---|---|---|
| **Sửa** | Đổi URL, thêm hoặc thay khoá | Đổi **URL của ứng dụng** thì app được cấp **ID mới**, phải lặp lại bước 3–4 ở mục 6.1. Trong lúc chờ, app vẫn chạy với cấu hình cũ. |
| **Tạm khoá** | App có sự cố, nghi bị lộ khoá, cần dừng gấp | Không ai mở được, AI không gửi được. **Cấu hình, sự đồng ý và thẻ trên board được giữ nguyên.** |
| **Mở khoá** | Hết sự cố | Dùng lại như cũ; thành viên chỉ cần mở lại app |
| **Xoá** | Không dùng app nữa | **Không hoàn tác được.** Thẻ trên board không mở được nữa, và mã định danh đó không dùng lại được. |

> 💡 Phân vân giữa tạm khoá và xoá thì chọn **tạm khoá**: an toàn và quay lại được.

**Thay khoá (khi đội app yêu cầu):** **Sửa** → **Thêm khoá công khai** (tối đa 2) → **Lưu** → chờ đội app chuyển sang khoá mới → **Sửa** lại, xoá khoá cũ.

## 7. Dành cho đội phát triển app {#developers}

App cần đáp ứng một số yêu cầu để nối với MoMorph. Tóm tắt:

1. **Chạy trên tên miền riêng**, khác hẳn tên miền của MoMorph, dùng `https`.
2. **Tạo cặp khoá EC P-256.** Khoá bí mật chỉ nằm trên server; đưa khoá công khai (JWK có `kid`) cho quản trị viên dự án.
3. **Làm sẵn các đường dẫn sau:**

   | Đường dẫn | Để làm gì |
   |---|---|
   | `/__momorph/verify` | MoMorph gọi để xác minh app giữ đúng khoá |
   | URL bắt đầu đăng nhập | MoMorph đưa người dùng tới đây để bắt đầu mở app |
   | URL chuyển hướng | MoMorph trả mã đăng nhập về đây; server app đổi mã lấy thông tin người dùng |
   | `/__momorph/items` | Nhận mockup AI gửi (nếu app nhận HTML) |
   | `/__momorph/thumbnail` | Trả ảnh thu nhỏ cho thẻ trên board |

4. **Đăng nhập theo chuẩn OAuth 2.0** (authorization code + PKCE + DPoP). Dùng được thư viện có sẵn như `openid-client`.
5. **Thêm ID ứng dụng và ID dự án** mà quản trị viên gửi vào cấu hình, rồi báo quản trị viên bấm xác minh.

Yêu cầu bảo mật bắt buộc và đặc tả kết nối chi tiết: liên hệ nhóm MoMorph.

## 8. Gặp thông báo này thì làm gì? {#messages}

| Thông báo | Nguyên nhân | Cách xử lý |
|---|---|---|
| **Bạn không phải thành viên của dự án này** | Bạn chưa được thêm vào dự án | Nhờ quản trị viên thêm bạn |
| **Không tìm thấy ứng dụng** | Link cũ, hoặc app đã bị xoá | Xem lại danh sách ở tab Ứng dụng liên kết |
| **Chưa cấu hình xong nên không mở được** | Cấu hình phía app có vấn đề | Báo quản trị viên; quản trị viên liên hệ đội app |
| **Ứng dụng này đang bị tạm khoá nên không mở được** | App đang tạm khoá | Chờ, hoặc hỏi quản trị viên |
| **Mở quá nhiều lần trong thời gian ngắn** | Bấm mở liên tục | Đợi một lúc rồi bấm **Mở lại** |
| **Dự án này đang bật giới hạn IP…** | Dự án bật giới hạn IP | Hỏi quản trị viên |
| Form báo **"Không đăng ký được URL cùng tên miền với MoMorph"** | URL của app dùng chung tên miền với MoMorph | Dùng tên miền khác |
| Form báo **"Có chứa khoá bí mật (d)…"** | Dán nhầm khoá bí mật | **Không lưu.** Báo đội app rằng khoá có thể đã lộ, xin khoá công khai mới |
| **Kiểm tra ID ứng dụng thất bại** | App chưa thêm ID, hoặc `/__momorph/verify` chưa đúng | Chụp màn hình lỗi gửi đội app, sửa xong bấm xác minh lại |
| **Mỗi dự án chỉ thêm được tối đa 10 ứng dụng liên kết** | Đã đủ 10 app | Xoá app không dùng nữa |

## 9. Câu hỏi thường gặp {#faq}

**App có đọc được mật khẩu hay dự án khác của tôi không?**
Không. App chỉ biết tên, email, vai trò của bạn trong dự án này, và comment trên thẻ của chính app.

**Gửi lại một mockup thì có sinh thêm thẻ không?**
Không. Thẻ cũ được dùng lại và hiện badge số bản mới nhất.

**Đăng xuất khỏi MoMorph thì app có mất quyền không?**
Không mất ngay: phiên đăng nhập trong app tự hết hạn sau tối đa 1 giờ. Muốn chặn ngay thì dùng **Thu hồi quyền truy cập**.

**Tôi bị gỡ khỏi dự án thì sao?**
Bạn không mở được app từ MoMorph nữa, và app cũng không lấy được dữ liệu MoMorph thay bạn nữa.

**Có nhúng app vào ngay trong board được không?**
Không. App luôn mở ở tab mới.
