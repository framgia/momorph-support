# Hướng dẫn sử dụng MoMorph V2

MoMorph V2 là công cụ giúp các thành viên dự án cùng quản lý và rà soát đặc tả, ý tưởng ở một nơi. MoMorph Web, MoMorph Figma Plugin và trợ lý AI dùng chung dữ liệu của dự án. Nội dung viết ở một nơi sẽ hiện ngay ở các nơi khác.

```mermaid
flowchart LR
  Web["MoMorph Web<br>app.momorph.ai"] <--> Data[("Dữ liệu dự án<br>màn hình, đặc tả, bảng làm việc")]
  Plugin["MoMorph Figma Plugin<br>MoMorph"] <--> Data
  AI["Trợ lý AI<br>Claude Desktop, Claude Code"] <-- "MoMorph MCP" --> Data
```

## Mục lục

1. [Cài đặt ban đầu](#setup)
2. [Dùng MCP và Web Canvas](#mcp-canvas)
3. [Màn hình và đặc tả màn hình trên Figma Plugin](#plugin)
4. [Màn hình và đặc tả màn hình trên Web](#web-screens)
5. [Ứng dụng liên kết](#linked-apps)
6. [Đường dẫn](#links)

---

## 1. Cài đặt ban đầu {#setup}

```mermaid
flowchart LR
  A["1.1 Đăng nhập Web"] --> B["1.2 Tạo dự án"] --> C["1.3 Mời thành viên"]
  C --> D["1.5 Tạo API key"] --> E["1.6 Kết nối trợ lý AI"]
  C --> F["1.7 Đăng nhập Figma Plugin"]
  C --> G["1.8 Giới hạn IP"]
```

Bước 1.1 đến 1.3 là bắt buộc. Bước 1.4 đến 1.8 chỉ làm khi cần.

### 1.1 Đăng nhập Web {#login-web}

1. Mở [app.momorph.ai](https://app.momorph.ai).
2. Bấm **"Đăng nhập bằng Google"** hoặc **"Đăng nhập bằng GitHub"**.

![Màn hình đăng nhập có nút Google và GitHub](images/v2/web-login.png){ width="720" }

3. Ở lần đăng nhập đầu tiên, màn hình hướng dẫn sử dụng gồm 5 bước sẽ hiện ra. Muốn xem lại, bấm nút **"?"** (**"Xem hướng dẫn sử dụng"**).

![Hướng dẫn sử dụng hiện ra ở lần đăng nhập đầu tiên](images/v2/web-onboarding-guide.png){ width="720" }

### 1.2 Tạo dự án {#create-project}

Dự án là đơn vị dùng để quản lý chung màn hình, đặc tả và bảng làm việc.

1. Ở **"Danh sách project"**, bấm **"＋ Tạo project mới"**.
2. Nhập tên dự án, bấm **"Tạo"**.
3. Dự án mới hiện ra dưới dạng thẻ trong danh sách. Bấm vào thẻ để mở dự án.

![Hộp thoại nhập tên dự án](images/v2/web-create-project-dialog.png){ width="720" }

!!! note "Điều kiện"
    Chỉ tài khoản email `@sun-asterisk.com` mới tạo được dự án. Người dùng khác chỉ truy cập được dự án mình được mời.

### 1.3 Mời thành viên {#invite-members}

Mở dự án, bấm biểu tượng bánh răng ở góc trên bên phải để mở **"Cài đặt dự án"**.

1. Mở mục **"Quản lý thành viên"**.
2. Nhập địa chỉ email, chọn **"Vai trò"**, rồi bấm **"Mời"**.

    | Vai trò | Quyền |
    |---|---|
    | Quản trị viên | Quản lý dự án và thành viên |
    | Thành viên | Xem và sửa nội dung |
    | Người xem | Chỉ xem |

3. Người được mời có trạng thái **"(Chờ duyệt)"** cho đến khi đăng nhập lần đầu.

![Màn hình quản lý thành viên sau khi mời](images/v2/web-settings-members.png){ width="720" }

### 1.4 Liên kết file Figma (tuỳ chọn) {#link-figma}

Liên kết này giúp MoMorph nhận dữ liệu màn hình từ file Figma.

1. Ở mục **"Figma"** trong **"Cài đặt dự án"**, bấm **"＋ Thêm"**.
2. Nhập **"Tên"** và **"URL Figma file"**, rồi bấm **"Thêm"**.

Mỗi dự án liên kết tối đa **3 file**.

![Hộp thoại nhập đường dẫn file Figma](images/v2/web-settings-figma-url.png){ width="720" }

### 1.5 Tạo API key {#api-key}

API key cho phép trợ lý AI đọc và ghi dữ liệu trên bảng làm việc và đặc tả của dự án.

1. Mở mục **"API Key"** trong **"Cài đặt dự án"**, bấm **"＋ Phát hành"**.
2. Nhập **"Tên key"**, chọn **"Hạn sử dụng"** và **"Quyền"**:
    - **"Chỉ đọc"**: trợ lý AI chỉ đọc dữ liệu.
    - **"Đọc và chỉnh sửa"**: trợ lý AI đọc và ghi dữ liệu. Chọn quyền này khi cần trợ lý AI ghi kết quả lên bảng làm việc.
3. Bấm **"Phát hành"** rồi sao chép key ngay. Key chỉ hiện **một lần**.

![Hộp thoại nhập tên key, hạn sử dụng và quyền](images/v2/web-settings-api-key-dialog.png){ width="720" }

!!! warning "Lưu ý"
    Bảo quản API key như mật khẩu. Không dán key vào tin nhắn, phiếu công việc hoặc kho mã nguồn.

### 1.6 Kết nối trợ lý AI qua MCP (tuỳ chọn) {#connect-ai}

```mermaid
flowchart LR
  K["API key quyền<br>Đọc và chỉnh sửa (bước 1.5)"] --> Q{"Dùng công cụ nào?"}
  Q -- "Claude Desktop" --> D["Dán đoạn cấu hình<br>rồi khởi động lại"]
  Q -- "Claude Code" --> C["Chạy 3 lệnh<br>trong thư mục làm việc"]
  D --> W["Nhờ trợ lý AI gọi whoami<br>để xác nhận dự án"]
  C --> W
```

Trên Web, bấm **"Xem lại hướng dẫn kết nối AI"** để mở màn hình **"Kết nối trợ lý AI"**.

=== "Claude Desktop"

    Cần Node.js 20 trở lên.

    1. Ở màn hình **"Kết nối trợ lý AI"**, chọn thẻ **Claude Desktop** và sao chép đoạn cấu hình.
    2. Trong Claude Desktop, mở **Settings** > **Developer** > **Edit Config**, rồi dán đoạn cấu hình.
    3. Thay `YOUR_KEY` bằng API key đã tạo.
    4. Khởi động lại Claude Desktop.

    ![Thẻ Claude Desktop và đoạn cấu hình](images/v2/ai-connect-claude-desktop.png){ width="720" }

    Gói cài đặt: [@momorph/mcp](https://www.npmjs.com/package/@momorph/mcp)

=== "Claude Code"

    Cần Node.js 22 trở lên. Trong thư mục làm việc, chạy 3 lệnh:

    ```bash
    npx -y @momorph/cli init      # cài kỹ năng và đăng ký MCP
    npx -y @momorph/cli connect   # dán API key khi được hỏi
    npx -y @momorph/cli doctor    # kiểm tra kết nối
    ```

    ![Ví dụ chạy 3 lệnh trên cửa sổ dòng lệnh](images/v2/ai-connect-claude-code-terminal.png){ width="720" }

    Gói cài đặt: [@momorph/cli](https://www.npmjs.com/package/@momorph/cli)

!!! note "Lưu ý"
    Khi dự án bật **"Áp dụng cả cho API key (CLI, MCP)"**, máy kết nối từ địa chỉ IP không được phép sẽ nhận lỗi `403`. Xem [1.8](#ip-restriction).

### 1.7 Đăng nhập Figma Plugin (tuỳ chọn) {#login-plugin}

Plugin của MoMorph V2 có tên **MoMorph**.

- Người dùng Sun*: cài từ [Figma Community](https://www.figma.com/community/plugin/1699748365690303636/momorph).
- Người dùng thuộc tổ chức khác: cài bằng file manifest, xem [Cài plugin bằng file manifest](#install-manifest).
- Do giới hạn của Figma, chỉ người có **quyền sửa** file Figma mới dùng được plugin.

1. Mở plugin **MoMorph** trong Figma. Bước này có hai trường hợp:

    - **Lần đầu kết nối plugin:** dán đường dẫn file Figma vào ô "URL file Figma", rồi bấm **Đăng nhập**.

        ![Màn hình đăng nhập của plugin có ô nhập đường dẫn file Figma](images/v2/plugin-login-figma-url.png){ width="280" }

    - **Đã từng kết nối plugin** (ví dụ đã đăng xuất rồi vào lại): plugin không hiện ô này, chỉ cần bấm **Đăng nhập**.

        ![Màn hình chào của plugin có nút Đăng nhập](images/v2/plugin-login-welcome.png){ width="280" }

2. Trình duyệt mở ra. Plugin hiện một mã, giữ plugin mở trong lúc làm bước tiếp theo.

    ![Plugin đang chờ và hiện mã kết nối](images/v2/plugin-login-waiting-code.png){ width="280" }

3. Trên trình duyệt, nếu chưa đăng nhập thì đăng nhập bằng Google hoặc GitHub. Sau đó nhập mã hiện trong plugin và bấm **Kết nối**.

    ![Màn hình nhập mã trên trình duyệt](images/v2/plugin-browser-enter-code.png){ width="560" }

4. Khi trình duyệt báo đã kết nối, quay lại Figma. Danh sách màn hình hiện ra.

    ![Trình duyệt báo đã kết nối Figma Plugin](images/v2/plugin-browser-connected.png){ width="560" }

    ![Danh sách màn hình trên plugin](images/v2/plugin-screen-list.png){ width="280" }

#### Cài plugin bằng file manifest (dự án thuộc tổ chức khác) {#install-manifest}

Do yêu cầu về bảo mật và bản quyền, plugin MoMorph ở trạng thái Private trong tổ chức Sun*. Dự án thuộc tổ chức khác cài plugin bằng file manifest. Mỗi lần plugin có bản cập nhật, nhóm MoMorph gửi file `.zip` mới, và bạn cần cài lại bằng file mới đó.

!!! note "Lưu ý"
    Chỉ làm được trên **Figma Desktop App**. Bản Web chưa hỗ trợ import manifest.

1. Tải file `.zip` mới nhất do nhóm MoMorph gửi, rồi giải nén.
2. Trong Figma Desktop, chọn menu (biểu tượng Figma) → **Plugins** → **Development** → **Import plugin from manifest...**.
3. Chọn file `manifest.json` vừa giải nén.

Nếu gặp lỗi, hãy nhắn cho nhóm MoMorph để được hỗ trợ.

### 1.8 Giới hạn IP (tuỳ chọn, chỉ quản trị viên) {#ip-restriction}

Tính năng này giới hạn những địa chỉ IP được phép mở dự án. Chỉ quản trị viên của dự án cài đặt được.

![Mục Giới hạn IP trong Cài đặt dự án](images/v2/web-settings-ip-restriction.png){ width="720" }

1. Mở mục **"Giới hạn IP"** trong **"Cài đặt dự án"**. Xem **"Địa chỉ IP hiện tại của bạn"**.
2. Ở ô **"Địa chỉ IP được phép"**, nhập địa chỉ IP hoặc dải CIDR (ví dụ `203.0.113.0/24`), mỗi dòng một mục, tối đa **100 mục**. Với mạng dùng IPv6, đăng ký thêm cả dải IPv6, ví dụ `/64`.
3. Bật **"Áp dụng cả cho API key (CLI, MCP)"** để áp dụng cùng giới hạn cho CLI và MCP.
4. Bấm **"Lưu"**.

| Trường hợp | Kết quả |
|---|---|
| Danh sách không chứa địa chỉ IP hiện tại của bạn | Không lưu được |
| Danh sách rỗng | Không giới hạn. Xoá hết danh sách rồi lưu để bỏ giới hạn |
| Truy cập từ địa chỉ IP không được phép | Hiện màn hình **"Không thể mở dự án từ đây"** |
| Figma Plugin | Áp dụng ngay sau khi lưu |
| Dịch vụ bên ngoài gửi vào Webhook Inbox | Không áp dụng |

---

## 2. Dùng MCP và Web Canvas {#mcp-canvas}

### 2.1 Nhờ trợ lý AI làm việc {#ask-ai}

```mermaid
flowchart LR
  U["1. Đưa yêu cầu bằng<br>ngôn ngữ thông thường"] --> A["2. Trợ lý AI ghi lên<br>bảng làm việc qua MoMorph MCP"] --> R["3. Xem kết quả<br>trên trang"] --> T["Cả nhóm bình luận<br>và duyệt"]
```

1. Đưa yêu cầu cho trợ lý AI bằng ngôn ngữ thông thường, ví dụ: "Thêm luồng người dùng cho chức năng đăng nhập".
2. Trợ lý AI ghi kết quả thẳng lên bảng làm việc của MoMorph.
3. Kết quả hiện trên trang được chỉ định. Cả nhóm xem và bình luận được.

![Kết quả trợ lý AI ghi lên bảng làm việc qua MoMorph MCP](images/v2/ai-result-on-canvas.png)

### 2.2 Kỹ năng cho trợ lý AI {#skills}

Khi cài momorph CLI, Claude Code có thêm các kỹ năng sau. Claude Code tự nạp kỹ năng phù hợp với yêu cầu. Bạn cũng có thể gọi trực tiếp bằng lệnh, ví dụ `/mm:help`.

| Kỹ năng | Lệnh | Vai trò | Ví dụ yêu cầu |
|---|---|---|---|
| `mm-help` | `/mm:help` | Cài đặt ban đầu, chọn kỹ năng phù hợp | "Cài đặt momorph giúp tôi" |
| `mm-draft-graph` | `/mm:draft-graph` | Soạn nháp đặc tả, sơ đồ tuần tự, kiểm thử cùng lúc | "Tạo sơ đồ đặc tả" |
| `mm-apply-feedback` | `/mm:apply-feedback` | Đọc bình luận và tem duyệt, cập nhật đặc tả | "Cập nhật đặc tả theo bình luận" |
| `mm-tidy-board` | `/mm:tidy-board` | Sắp xếp vị trí, căn hàng, chia vùng trên bảng | "Sắp xếp lại bố cục" |
| `mm-add-mockup` | `/mm:add-mockup` | Tạo bản nháp giao diện từ đặc tả, chờ duyệt | "Tạo bản nháp giao diện từ đặc tả này" |
| `mm-build-figma` | `/mm:build-figma` | Tạo thiết kế Figma từ bản nháp đã duyệt | "Tạo bản Figma" |
| `mm-send-artifact` | `/mm:send-artifact` | Gửi trang HTML do Claude tạo lên linked app của dự án, thành một version mới | "Gửi artifact này lên momorph" |

`mm-add-mockup` và `mm-build-figma` cần thêm Figma MCP server.

### 2.3 Web Canvas {#canvas}

Web Canvas là bảng làm việc để cả nhóm rà soát đặc tả theo thời gian thực.

![Web Canvas với dữ liệu mẫu](images/v2/web-canvas.png)

| Vùng | Chức năng |
|---|---|
| Bên trái | Chuyển trang. Phân loại trang theo danh mục |
| Ở giữa | Đặt ghi chú, hình, sơ đồ Mermaid, ảnh để sắp xếp đặc tả |
| Bên phải | Nhiều người xem và sửa cùng một trang cùng lúc |
| Từng phần tử | Chọn phần tử để bình luận, nhắc tên bằng @ để yêu cầu duyệt |

---

## 3. Màn hình và đặc tả màn hình trên Figma Plugin {#plugin}

```mermaid
flowchart LR
  F["Frame trong Figma"] -- "3.2 Liên kết frame" --> S["Màn hình trong MoMorph"]
  S --> T["Bảng đặc tả<br>mỗi thành phần một dòng"]
  T -- "3.3 Liên kết layer" --> L["Layer trong Figma<br>tên bắt đầu bằng mms_"]
```

### 3.1 Màn hình chính của plugin {#plugin-overview}

| Danh sách màn hình | Chi tiết màn hình và thẻ Specs |
|---|---|
| ![Danh sách màn hình trên plugin](images/v2/plugin-screen-list.png){ width="260" } | ![Chi tiết màn hình Login và thẻ Specs](images/v2/plugin-screen-detail-spec.png) |

- **Danh sách màn hình**: hiện trạng thái tiến độ của từng màn hình.
- **Xem trước**: hiện số của từng mục trên thiết kế.
- **Bảng đặc tả** (thẻ **"Specs"**): mỗi thành phần của màn hình viết trên một dòng.
- Đặc tả viết trên plugin được lưu vào dữ liệu dự án và cũng hiện trên MoMorph Web.

### 3.2 Liên kết frame Figma với màn hình {#link-frame}

Mỗi màn hình liên kết được tối đa **10 frame**.

![Danh sách frame chưa lưu và nút liên kết vào màn hình](images/v2/plugin-link-frame-to-screen.png){ width="560" }

1. Ở thẻ **"Frame chưa lưu"**, đánh dấu frame cần liên kết. Frame đó cũng được chọn trên Figma.
2. Bấm **"Link vào màn"**, chọn một trong hai:
    - **"Tạo màn mới rồi link"**.
    - **"Link vào màn có sẵn"**: chỉ chọn được khi đánh dấu đúng 1 frame.

### 3.3 Liên kết một dòng đặc tả với layer Figma {#link-layer}

1. Ở thẻ **"Specs"**, trên dòng cần liên kết, bấm **"Chọn layer"** ở cột **UI Parts**.
2. Trong **15 giây**, chọn một layer bên trong frame trên Figma. Không chọn được chính frame.
3. Liên kết xong, tên layer có thêm tiền tố `mms_` và phần xem trước hiện số của mục đó.

---

## 4. Màn hình và đặc tả màn hình trên Web {#web-screens}

### 4.1 Thẻ Screens {#screens}

![Thẻ Screens của MoMorph Web](images/v2/web-screens-and-spec-table.png)

| Vùng | Chức năng |
|---|---|
| Bên trái | Danh sách màn hình và trạng thái tiến độ |
| Ở giữa | Xem trước thiết kế, đánh số từng mục |
| Bên phải | Bảng đặc tả, mỗi thành phần một dòng |

### 4.2 Xuất và nhập file CSV {#csv}

Hai nút **"Export CSV"** và **"Import CSV"** nằm ở góc phải trên thẻ **"Specs"**.

```mermaid
flowchart LR
  E["Bấm 'Export CSV'"] --> X["Sửa file CSV<br>bằng tay hoặc nhờ trợ lý AI"] --> I["Bấm 'Import CSV'"] --> T["Bảng đặc tả<br>được cập nhật"]
```

| Thao tác | Vai trò được dùng |
|---|---|
| Export CSV | Mọi vai trò |
| Import CSV | Quản trị viên và Thành viên. Người xem thấy nút bị khoá |

File nhập phải ở định dạng `.csv`, dưới 5MB, tối đa 500 dòng.

---

## 5. Ứng dụng liên kết {#linked-apps}

Ứng dụng liên kết là trang web riêng của nhóm, mở thẳng từ bảng làm việc, ví dụ trang xem mockup, trang release note, trang demo hay trang để khách hàng review. Mở từ MoMorph, bạn không phải đăng nhập lại: MoMorph cho ứng dụng biết ai đang mở.

```mermaid
flowchart LR
  AI["Trợ lý AI"] -- "Gửi trang HTML" --> App["Ứng dụng liên kết"]
  App -- "Thẻ có ảnh thu nhỏ" --> Board["Bảng làm việc<br>MoMorph"]
  Board -- "Bấm thẻ để mở,<br>không cần đăng nhập lại" --> App
  App <-- "Bình luận hai chiều" --> Board
```

| Việc | Bạn thấy gì |
|---|---|
| **Trợ lý AI gửi trang HTML sang ứng dụng** (mockup, release note…) | Trên bảng làm việc xuất hiện một **thẻ** có ảnh thu nhỏ của trang đó |
| **Bấm thẻ để mở** | Ứng dụng mở ở tab mới, bạn đã đăng nhập sẵn |
| **Bình luận qua lại** | Bình luận viết trong ứng dụng hiện lên bảng làm việc, và ngược lại |

!!! note "Lưu ý"
    Ảnh minh hoạ trong mục này lấy từ bản thiết kế nên có thể hơi khác màn hình thật.

!!! note "Nên đọc mục nào"
    - **Thành viên**: [5.3 Mở ứng dụng](#linked-apps-open), [5.4 Bình luận và trạng thái của thẻ](#linked-apps-cards), [5.5 Thu hồi quyền đã cấp](#linked-apps-revoke).
    - **Người gửi mockup**: đọc thêm [5.6](#linked-apps-send).
    - **Quản trị viên**: đọc thêm [5.7](#linked-apps-add) và [5.8](#linked-apps-manage).
    - **Đội phát triển ứng dụng**: [5.9](#linked-apps-developers).

### 5.1 Ví dụ {#linked-apps-examples}

**Review mockup.** Nhóm đang làm màn **"Danh sách đơn hàng"**. Dự án có ứng dụng liên kết tên `demo`.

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

**Release note.** Cách làm giống ví dụ trên: bạn nhờ trợ lý AI tổng hợp thay đổi của sprint 12 thành release note và đặt thẻ ở trang Release. PO và khách hàng bấm thẻ để đọc, góp ý bằng bình luận; trợ lý AI sửa rồi gửi lại lên cùng thẻ đó.

Ai mở thẻ cũng thấy bản mới nhất, không phải gửi lại link. Gửi lại **cùng một release note** sẽ tạo bản mới trên thẻ cũ; mỗi lần release nên có **một release note mới** với tên riêng (ví dụ "Release note sprint 12") để có thẻ riêng.

### 5.2 Ai làm được gì {#linked-apps-roles}

Vai trò là vai trò trong dự án ([bước 1.3](#invite-members)).

| Vai trò | Làm được |
|---|---|
| Mọi vai trò | Xem danh sách ứng dụng, mở ứng dụng, bình luận, thu hồi quyền mình đã cấp |
| Quản trị viên | Ngoài các việc trên: thêm, sửa, xoá, tạm khoá, mở khoá ứng dụng |
| Người gửi mockup (nhờ trợ lý AI hoặc tự chạy lệnh) | Gửi mockup sang ứng dụng, đặt thẻ lên trang mình có quyền sửa |
| Đội phát triển ứng dụng | Dựng ứng dụng theo yêu cầu kết nối của MoMorph ([bước 5.9](#linked-apps-developers)) |

### 5.3 Mở ứng dụng {#linked-apps-open}

Có hai cách:

- **Từ thẻ trên bảng làm việc**: bấm vào thẻ, hoặc bấm nút **"Mở trong ứng dụng"** ở góc trên bên phải của thẻ.
- **Từ cài đặt dự án**:
    1. Mở **"Cài đặt dự án"**, chọn mục **"Ứng dụng liên kết"** trong nhóm **"Liên kết"**.
    2. Ở dòng của ứng dụng, bấm **"Mở"**.

Màn hình hiện **"Đang chuyển sang ứng dụng…"** trong giây lát, sau đó ứng dụng mở ở tab mới.

Ở lần đầu mở một ứng dụng, MoMorph hỏi bạn có đồng ý cho ứng dụng biết một số thông tin không.

![Màn xác nhận ở lần mở đầu tiên](images/v2/linked-apps-consent.vi.png){ width="720" }

- Bấm **"Mở ứng dụng"** để đồng ý và vào ứng dụng.
- Giữ dấu chọn ở ô **"Lần sau mở ứng dụng này không cần xác nhận"** để từ lần sau MoMorph mở thẳng ứng dụng. Bỏ dấu chọn nếu muốn được hỏi mỗi lần mở.

### 5.4 Bình luận và trạng thái của thẻ {#linked-apps-cards}

- **Trong ứng dụng**: bình luận bạn viết hiện trên thẻ tương ứng ở bảng làm việc, dưới tên bạn, kèm dòng **"qua ứng dụng demo"**.
- **Trên bảng làm việc**: khung nhập bình luận của thẻ có dòng **"Comment trên thẻ này được chia sẻ với demo.example.com"**. Ứng dụng đọc được các bình luận này.
- Bình luận do trợ lý AI viết có nhãn **AI** ở vị trí ảnh đại diện.

| Thẻ hiện | Ý nghĩa | Cách xử lý |
|---|---|---|
| Ảnh thu nhỏ bình thường | Mọi thứ ổn | Bấm để mở |
| **"Đã cập nhật lên v3"** | Mockup này đã được gửi 3 lần, thẻ luôn mở bản mới nhất | Bấm để xem bản mới |
| **"Không tải được ảnh thu nhỏ"** | Ứng dụng không trả được ảnh, hoặc đã bị xoá | Thử nút **"Mở trong ứng dụng"**; vẫn không mở được, hãy báo quản trị viên |
| **"Ứng dụng này đang tạm dừng"** | Quản trị viên đang tạm khoá ứng dụng | Chờ mở khoá |
| **"Không thể mở ứng dụng này"** | Bạn không phải thành viên của dự án chứa ứng dụng | Nhờ quản trị viên thêm bạn vào dự án |

Ảnh dưới dùng đúng ví dụ ở [mục 5.1](#linked-apps-examples): ứng dụng `demo`, trang Order. Nút **"Mở trong ứng dụng"** được khoanh hồng. Khung bình luận bên phải có dòng **"qua ứng dụng demo"** và một bình luận của trợ lý AI.

![Bốn trạng thái của thẻ: bình thường, đã cập nhật, không tải được ảnh thu nhỏ, không có quyền](images/v2/linked-apps-card-states.vi.png){ width="720" }

### 5.5 Thu hồi quyền đã cấp {#linked-apps-revoke}

Để ứng dụng thôi nhận thông tin của bạn:

1. Mở mục **"Ứng dụng liên kết"** trong **"Cài đặt dự án"**.
2. Bấm **"⋯"** ở cuối dòng của ứng dụng, chọn **"Thu hồi quyền truy cập"**.

Ứng dụng mất quyền ngay. Ở lần mở sau, MoMorph hỏi lại từ đầu.

### 5.6 Gửi mockup sang ứng dụng {#linked-apps-send}

Điều kiện: ứng dụng có trạng thái **"Đã kết nối"** và hiện dòng **"Gửi HTML đến ứng dụng qua API"**.

=== "Nhờ Claude Code"

    Cần kết nối Claude Code với dự án trước ([bước 1.6](#connect-ai)). Sau đó nhờ Claude, ví dụ:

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

### 5.7 Thêm ứng dụng (chỉ quản trị viên) {#linked-apps-add}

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

### 5.8 Quản lý ứng dụng (chỉ quản trị viên) {#linked-apps-manage}

| Trạng thái | Ý nghĩa | Cách xử lý |
|---|---|---|
| **"Đã kết nối"** | Dùng được bình thường | — |
| **"Chưa kết nối"** | Cấu hình phía ứng dụng chưa đúng, hoặc MoMorph đã lâu không kiểm tra được ứng dụng | Nhờ đội phát triển kiểm tra, rồi xác minh lại |
| **"Đang tạm khoá"** | Quản trị viên đã tạm khoá ứng dụng | Bấm **"Mở khoá"** khi muốn dùng lại |
| **"Giới hạn IP"** | Dự án đang bật giới hạn IP ([bước 1.8](#ip-restriction)) nên không dùng được ứng dụng | Xem cài đặt giới hạn IP của dự án |

![Danh sách ứng dụng với đủ các trạng thái, nút "⋯" được khoanh hồng](images/v2/linked-apps-list-statuses.vi.png){ width="720" }

!!! note "Lưu ý"
    MoMorph tự kiểm tra ứng dụng **mỗi giờ**. Khi ứng dụng lỗi kéo dài, trạng thái chuyển sang **"Chưa kết nối"** và không tự trở lại. Cần xác minh lại.

Ở dòng của ứng dụng, bấm **"⋯"** (menu **"Thao tác"**):

| Thao tác | Dùng khi | Kết quả |
|---|---|---|
| **"Sửa"** | Đổi URL, thêm hoặc thay khoá | Đổi **"URL của ứng dụng"** sẽ cấp **ID mới**, cần làm lại bước 3 và 4 của [mục 5.7](#linked-apps-add). Trong lúc chờ, ứng dụng vẫn chạy với cấu hình cũ. |
| **"Tạm khoá"** | Ứng dụng gặp sự cố, nghi lộ khoá, cần dừng gấp | Không ai mở được, trợ lý AI không gửi được. **Cấu hình, sự đồng ý của thành viên và thẻ trên bảng làm việc được giữ nguyên.** |
| **"Mở khoá"** | Sự cố đã xử lý xong | Dùng lại như cũ; thành viên chỉ cần mở lại ứng dụng |
| **"Xoá"** | Không dùng ứng dụng nữa | **Không hoàn tác được.** Thẻ trên bảng làm việc không mở được nữa, mã định danh đó không dùng lại được. |

!!! note "Nên chọn tạm khoá"
    Khi còn phân vân giữa tạm khoá và xoá, hãy chọn **tạm khoá**: an toàn và khôi phục được.

**Thay khoá theo yêu cầu của đội phát triển:**

1. Bấm **"Sửa"**, chọn **"Thêm khoá công khai"** (tối đa 2 khoá), rồi lưu.
2. Chờ đội phát triển chuyển sang khoá mới.
3. Bấm **"Sửa"** lần nữa và xoá khoá cũ.

### 5.9 Dành cho đội phát triển ứng dụng {#linked-apps-developers}

Phần này dành cho người dựng ứng dụng, người dùng thường có thể bỏ qua.

??? note "Yêu cầu kết nối (bấm để mở)"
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

### 5.10 Thông báo lỗi và câu hỏi thường gặp {#linked-apps-faq}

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

**Ứng dụng có đọc được mật khẩu hay dự án khác của tôi không?**

Không. Ứng dụng chỉ được làm đúng những việc ghi trên màn xác nhận ([mục 5.3](#linked-apps-open)):

- Biết tên, email và vai trò của bạn trong dự án này.
- Xem tên các trang bạn sửa được, đặt thẻ và viết bình luận trên thẻ của ứng dụng **dưới tên bạn**.
- Đọc bình luận trên thẻ của ứng dụng, gồm cả tên và bình luận của thành viên khác.

**Ứng dụng có mất quyền khi tôi đăng xuất khỏi MoMorph không?**

Không mất ngay. Phiên đăng nhập trong ứng dụng tự hết hạn sau tối đa 1 giờ. Để chặn ngay, dùng **"Thu hồi quyền truy cập"**.

**Chuyện gì xảy ra khi tôi bị gỡ khỏi dự án?**

Bạn không mở được ứng dụng từ MoMorph nữa, và ứng dụng cũng không lấy được dữ liệu MoMorph thay bạn nữa.

**Có nhúng ứng dụng vào bảng làm việc được không?**

Không. Ứng dụng luôn mở ở tab mới.

---

## 6. Đường dẫn {#links}

| Dịch vụ | Đường dẫn |
|---|---|
| MoMorph Web | [app.momorph.ai](https://app.momorph.ai) |
| MoMorph Figma Plugin | [Figma Community](https://www.figma.com/community/plugin/1699748365690303636/momorph) (người dùng Sun*). Tổ chức khác: [cài bằng file manifest](#install-manifest) |
| momorph CLI (Claude Code) | [@momorph/cli](https://www.npmjs.com/package/@momorph/cli) |
| momorph MCP (Claude Desktop) | [@momorph/mcp](https://www.npmjs.com/package/@momorph/mcp) |
| Hỗ trợ | Gửi qua biểu mẫu trong kênh Slack `#con_momorph-support_all` |
