# Hướng dẫn sử dụng Ứng dụng liên kết

Ứng dụng liên kết là trang web riêng của nhóm, mở thẳng từ bảng làm việc của MoMorph, ví dụ trang xem mockup, trang release note, trang demo hay trang để khách hàng review. Mở từ MoMorph, bạn không phải đăng nhập lại: MoMorph cho ứng dụng biết ai đang mở.

```mermaid
flowchart LR
  AI["Trợ lý AI"] -- "Gửi trang HTML" --> App["Ứng dụng liên kết"]
  App -- "Thẻ có ảnh thu nhỏ" --> Board["Bảng làm việc<br>MoMorph"]
  Board -- "Bấm thẻ để mở,<br>không cần đăng nhập lại" --> App
  App <-- "Bình luận hai chiều" --> Board
```

!!! note "Lưu ý"
    Ảnh minh hoạ lấy từ bản thiết kế nên có thể hơi khác màn hình thật.

## Mục lục

1. [Ứng dụng liên kết là gì](#about)
2. [Ví dụ](#examples)
3. [Ai làm được gì](#roles)
4. [Dành cho mọi thành viên](#members)
5. [Gửi mockup sang ứng dụng](#send)
6. [Dành cho quản trị viên dự án](#admins)
7. [Dành cho đội phát triển ứng dụng](#developers)
8. [Thông báo lỗi và cách xử lý](#messages)
9. [Câu hỏi thường gặp](#faq)

---

## 1. Ứng dụng liên kết là gì {#about}

Ứng dụng liên kết giúp nhóm làm 3 việc:

| | Việc | Bạn thấy gì |
|---|---|---|
| 1 | **Trợ lý AI gửi trang HTML sang ứng dụng** (mockup, release note…) | Trên bảng làm việc xuất hiện một **thẻ** có ảnh thu nhỏ của trang đó |
| 2 | **Bấm thẻ để mở** | Ứng dụng mở ở tab mới, bạn đã đăng nhập sẵn |
| 3 | **Bình luận qua lại** | Bình luận viết trong ứng dụng hiện lên bảng làm việc, và ngược lại |

## 2. Ví dụ {#examples}

### 2.1 Review mockup {#example-mockup}

Nhóm đang làm màn **"Danh sách đơn hàng"**. Dự án có ứng dụng liên kết tên `demo`.

```mermaid
flowchart TD
  A["1. Bạn nhờ trợ lý AI: làm màn danh sách đơn hàng,<br>gửi lên ứng dụng demo, đặt thẻ ở trang Order"]
  A --> B["2. Ứng dụng demo lưu trang HTML thành bản v1"]
  B --> C["3. Trang Order trên bảng làm việc có thêm một thẻ"]
  C --> D["4. QA bấm thẻ, ứng dụng mở ở tab mới"]
  D --> E["5. QA bình luận trong ứng dụng: Nút Lọc bị lệch.<br>Bình luận hiện trên thẻ, kèm dòng qua ứng dụng demo"]
  E --> F["6. Trợ lý AI sửa và gửi lại.<br>Cùng thẻ đó hiện Đã cập nhật lên v2"]
```

Gửi lại không sinh thêm thẻ. Ứng dụng vẫn giữ bản v1.

### 2.2 Release note {#example-release-note}

Cách làm giống ví dụ trên, chỉ khác nội dung là release note.

```mermaid
flowchart TD
  A["1. Trước buổi release, bạn nhờ trợ lý AI tổng hợp thay đổi<br>của sprint 12 thành release note, đặt thẻ ở trang Release"]
  A --> B["2. Trang Release có thẻ Release note sprint 12"]
  B --> C["3. PO và khách hàng bấm thẻ để đọc,<br>góp ý bằng bình luận ngay trong ứng dụng"]
  C --> D["4. Trợ lý AI sửa theo góp ý và gửi lại.<br>Cùng thẻ đó hiện Đã cập nhật lên v2"]
```

Ai mở thẻ cũng thấy bản mới nhất, không phải gửi lại link. Gửi lại **cùng một release note** sẽ tạo bản mới trên thẻ cũ; mỗi lần release nên có **một release note mới** với tên riêng (ví dụ "Release note sprint 12") để có thẻ riêng.

## 3. Ai làm được gì {#roles}

| Vai trò | Làm được |
|---|---|
| **Mọi thành viên** (Quản trị viên, Thành viên, Người xem) | Xem danh sách ứng dụng, mở ứng dụng, bình luận, thu hồi quyền mình đã cấp |
| **Quản trị viên** | Thêm những việc trên: thêm, sửa, xoá, tạm khoá, mở khoá ứng dụng |
| **Người gửi mockup** (nhờ trợ lý AI hoặc tự chạy lệnh) | Gửi mockup sang ứng dụng, đặt thẻ lên trang mình có quyền sửa |
| **Đội phát triển ứng dụng** | Dựng ứng dụng theo yêu cầu kết nối của MoMorph ([mục 7](#developers)) |

## 4. Dành cho mọi thành viên {#members}

### 4.1 Mở ứng dụng {#open-app}

Có hai cách:

- **Từ thẻ trên bảng làm việc**: bấm vào thẻ, hoặc bấm nút **"Mở trong ứng dụng"** ở góc trên bên phải của thẻ.
- **Từ cài đặt dự án**:
    1. Mở **"Cài đặt dự án"**, chọn mục **"Ứng dụng liên kết"** trong nhóm **"Liên kết"**.
    2. Ở dòng của ứng dụng, bấm **"Mở"**.

Màn hình hiện **"Đang chuyển sang ứng dụng…"** trong giây lát, sau đó ứng dụng mở ở tab mới.

### 4.2 Màn xác nhận ở lần mở đầu tiên {#consent}

Ở lần đầu mở một ứng dụng, MoMorph hỏi bạn có đồng ý cho ứng dụng biết một số thông tin không.

![Màn xác nhận ở lần mở đầu tiên](images/v2/linked-apps-consent.vi.png){ width="720" }

- Bấm **"Mở ứng dụng"** để đồng ý và vào ứng dụng.
- Giữ dấu chọn ở ô **"Lần sau mở ứng dụng này không cần xác nhận"** để từ lần sau MoMorph mở thẳng ứng dụng. Bỏ dấu chọn nếu muốn được hỏi mỗi lần mở.

### 4.3 Bình luận {#comments}

- **Trong ứng dụng**: bình luận bạn viết hiện trên thẻ tương ứng ở bảng làm việc, dưới tên bạn, kèm dòng **"qua ứng dụng demo"**.
- **Trên bảng làm việc**: khung nhập bình luận của thẻ có dòng **"Comment trên thẻ này được chia sẻ với demo.example.com"**. Ứng dụng đọc được các bình luận này.
- Bình luận do trợ lý AI viết có nhãn **AI** ở vị trí ảnh đại diện.

### 4.4 Trạng thái của thẻ {#card-status}

| Thẻ hiện | Ý nghĩa | Cách xử lý |
|---|---|---|
| Ảnh thu nhỏ bình thường | Mọi thứ ổn | Bấm để mở |
| **"Đã cập nhật lên v3"** | Mockup này đã được gửi 3 lần, thẻ luôn mở bản mới nhất | Bấm để xem bản mới |
| **"Không tải được ảnh thu nhỏ"** | Ứng dụng không trả được ảnh, hoặc đã bị xoá | Thử nút **"Mở trong ứng dụng"**; vẫn không mở được, hãy báo quản trị viên |
| **"Ứng dụng này đang tạm dừng"** | Quản trị viên đang tạm khoá ứng dụng | Chờ mở khoá |
| **"Không thể mở ứng dụng này"** | Bạn không phải thành viên của dự án chứa ứng dụng | Nhờ quản trị viên thêm bạn vào dự án |

![Bốn trạng thái của thẻ: bình thường, đã cập nhật, không tải được ảnh thu nhỏ, không có quyền](images/v2/linked-apps-card-states.vi.png){ width="720" }

### 4.5 Thu hồi quyền đã cấp {#revoke}

Để ứng dụng thôi nhận thông tin của bạn:

1. Mở mục **"Ứng dụng liên kết"** trong **"Cài đặt dự án"**.
2. Bấm **"⋯"** ở cuối dòng của ứng dụng, chọn **"Thu hồi quyền truy cập"**.

Ứng dụng mất quyền ngay. Ở lần mở sau, MoMorph hỏi lại từ đầu.

## 5. Gửi mockup sang ứng dụng {#send}

Điều kiện: ứng dụng có trạng thái **"Đã kết nối"** và hiện dòng **"Gửi HTML đến ứng dụng qua API"**.

=== "Nhờ Claude Code"

    Cần kết nối Claude Code với dự án trước ([bước 1.6 của Hướng dẫn sử dụng MoMorph V2](v2-user-guide.md#connect-ai)). Sau đó nhờ Claude, ví dụ:

    > "Gửi artifact này lên MoMorph, ứng dụng `demo`, đặt thẻ ở trang `Order`"

    Claude dùng kỹ năng `mm-send-artifact` rồi báo lại: bản thứ mấy, đường link, thẻ được đặt mới hay dùng lại thẻ cũ.

=== "Tự chạy lệnh"

    Chạy trong thư mục đã chạy `npx -y @momorph/cli connect`:

    ```bash
    npx -y @momorph/cli app send ./order-list.html --project <ID dự án> --app demo --page "Order"
    ```

Những điểm cần nhớ:

- Gửi lại **cùng một mockup** sẽ tạo bản mới (v2, v3…) trên thẻ cũ, không sinh thẻ trùng. Ứng dụng vẫn giữ các bản cũ.
- Bỏ `--page` để chỉ gửi sang ứng dụng mà không đặt thẻ.
- Chỉ đặt thẻ được lên trang **bạn có quyền sửa** và **không bị giới hạn người xem**.
- Mỗi file tối đa khoảng **2 MB**.

## 6. Dành cho quản trị viên dự án {#admins}

### 6.1 Thêm ứng dụng {#add-app}

```mermaid
flowchart LR
  A["1. Nhận thông tin<br>từ đội phát triển"] --> B["2. Điền form,<br>cấp ID ứng dụng"] --> C["3. Gửi ID cho<br>đội phát triển"] --> D["4. Xác minh và thêm"] --> E["5. Mở thử"]
```

1. Xin **đội phát triển ứng dụng** 4 thông tin: URL của ứng dụng, URL bắt đầu đăng nhập, URL chuyển hướng và **khoá công khai** (một đoạn JSON).
2. Mở mục **"Ứng dụng liên kết"** trong **"Cài đặt dự án"**, bấm **"Thêm ứng dụng"**, điền form rồi bấm **"Cấp ID ứng dụng"**.

    | Mục | Nội dung | Ví dụ |
    |---|---|---|
    | **"Mã định danh"** | Tên ngắn gồm chữ thường, số, dấu gạch ngang. **Không đổi được về sau.** | `demo` |
    | **"URL của ứng dụng"** | Chỉ gồm `https://` và tên miền, khác tên miền của MoMorph | `https://demo.example.com` |
    | **"URL bắt đầu đăng nhập"** | Do đội phát triển cung cấp, cùng tên miền ở trên | `https://demo.example.com/momorph/login` |
    | **"URL chuyển hướng"** | Do đội phát triển cung cấp, cùng tên miền ở trên | `https://demo.example.com/momorph/callback` |
    | **"Khoá công khai (JWK)"** | Đoạn JSON đội phát triển gửi. **Không dán khoá bí mật.** | `{"kty":"EC","crv":"P-256","kid":"key-1",…}` |
    | **"Mục ứng dụng nhận"** (tuỳ chọn) | Chọn **"Cho phép gửi HTML đến ứng dụng qua API"** để trợ lý AI gửi được mockup | |

    ![Form thêm ứng dụng](images/v2/linked-apps-add-form.vi.png){ width="720" }

3. Màn hình hiện **"ID ứng dụng"** và **"ID dự án"**. Gửi cả hai cho đội phát triển để họ thêm vào cấu hình của ứng dụng.

    ![Màn hình đã cấp ID ứng dụng](images/v2/linked-apps-app-id-issued.vi.png){ width="720" }

    !!! warning "Lưu ý"
        Giữ màn hình này mở. Đóng hoặc chuyển sang màn khác sẽ huỷ lần đăng ký, và ID đó không dùng được nữa. ID cũng hết hạn sau **24 giờ**.

4. Khi đội phát triển báo đã xong, bấm **"Xác minh và thêm"**.
    - Thành công: ứng dụng vào danh sách với trạng thái **"Đã kết nối"**.
    - Thất bại: màn hình hiện các lý do thường gặp. Chụp màn hình gửi đội phát triển, chờ họ sửa rồi bấm xác minh lại. ID vẫn giữ nguyên.
5. Bấm **"Mở"** ở dòng của ứng dụng, kiểm tra xem bạn vào được ứng dụng với đúng tên của mình.

### 6.2 Trạng thái của ứng dụng {#statuses}

| Trạng thái | Ý nghĩa | Cách xử lý |
|---|---|---|
| **"Đã kết nối"** | Dùng được bình thường | — |
| **"Chưa kết nối"** | Cấu hình phía ứng dụng chưa đúng, hoặc MoMorph đã lâu không kiểm tra được ứng dụng | Nhờ đội phát triển kiểm tra, rồi xác minh lại |
| **"Đang tạm khoá"** | Quản trị viên đã tạm khoá ứng dụng | Bấm **"Mở khoá"** khi muốn dùng lại |
| **"Giới hạn IP"** | Dự án đang bật giới hạn IP nên không dùng được ứng dụng | Xem cài đặt giới hạn IP của dự án |

![Danh sách ứng dụng với đủ các trạng thái](images/v2/linked-apps-list-statuses.vi.png){ width="720" }

!!! note "Lưu ý"
    MoMorph tự kiểm tra ứng dụng **mỗi giờ**. Khi ứng dụng lỗi kéo dài, trạng thái chuyển sang **"Chưa kết nối"** và không tự trở lại. Cần xác minh lại.

### 6.3 Sửa, tạm khoá, xoá {#manage}

Ở dòng của ứng dụng, bấm **"⋯"** (menu **"Thao tác"**):

| Thao tác | Dùng khi | Kết quả |
|---|---|---|
| **"Sửa"** | Đổi URL, thêm hoặc thay khoá | Đổi **"URL của ứng dụng"** sẽ cấp **ID mới**, cần làm lại bước 3 và 4 của [mục 6.1](#add-app). Trong lúc chờ, ứng dụng vẫn chạy với cấu hình cũ. |
| **"Tạm khoá"** | Ứng dụng gặp sự cố, nghi lộ khoá, cần dừng gấp | Không ai mở được, trợ lý AI không gửi được. **Cấu hình, sự đồng ý của thành viên và thẻ trên bảng làm việc được giữ nguyên.** |
| **"Mở khoá"** | Sự cố đã xử lý xong | Dùng lại như cũ; thành viên chỉ cần mở lại ứng dụng |
| **"Xoá"** | Không dùng ứng dụng nữa | **Không hoàn tác được.** Thẻ trên bảng làm việc không mở được nữa, mã định danh đó không dùng lại được. |

!!! note "Nên chọn tạm khoá"
    Khi còn phân vân giữa tạm khoá và xoá, hãy chọn **tạm khoá**: an toàn và khôi phục được.

**Thay khoá theo yêu cầu của đội phát triển:**

1. Bấm **"Sửa"**, chọn **"Thêm khoá công khai"** (tối đa 2 khoá), rồi lưu.
2. Chờ đội phát triển chuyển sang khoá mới.
3. Bấm **"Sửa"** lần nữa và xoá khoá cũ.

## 7. Dành cho đội phát triển ứng dụng {#developers}

Để kết nối với MoMorph, ứng dụng cần đáp ứng các yêu cầu sau:

1. **Chạy trên tên miền riêng**, khác tên miền của MoMorph, dùng `https`.
2. **Tạo cặp khoá EC P-256.** Khoá bí mật chỉ nằm trên server; gửi khoá công khai (JWK có `kid`) cho quản trị viên dự án.
3. **Chuẩn bị các đường dẫn sau:**

    | Đường dẫn | Mục đích |
    |---|---|
    | `/__momorph/verify` | MoMorph gọi để xác minh ứng dụng giữ đúng khoá |
    | URL bắt đầu đăng nhập | MoMorph đưa người dùng tới đây để bắt đầu mở ứng dụng |
    | URL chuyển hướng | MoMorph trả mã đăng nhập về đây; server của ứng dụng đổi mã lấy thông tin người dùng |
    | `/__momorph/items` | Nhận mockup do trợ lý AI gửi (khi ứng dụng nhận HTML) |
    | `/__momorph/thumbnail` | Trả ảnh thu nhỏ cho thẻ trên bảng làm việc |

4. **Đăng nhập theo chuẩn OAuth 2.0** (authorization code + PKCE + DPoP). Có thể dùng thư viện có sẵn như `openid-client`.
5. **Thêm ID ứng dụng và ID dự án** do quản trị viên gửi vào cấu hình, rồi báo quản trị viên bấm xác minh.

Yêu cầu bảo mật bắt buộc và đặc tả kết nối chi tiết: liên hệ nhóm MoMorph.

## 8. Thông báo lỗi và cách xử lý {#messages}

| Thông báo | Nguyên nhân | Cách xử lý |
|---|---|---|
| **"Bạn không phải thành viên của dự án này"** | Bạn chưa được thêm vào dự án | Nhờ quản trị viên thêm bạn |
| **"Không tìm thấy ứng dụng"** | Link cũ, hoặc ứng dụng đã bị xoá | Xem lại danh sách ở mục **"Ứng dụng liên kết"** |
| **"Chưa cấu hình xong nên không mở được"** | Cấu hình phía ứng dụng có vấn đề | Báo quản trị viên để liên hệ đội phát triển |
| **"Ứng dụng này đang bị tạm khoá nên không mở được"** | Ứng dụng đang tạm khoá | Chờ, hoặc hỏi quản trị viên |
| **"Mở quá nhiều lần trong thời gian ngắn"** | Bấm mở liên tục | Đợi một lúc rồi bấm **"Mở lại"** |
| **"Dự án này đang bật giới hạn IP…"** | Dự án bật giới hạn IP | Hỏi quản trị viên |
| **"Không đăng ký được URL cùng tên miền với MoMorph"** (trên form) | URL của ứng dụng dùng chung tên miền với MoMorph | Dùng tên miền khác |
| **"Có chứa khoá bí mật (d)…"** (trên form) | Dán nhầm khoá bí mật | **Không lưu.** Báo đội phát triển rằng khoá có thể đã lộ và xin khoá công khai mới |
| **"Kiểm tra ID ứng dụng thất bại"** | Ứng dụng chưa thêm ID, hoặc `/__momorph/verify` chưa đúng | Chụp màn hình lỗi gửi đội phát triển, sửa xong bấm xác minh lại |
| **"Mỗi dự án chỉ thêm được tối đa 10 ứng dụng liên kết"** | Đã đủ 10 ứng dụng | Xoá ứng dụng không còn dùng |

## 9. Câu hỏi thường gặp {#faq}

**Ứng dụng có đọc được mật khẩu hay dự án khác của tôi không?**

Không. Ứng dụng chỉ biết tên, email, vai trò của bạn trong dự án này, và bình luận trên thẻ của chính ứng dụng đó.

**Gửi lại một mockup có sinh thêm thẻ không?**

Không. Thẻ cũ được dùng lại và hiện số bản mới nhất.

**Ứng dụng có mất quyền khi tôi đăng xuất khỏi MoMorph không?**

Không mất ngay. Phiên đăng nhập trong ứng dụng tự hết hạn sau tối đa 1 giờ. Để chặn ngay, dùng **"Thu hồi quyền truy cập"**.

**Chuyện gì xảy ra khi tôi bị gỡ khỏi dự án?**

Bạn không mở được ứng dụng từ MoMorph nữa, và ứng dụng cũng không lấy được dữ liệu MoMorph thay bạn nữa.

**Có nhúng ứng dụng vào bảng làm việc được không?**

Không. Ứng dụng luôn mở ở tab mới.
