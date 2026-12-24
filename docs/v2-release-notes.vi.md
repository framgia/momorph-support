# MoMorph V2 — Ghi chú phát hành

Các cập nhật của MoMorph V2 (Web · Figma Plugin · MCP/API). Bản phát hành mới nhất nằm ở trên cùng.

<!-- Chỉ sửa file này ở sun-asterisk-internal/momorph docs/release-notes/; workflow sync-release-notes.yml copy sang đây, sửa ở momorph-support sẽ bị ghi đè. Mỗi lần release: thêm khối "## ngày {#ngày}" mới lên trên cùng (cả bản ja). -->

## 2026-12-24 {#2026-12-24}

Bản này giúp quản trị viên xem và cấp quyền vào trang dễ hơn, cho phép đặt tiêu đề cho ảnh trên canvas, và giữ lại bình luận bạn đang viết dở trên bảng spec.

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở.
    - **Cập nhật Figma Plugin:** đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin.
    - Dự án thuộc tổ chức khác: cài lại plugin bằng file manifest. Xem [Cài plugin bằng file manifest](v2-user-guide.md#install-manifest).
    - **MCP:** nếu bạn dùng AI agent, hãy cập nhật `@momorph/mcp` lên 8.2.0. Xem thay đổi ở mục **MCP/API** bên dưới.

**🔑 Biết ai mở được trang nào (dành cho quản trị viên)**

- **Xem quyền của từng thành viên:** mở **Cài đặt project** → **Quản lý thành viên**. Nếu project có trang giới hạn, cạnh mỗi thành viên có nhãn như **Trang giới hạn 1/3**, nghĩa là người đó mở được 1 trong 3 trang giới hạn. Bấm nhãn này để xem từng trang, và biết quyền được **Cấp riêng** hay **Cấp qua nhóm**.
- **Xem mỗi role làm được gì:** cũng ở màn này, bấm **Chú thích role**.
- **Cấp quyền nhanh hơn:** mở menu ⋯ của trang, chọn **Phân quyền**, rồi gõ tên hoặc email vào ô **Tìm user hoặc group**. Trang bộ lọc giờ cũng có mục **Phân quyền**.

**🖼️ Đặt tiêu đề cho ảnh trên canvas**

- Chọn ảnh rồi bấm **Thêm tiêu đề** ở phía trên ảnh. Muốn sửa, bấm đúp vào tiêu đề. Ảnh bạn dán vào canvas cũng đặt được tiêu đề.
- Tiêu đề bạn đã đặt, sửa hoặc xoá không còn bị AI agent ghi đè khi agent cập nhật ảnh.

**💬 Không mất bình luận đang viết dở trên bảng spec**

- Bạn chuyển sang tab hoặc màn khác rồi quay lại, nội dung đang viết vẫn còn. Nội dung này sẽ mất nếu bạn tải lại hoặc đóng trang, nên trình duyệt sẽ hỏi bạn trước.
- Nếu việc gửi bình luận bị lỗi sau khi bạn đã rời thread, một thông báo hiện ra ở tab **Specs**. Bấm **Mở comment** để quay lại thread và gửi lại.
- Khi bạn mở một thread mà ô của nó đang bị Filter ẩn đi, bảng sẽ bỏ Filter. Bấm **Hoàn tác** trong thông báo để bật lại Filter.
- Khi mở bình luận của một ô, bảng tự cuộn để ô đó không bị che.

**🗄️ Mục đã lưu trữ được giữ 45 ngày**

- Bạn có 45 ngày để khôi phục mục trong tab **Đã lưu trữ** của bảng spec, trước đây là 30 ngày. Hết 45 ngày, mục và bình luận của mục sẽ bị xoá.
- Mục đã bị xoá tự động trước bản này không khôi phục được.

**📄 Báo đúng khi trang đã đầy**

- Khi trang không nhận thêm thay đổi, cảnh báo **Trang đã đầy** hiện ngay trên canvas. Trước đây cảnh báo vẫn ghi là trang sắp chạm giới hạn. Bạn vẫn xoá được nội dung trên trang, hoặc bấm **Thêm trang mới** để làm việc tiếp.
- Tải lại trang đã đầy không còn hiện lại thông báo **Thay đổi vừa rồi chưa được lưu** khi bạn chưa sửa gì thêm.
- AI agent ghi vào trang đã đầy được báo tên trang, và được hướng dẫn ghi sang trang khác thay vì gửi lại.

**✨ Cải thiện**

- Khi ảnh bạn dán hoặc thả vào canvas tải lên thất bại, thông báo cho biết bao nhiêu ảnh không được thêm.
- Hộp thoại xoá mục cho biết bình luận của mục cũng bị xoá.
- Màn hình báo bị chặn IP hiện tối đa hai quản trị viên để bạn liên hệ, trong đó owner được ghi đầu tiên.

**🛠️ Sửa lỗi**

- Chữ bạn đang gõ trong ghi chú không còn bị thay mất khi người khác hoặc AI agent sửa cùng ghi chú đó.
- Di chuyển node bằng phím mũi tên: vị trí cuối cùng được lưu đúng, không còn lùi một bước sau khi tải lại trang.
- Số trên tab **Chờ duyệt** đếm đủ các mục đang chờ bạn duyệt, kể cả mục bạn đã đọc.
- Bấm vào thông báo bình luận của một màn đã bị xoá không còn đưa bạn sang màn khác.
- Tiêu đề cấp 4 (H4) trong **Tổng quan màn hình** hiện đúng kiểu tiêu đề trên Web và Figma Plugin.
- **Figma Plugin:** layer nằm trong Slot đã sửa không còn bị báo mất liên kết.

**🤖 MCP/API**

- Tool mới `list_spec_comments` giúp AI agent đọc các thread bình luận chưa giải quyết của một màn.
- AI agent chỉnh được căn lề, độ đậm và cỡ chữ của hình khối, ghi chú dán và văn bản bằng `add_node`, `upsert_node`, `update_node` và `apply_graph_batch`.
- **Cần kiểm tra nếu bạn tự gọi API:**
    - `fontSize` chỉ nhận `"auto"` hoặc một trong các cỡ 6, 8, 10, 12, 14, 16, 18, 24, 32, 40. Giá trị khác bị từ chối.
    - Khi ghi vào trang đã đầy, mã lỗi là `page_too_many_ops`, trước đây là `board_too_many_ops`. Hãy ghi nội dung mới vào trang khác.
    - Request quá lớn bị từ chối với mã `413`. Nếu nhận mã `503` `body_memory_busy`, hãy đợi một chút rồi gửi lại.

**⚠️ Giới hạn đã biết**

- Figma Plugin chưa đồng bộ được thông tin variable của file Figma có trên khoảng 40.000 variable, và chưa hiện thông báo khi gặp trường hợp này.

## 2026-12-21 {#2026-12-21}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở. Nếu trang hiện thiếu giao diện ngay sau khi cập nhật, tải lại trang là hết.
    - **Cập nhật Figma Plugin:** đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin. Plugin bản cũ không vào thẳng board của file đã kết nối mà mở trang Kết nối. File đã chuyển sang project khác chỉ dùng được với plugin bản mới.
    - **MCP:** cập nhật `@momorph/mcp` lên 8.1.0 để AI agent được báo khi trang sắp đầy.

**📋 Danh sách project dạng bảng (Web)**

- Danh sách project hiển thị dạng bảng, gồm tên và mô tả, Owner và ngày cập nhật. Project bạn sở hữu hiện chữ "(bạn)" cạnh tên Owner.
- Tìm project theo tên. Sắp xếp theo ngày tạo mới nhất, cập nhật gần nhất hoặc tên (A→Z).
- Thêm mô tả project (tối đa 200 ký tự) khi tạo project hoặc sửa thông tin project.
- Bản nháp project mới vẫn còn khi tải lại trang. Nếu tạo project bị lỗi, thông báo lỗi hiện ngay trong hộp thoại.

**🗂️ Danh mục màn**

- **Web:** **Danh sách màn hình** được nhóm theo danh mục. Để thêm danh mục, bấm nút + rồi chọn **Thêm danh mục**. Chuyển màn sang danh mục khác bằng menu **Chuyển tới danh mục** hoặc kéo thả.
- **Figma Plugin:** tab **Màn của project** nhóm màn theo danh mục. Bạn thêm, đổi tên, xoá danh mục, chuyển màn giữa các danh mục và kéo tiêu đề danh mục để đổi thứ tự.

**🧩 Ứng dụng đã kết nối**

- Quản trị viên vào **Cài đặt project**, chọn **Ứng dụng đã kết nối**, bấm **Thêm ứng dụng** rồi đăng ký URL của ứng dụng mà nhóm đã chuẩn bị. Thành viên mở ứng dụng ngay từ canvas bằng chính tài khoản MoMorph.
- AI agent gửi trang HTML sang ứng dụng bằng tool MCP `send_linked_app_item`.
- Xem cách dùng chi tiết tại [Ứng dụng liên kết](v2-user-guide.md#linked-apps) trong hướng dẫn sử dụng.
- Project đang bật giới hạn IP thì chưa dùng được ứng dụng đã kết nối.

**📄 Trang lưu được nhiều thay đổi hơn**

- Giới hạn số thay đổi của một trang tăng gấp đôi. Trang trước đây bị khoá vì đầy giờ lưu tiếp được.
- Trang gần tới giới hạn hiện cảnh báo **Trang sắp đầy**. Khi đó hãy thêm nội dung mới ở một trang khác.
- Khi trang gần tới giới hạn, MoMorph tự dọn lịch sử chỉnh sửa cũ để trang lưu tiếp được. Trước khi dọn, hệ thống tạo phiên bản **Trước khi dọn lịch sử**, và Dòng thời gian hiện mốc **Đã dọn lịch sử chỉnh sửa**.
- AI agent dùng MCP cũng nhận cảnh báo khi ghi vào trang sắp đầy.

**🔐 Kết nối Figma Plugin an toàn hơn**

- Menu tài khoản trên trang Danh sách project có mục **Kết nối Figma plugin**. Mục này liệt kê plugin đang đăng nhập và các file đã kết nối với project. Mục này cũng có nút đăng xuất plugin trên mọi thiết bị.
- Khi Figma plugin kết nối với tài khoản của bạn, bạn nhận thông báo ở biểu tượng chuông. Nếu bạn không tự mở plugin, hãy đăng xuất plugin trên mọi thiết bị.
- Khi file cần xác nhận, plugin báo **File này cần xác nhận trên web**. Bấm **Tiếp theo** để mở web, rồi nhập mã đang hiện trong plugin. Plugin cũng hỏi lại khi file đã chuyển sang project khác.

**💬 Comment trên bảng spec**

- Người tạo thread nhận thông báo khi thread được giải quyết hoặc mở lại.
- Người xem (viewer) chỉ giải quyết hoặc mở lại được thread do chính mình tạo.
- Mỗi tin nhắn nhắc tên tối đa 20 người.
- **Mention trong comment viết trước bản này hiện như chữ thường** và không còn tô màu. Sửa comment cũ cũng không gửi thông báo mention. Nội dung comment không bị mất.

**📊 Bảng spec**

- Kéo nhiều hàng đã chọn cùng lúc trên Web và Figma Plugin.
- Badge số trên ảnh preview phóng to hoặc thu nhỏ cùng với ảnh.

**🛠️ Cải thiện khác**

- Xoá kết nối GitHub: hộp thoại cho biết số action tạo GitHub Issue bị ảnh hưởng, và báo rằng chi tiết source của các node đang tham chiếu kết nối đó sẽ bị xoá.
- Màn hình báo bị chặn IP liệt kê admin của project để bạn biết cần liên hệ ai.
- Chữ trên giao diện Web và Figma Plugin đã được chỉnh theo bản đã duyệt.
- Phím mũi tên và phím Escape không còn làm node di chuyển khi đang mở menu hoặc hộp thoại của node.
- Node frame Figma chưa có ảnh thì hiện khung 4:3 kèm ảnh thu nhỏ.

## 2026-12-10 {#2026-12-10}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở.
    - **Kết nối GitHub bằng classic PAT đã ngừng hoạt động.** Vào Project Settings → GitHub, bấm **Kết nối lại** để chuyển sang GitHub App.
    - **MCP:** cập nhật `@momorph/mcp` lên 8.0.0. Tool `get_frame_image` bỏ tham số `format` và chỉ trả ảnh PNG. Nếu bản cũ vẫn gửi `format`, tham số này bị bỏ qua và vẫn trả PNG.

**📣 Nhắc tên thành viên (mention)**

- Gõ `@` trong sticky note, Markdown note hoặc comment của bảng spec để nhắc một thành viên của project.
- Người được nhắc nhận thông báo ở biểu tượng chuông. Bấm thông báo để mở đúng node hoặc đúng thread comment.
- Thông báo comment ghi rõ item, màn, cột và đoạn đầu của tin nhắn.
- Khi có người trả lời trong thread bạn đã comment, bạn cũng nhận thông báo trên chuông.

**🔤 Chữ trên node**

- Shape, sticky và Text chỉnh được căn lề, độ đậm và cỡ chữ.
- Shape và sticky tự đổi kích thước theo lượng chữ.
- **Text không còn tự xuống dòng theo độ rộng khung.** Text cũ có thể hiện thành một dòng dài, và Section chứa nó tự nới rộng khi mở board. Muốn xuống dòng, sửa Text và nhấn **Shift+Enter**.
- Tab sửa của Markdown note có thanh định dạng.

**🖼️ Gửi màn sang Web Canvas từ Web**

- Tab Status của màn có nút **Gửi sang Web Canvas**. Nếu màn có từ 2 slide, bạn chọn slide để làm ảnh của node.

**🛠️ Cải thiện khác**

- Comment trên bảng spec của người khác hiện ngay, không cần tải lại trang.
- Xoá item trong bảng spec thì thread comment của item đó cũng bị xoá. Item được archive thì thread vẫn còn.
- Node bị người khác xoá hoặc bạn mất quyền sửa trong lúc đang sửa Markdown note hay Mermaid: MoMorph báo lý do và cho phép sao chép bản nháp chưa lưu.
- Xem trước Mermaid chỉ ra dòng code bị lỗi.

## 2026-12-02 {#2026-12-02}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở, đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin.
    - Dự án thuộc tổ chức khác: cài lại plugin bằng file manifest. Xem [Cài plugin bằng file manifest](v2-user-guide.md#install-manifest).

**💬 Comment trên ô của bảng spec**

Bạn có thể comment ngay trên từng ô của bảng spec để trao đổi. Comment luôn gắn rõ với item nào, cột nào.

- **Tạo thread và trả lời (Web)** — tạo thread comment và trả lời, đánh dấu đã giải quyết hoặc mở lại. Bạn sửa, xoá được comment của chính mình, và người xem (viewer) cũng comment được.
- **Hiển thị comment trên ô (Web)** — rê chuột vào ô sẽ hiện icon comment. Ô có thread hiện số thread, có chấm đỏ khi còn chưa đọc. Header cột hiện số thread chưa giải quyết của cột đó.
- **Danh sách comment của màn (Web)** — nút comment trên tab Spec mở danh sách thread của cả màn. Thread chưa đọc có dấu, lọc được theo chưa giải quyết hoặc đã giải quyết.
- Chưa có: nhắc tên (mention) và thông báo khi có người trả lời.

**🔗 Kết nối GitHub App: biết ngay khi node bị lệch so với code**

Tính năng giúp bạn nắm được khi code trên GitHub đổi, thì node (spec) gắn với file đó có bị lệch so với code hay không, mà không phải kiểm tra tay.

- **Kết nối bằng GitHub App (Web)** — kết nối repo qua 3 bước: cài App, chọn repo, chọn branch. Kết nối không phụ thuộc token của một người. Classic PAT chỉ dùng khi tổ chức không cài được App.
- **Gắn node với file trong repo (MCP/API)** — badge nguồn GitHub được gắn khi AI agent tạo hoặc cập nhật node qua MCP (`upsert_node`, `apply_graph_batch`) hoặc API v1, với trường `sourceRefs` trỏ tới connection và đường dẫn file. Agent lấy `connectionId` bằng `list_connections`. Trên Web chưa có thao tác gắn tay. Trường `codeRef` chỉ tạo link sang GitHub, không kiểm tra lệch.
- **Kiểm tra lệch tự động và thông báo** — với kết nối bằng App, mỗi lần push lên repo, MoMorph tự kiểm tra các node gắn file vừa đổi, và badge nguồn trên node đổi trạng thái. Người tạo và người duyệt node bị lệch nhận thông báo trên chuông. Kết nối bằng PAT vẫn chỉ kiểm tra khi bấm tay.
- **Drift inbox (Web)** — một danh sách các node đã lệch so với code, có thể ghim lại version mới cho nhiều node cùng lúc. Node của thông báo lệch được đánh dấu trong danh sách.
- Gỡ App khỏi repo thì kết nối chuyển sang trạng thái bị thu hồi.

**🖼️ Ảnh preview của màn chuyển sang PNG**

- **Figma Plugin** — preview và badge số dùng ảnh PNG thay cho SVG, nên frame nhiều ảnh mở nhẹ hơn và không làm plugin trắng màn hình.
- **Tab Spec (Web)** — hiện ảnh PNG mà plugin đã sync. Frame sync trước bản này vẫn hiện ảnh cũ cho tới lần sync sau.

**✏️ Sửa node**

- Đặt Markdown note, Mermaid hoặc Web Embed lên board là mở ngay chế độ sửa.

**📄 Tab Spec**

- Ô Destination trên Web gợi ý các màn của file, giống trên plugin.
- Lịch sử version của bảng spec đếm đúng số lần lưu trong version gộp, và chip lịch sử chỉ hiện ở ô có giá trị cũ.
- Kéo hàng bằng nút kéo vẫn dùng được khi con trỏ nằm trên chip comment.

## 2026-11-26 {#2026-11-26}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở, đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin.
    - Dự án thuộc tổ chức khác: cài lại plugin bằng file manifest. Xem [Cài plugin bằng file manifest](v2-user-guide.md#install-manifest).
    - Nếu dùng MCP: cập nhật `@momorph/mcp` lên 7.1.0. `check_drift` giờ chỉ trả về `jobId`; đọc kết quả bằng tool mới `get_drift_check`. Agent đang đọc kết quả trực tiếp từ `check_drift` hoặc gửi `cursor` cần đổi sang `get_drift_check`.
    - Nếu gọi API v1: `GET /api/v1/projects/{projectId}/figma-frames` không còn trả `status`. Hãy đọc `designStatus`, `specStatus`, `devStatus`, `reviewStatus`.

**🕘 Lịch sử phiên bản bảng spec**

- **Xem lịch sử (Web)** — mỗi lần lưu bảng spec của một màn tạo một version, ghi người thực hiện và nguồn ghi (Web, Plugin, MCP, Import CSV, Sync Figma, Khôi phục). Các lần lưu liền nhau của cùng một người gộp thành một version.
- **Xem version cũ (Web)** — mở một version ở chế độ chỉ đọc: ô đã đổi được tô màu, giá trị cũ bị gạch, dòng không đổi được ẩn (bật "Show unchanged rows" để hiện lại).
- **Đặt tên version (Web)** — đặt tên cho version quan trọng và lọc danh sách chỉ còn version đã đặt tên.
- **Khôi phục (Web)** — khôi phục một ô về giá trị cũ trong lịch sử của ô, hoặc khôi phục cả bảng của màn về một version.
- Thành viên và admin xem và khôi phục được; người xem (viewer) không thấy lịch sử. Màn đã archive không khôi phục được.
- Lịch sử được giữ 45 ngày, kể cả version đã đặt tên. Lịch sử bắt đầu ghi từ ngày 2026-11-26, nên thay đổi trước ngày này không có trong lịch sử.

**🔒 Giới hạn IP của project**

- **Bật, tắt giới hạn IP (Web)** — admin bật hoặc tắt giới hạn IP mà không phải xoá danh sách IP. Màn cài đặt hiện IP hiện tại của bạn và hỏi xác nhận trước khi áp dụng.
- **Màn bị chặn (Web)** — truy cập project từ IP ngoài danh sách sẽ thấy màn báo bị chặn. Danh sách project cũng đánh dấu các project đang chặn IP của bạn.

**✏️ Sửa node**

- **Xem trước khi sửa (Web)** — Markdown note và Mermaid có tab xem trước ngay trong lúc sửa, và khung sửa rộng hơn.
- **Hỏi trước khi bỏ bản nháp (Web)** — bấm Esc hoặc bấm ra ngoài khi đang sửa Mermaid sẽ hỏi lại trước khi bỏ bản nháp.

**🔗 Kết nối GitHub**

- **Trạng thái nguồn rõ hơn (Web)** — popover nguồn GitHub trên node ghi tên trạng thái và lý do lệch.
- Màn cài đặt GitHub và badge nguồn được chỉnh theo thiết kế. Kết nối bằng PAT chuyển sang trạng thái hết hạn khi GitHub từ chối token.

**📄 Tab Spec**

- Tên màn trong danh sách màn hiện tối đa 2 dòng.
- Kéo một dòng của bảng spec thẳng xuống không còn làm mất dòng đó. Ô để trống được tải đúng như khi xoá nội dung ô.

**🧩 Figma Plugin**

- Thông báo chỉ dành cho admin trên trang nguồn hiện ngay trên màn, không còn nằm trong tooltip.

**🤖 MCP và API**

- **`check_drift`, `get_drift_check`** — kiểm tra lệch chạy nền trên server, agent đọc kết quả bằng `get_drift_check` (xem phần lưu ý ở trên).
- **`batchId`** — các tool ghi lên board nhận `batchId`. Gửi cùng một giá trị cho một lần sync thì Lịch sử version gộp cả lần sync thành một nhóm.
- API v1 bỏ trường `status` của màn (xem phần lưu ý ở trên).

## 2026-11-12 {#2026-11-12}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở, đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin.
    - Dự án thuộc tổ chức khác: cài lại plugin bằng file manifest. Xem [Cài plugin bằng file manifest](v2-user-guide.md#install-manifest).
    - Nếu dùng MCP: cập nhật `@momorph/mcp` lên 7.0.0. `ingest_figma` không còn nhận `figmaFrame.id` hoặc `figmaFrame.figmaNodeId` dài đúng 10 ký tự chữ, số, `_`, `-` (ví dụ `login-page`) hoặc dạng `db:<số>`. Hãy đổi sang id có độ dài khác. Frame đã ingest bằng id dạng này sẽ không cập nhật được qua `ingest_figma` nữa.

**🔗 Kết nối Figma: chuyển file giữa các project cần được duyệt**

- **Gửi yêu cầu chuyển (Web)** — khi thêm file Figma đang liên kết với project khác, cần admin của project đang giữ file duyệt. Nếu bạn là admin của cả hai project thì file được chuyển ngay, không cần duyệt. Yêu cầu có thể kèm lý do. Bảng Figma hiện dòng "Chờ duyệt", và bạn huỷ được yêu cầu khi cần.
- **Duyệt hoặc từ chối (Web)** — admin của project đang giữ file nhận thông báo trên chuông, xem yêu cầu và lý do rồi duyệt hoặc từ chối. Admin gửi yêu cầu cũng nhận kết quả trên chuông.
- **Giới hạn số file** — mỗi project có tối đa 3 file Figma. Yêu cầu đang chờ duyệt cũng tính vào 3 file này.

**🕘 Lịch sử version**

- **Gộp dòng (Web)** — một thao tác lặp liền nhau hiện thành một dòng ×N. Các thao tác của AI cách nhau dưới 2 phút gộp thành một dòng.
- **Thêm loại thao tác (Web)** — dán, nhóm, bỏ nhóm và tự động sắp xếp (AI sắp xếp node) giờ hiện trong lịch sử. Các thao tác nhỏ như di chuyển hàng loạt không còn hiện.
- Thao tác của AI agent hiện tên người đã chạy agent. Đã sửa thêm tên filter Web embed, placeholder của dialog đổi tên và badge số mục đang lọc.

**🔗 Kết nối GitHub**

- **Badge cho người xem (Web)** — badge GitHub không còn hiện repo, đường dẫn file và phiên bản cho người xem (viewer). Thành viên và admin vẫn xem như trước.

**📄 Tab Spec**

- **Hiện ảnh nhanh hơn (Web)** — màn có SVG nặng hiện ảnh xem trước trước, rồi mới thay bằng SVG đầy đủ.
- **Giới hạn slide (Web)** — màn thêm slide ghi rõ tối đa 10 slide mỗi màn, và dòng thêm slide trong danh sách slide hiện số slide hiện có (n/10).

**🧩 Figma Plugin**

- **Ảnh frame tự cập nhật** — mỗi lần sync (mở màn, Reload), ảnh frame trên canvas cũng được cập nhật theo thiết kế mới nhất.
- Dòng đã bấm ở tab Unsaved không bị bỏ chọn khi tab tải xong.

**🤖 MCP và API**

- **`get_frame_image`** — trả link ảnh của slide trong màn (PNG hoặc SVG).
- **`upload_html_mock`** — upload một file HTML thành node mock trên canvas.
- **`upsert_node`** — báo `unchanged` khi nội dung gửi lên không đổi gì, và không ghi thêm vào lịch sử.
- **`upload_screen_spec`** — từ chối frame Figma chưa lưu thành màn.

**🔧 Thay đổi khác**

- Undo và redo khi sửa chữ nhiều lần đi từng bước một.
- Node chỉ bị khoá khi một thành viên khác đang sửa node đó, không còn khoá khi người đó chỉ chọn node.

## 2026-11-05 {#2026-11-05}

!!! warning "Sau khi cập nhật, vui lòng"
    - Tải lại trang web đang mở, đóng file Figma rồi mở lại file đó, sau đó mới mở Figma Plugin. Chỉ mở lại plugin thì chưa đủ.
    - Khi kết nối plugin, nhập mã hiện trong plugin vào trình duyệt. Nếu web báo "Cần cập nhật plugin Figma", đóng file Figma rồi mở lại file đó, sau đó mở lại plugin. Xem [Đăng nhập Figma Plugin](v2-user-guide.md#login-plugin).
    - Dự án thuộc tổ chức khác: cài lại plugin bằng file manifest. Xem [Cài plugin bằng file manifest](v2-user-guide.md#install-manifest).

**🕘 Lịch sử version: làm mới giao diện**

- **Panel lịch sử mới (Web)** — gom theo khoảng thời gian, lọc theo page, người sửa và loại thao tác.
- **Tên version (Web)** — có thể đặt tên cho version và mở lại sau này.

**🔗 Kết nối GitHub: xem cập nhật của code ngay trên badge của node**

- **Badge trên node (Web)** — node đã liên kết với file trên GitHub có badge. Khi file đổi sau lần liên kết, badge cho bạn biết.
- **Xem nội dung cập nhật (Web)** — mở badge để xem các commit mới. Xem xong, bạn có thể chuyển mốc so sánh của node sang phiên bản mới nhất.

**🎨 Canvas**

- **Node iframe (Web)** — node nhúng trang web có kích thước lớn hơn, và zoom được trang bên trong.
- **Sticky note (Web)** — đặt sticky note xong là nhập được ngay, không còn phải xoá chữ "Note" có sẵn.

**🧩 Figma Plugin**

- **SVG preview** — upload được file tới 100MB. SVG không đổi thì không upload lại, nên đồng bộ nhanh hơn.
- **Tab Overview** — có giao diện giống tab Overview trên web.

**🤖 MCP và API**

- **Phần tử đang khoá** — phần tử đang khoá trên canvas không bị `repin_source`, `set_source_version`, `ingest_image`, `ingest_figma`, `delete_page` sửa hoặc xoá.
- **Section lồng nhau** — `parentId` nhận section nằm trong section, lồng bao nhiêu tầng cũng được.

**🔧 Thay đổi khác**

- Tạo project mới nhanh hơn.
- Đã sửa một số lỗi nhỏ trên canvas: kéo icon ở comment, toolbar của connector, dialog của filter.
