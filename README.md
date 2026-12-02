# K5-Track1-Day17-AnhHoang — Problem Interview · Case mở: Tóm tắt nhóm chat chưa đọc

## 1. Case đã chọn

**Use case làn mở — Nhắn tin (Zalo / Messenger): Tóm tắt nhóm chat chưa đọc.**

Nhóm **AnhHoang** — danh sách thành viên (họ tên, mã học viên) ở [TEAM.md](TEAM.md).

---

## 2. Problem Hypothesis Brief (Chặng 1)

### 2.1 Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case mở — Nhắn tin: Tóm tắt nhóm chat chưa đọc.

**Solution directive:** Khi người dùng mở một nhóm chat có nhiều tin chưa đọc, trên cùng hiện nút "Tóm tắt". AI dùng các tin chưa đọc, file và ảnh trong nhóm để: (1) tóm tắt các chủ đề chính đã bàn; (2) đánh dấu tin có nhắc tên mình hoặc đang chờ mình trả lời; (3) nhận ra các thông báo có hạn, ví dụ "nộp file trước 9h tối mai"; (4) cho nhảy thẳng tới tin gốc của từng ý.

**Phần mô tả giao diện / tên feature / công nghệ:** nút "Tóm tắt", vị trí "trên cùng", "AI", "nhảy thẳng tới tin gốc", "thêm hạn vào nhắc việc".

**Capability trung tính:** Giúp một người quay lại cuộc trò chuyện nhóm sau một thời gian vắng nhận ra được những gì đòi hỏi mình hành động (trả lời, làm việc, nhớ hạn) mà không phải đọc lại toàn bộ.

### 2.2 Change — Làm lộ chuỗi thay đổi được kỳ vọng

**Solution → user *biết* ngay có gì liên quan tới mình → user *xử lý* (trả lời, làm, ghi hạn) đúng lúc thay vì bỏ sót hoặc đọc hết → Outcome: ít việc / hạn / câu hỏi bị lỡ, nhóm phối hợp trơn tru hơn, user bớt thời gian đọc lại**

1. **Hiểu biết:** user biết trong đống tin chưa đọc có câu hỏi, việc, hạn nào dành cho mình.
2. **Hành vi:** user trả lời / hành động / chuyển hạn vào nơi họ theo dõi việc — và **ngừng** kéo đọc hết (hoặc ngừng bỏ qua cả nhóm).
3. **Kết quả:** giảm số lần trễ hạn, bị nhắc lại, trả lời muộn; giảm thời gian dành cho việc đọc lại.

**Output vs outcome:** bản tóm tắt, danh sách cần trả lời, danh sách hạn là *output* team tạo ra. Việc user có thực sự trả lời đúng hạn, nộp bài đúng hạn là *outcome* team chỉ ảnh hưởng được. Nếu user đọc tóm tắt nhưng vẫn không hành động (ví dụ vẫn quên vì không ghi hạn lại) thì outcome không xảy ra.

### 2.3 Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Thành viên quay lại nhóm (sinh viên trong nhóm lớp / nhóm môn / nhóm đồ án) | Mở nhóm sau vài giờ vắng, cố nắm có gì liên quan tới mình | Bỏ sót câu hỏi, việc, hạn; tốn thời gian đọc lại; lo bị lỡ | Biết nhanh việc của mình, không trễ |
| Người đăng thông báo (lớp trưởng, trưởng nhóm, giảng viên) | Đăng thông báo, hạn nộp, giao việc trong chat | Người khác không đọc → phải nhắc lại nhiều lần, thu bài trễ | Thông báo được nhận đúng, bớt nhắc |
| Người đặt câu hỏi đang chờ trả lời | Hỏi một thành viên cụ thể trong nhóm | Bị "bơ", việc bị tắc chờ câu trả lời | Được trả lời sớm hơn |
| Cả nhóm / người chấm điểm | Phụ thuộc vào phần việc của từng người | Đồ án trễ, chất lượng giảm, mất điểm chung | Phối hợp tốt hơn |

> Người dùng nút "Tóm tắt" (người quay lại) **chưa chắc** là người sở hữu pain chính — có thể pain lớn hơn nằm ở người đăng thông báo hoặc người đang chờ câu trả lời.

**Actor chọn điều tra trước:** sinh viên là thành viên một nhóm chat lớp / môn học / đồ án, quay lại nhóm sau vài giờ vắng.

**Vì sao chọn nhánh này:** đây là người trực tiếp ở trong situation mà directive mô tả; phỏng vấn được ngay trong giờ lab (học viên ngoài nhóm) và có thể nhớ một lần cụ thể trong 7 ngày gần đây. Actor "người đăng thông báo" được giữ lại làm nhánh thay thế nếu evidence cho thấy người quay lại không thực sự thấy đau.

### 2.4 Situation & Job — User đang cố làm gì trong tình huống nào?

Tình huống bắt đầu: vừa tan học / tan làm / ngủ dậy, mở điện thoại thấy nhóm lớp hoặc nhóm đồ án có hàng chục–hàng trăm tin chưa đọc
→ User muốn: biết có việc gì mình phải làm, phải trả lời hoặc hạn nào phải nhớ
→ Hiện tại (giả định): kéo lên từ tin chưa đọc đầu tiên và lướt; xem tin @mention; xem tin ghim; hỏi bạn thân "có gì quan trọng không"
→ Điểm vướng (giả định): tin quan trọng lẫn trong chat xã giao, ảnh, sticker; không biết đọc tới đâu là đủ

**Situation & Job:** Khi vừa mở lại một nhóm chat lớp / đồ án có rất nhiều tin chưa đọc sau vài giờ vắng, sinh viên đang cố nắm xem có việc, câu hỏi hay hạn nào dành cho mình bằng cách kéo lên từ tin chưa đọc đầu tiên và lướt đọc.

**JTBD Hypothesis:** Khi tôi quay lại một nhóm chat đông sau một thời gian không đọc, tôi muốn nắm được điều gì đang chờ tôi làm, trả lời hoặc nhớ hạn, để có thể không bỏ lỡ việc của mình và không bị nhóm coi là thiếu trách nhiệm.

### 2.5 Pain — Viết các cách giải thích cạnh tranh

**Pain Hypothesis A — bỏ sót:** Khi quay lại nhóm chat lớp / đồ án có rất nhiều tin chưa đọc, sinh viên gặp khó khăn trong việc nhận ra câu hỏi, việc được giao và hạn chót dành cho mình vì những tin này bị trộn lẫn trong chat xã giao và không có dấu hiệu nào làm chúng nổi bật, dẫn đến bỏ sót hoặc phản hồi trễ (trễ nộp, bị nhắc lại, bị trách).

**Pain Hypothesis B — tốn công / lo lắng, không bỏ sót:** Khi quay lại nhóm chat có rất nhiều tin chưa đọc, sinh viên gặp khó khăn trong việc biết có cần đọc hay không vì không thể đoán được trong đó có gì quan trọng, nên phải đọc hết "cho chắc", dẫn đến tốn thời gian và mệt mỏi — nhưng hiếm khi thực sự bỏ sót việc gì (vì đã có @mention, tin ghim, LMS, bạn bè nhắc).

**Giả thuyết chọn điều tra trước:** A

**Lý do chọn:** A có hậu quả quan sát được (trễ nộp, bị nhắc, bị trách) nên user dễ kể lại thành một sự kiện cụ thể; và A là giả định rủi ro nhất của directive — nếu user không bao giờ thực sự bỏ sót gì, phần "đánh dấu tin cần trả lời" và "nhận ra hạn" mất phần lớn giá trị và nhóm cần chuyển sang B hoặc C.

### 2.6 Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Situation có thật | Kể được một lần cụ thể trong 7 ngày qua: nhóm nào, bao nhiêu tin, đang ở đâu | Chỉ nói chung "hay bị vậy", không nhớ được lần nào; hoặc nhóm ít tin |
| Pain có ý nghĩa | Kể được lần bỏ sót / trả lời trễ một câu hỏi, việc, hạn nằm trong chat | "Chưa bao giờ bị lỡ", hoặc lỡ nhưng "không sao" |
| Workaround tồn tại | Mô tả cách riêng: search tên mình, chụp màn hình hạn, ghi vào lịch, nhắn riêng hỏi bạn — kèm công sức bỏ ra | Không làm gì đặc biệt mà vẫn ổn; @mention / ghim là đủ |
| Consequence tồn tại | Hậu quả cụ thể: trễ nộp, mất điểm, bị nhắc trước nhóm, phải xin lỗi, phải làm gấp | Hậu quả chỉ là "hơi phiền" |
| Pattern có lặp | Xảy ra nhiều lần / tuần; lần gần nhất trước đó cũng nhớ được | Chỉ xảy ra một lần, trong dịp đặc biệt |

### 2.7 Chốt Problem Hypothesis và park solution

**Problem Hypothesis mang sang Chặng 2:** Sinh viên quay lại nhóm chat lớp / đồ án sau vài giờ vắng thường gặp rất nhiều tin chưa đọc, trong đó câu hỏi, việc được giao và hạn chót dành cho họ bị lẫn trong chat xã giao; vì không nhận ra kịp, họ đã từng bỏ sót hoặc phản hồi trễ và chịu hậu quả cụ thể (trễ nộp, bị nhắc, bị trách).

**Điều gì phải đúng để giả thuyết đứng vững:**
- Thông tin cần hành động (câu hỏi, việc, hạn) thực sự được truyền đạt **trong chat**, không chỉ ở LMS / email.
- User từng thực sự bỏ sót và **có hậu quả** đủ để họ nhớ.
- Workaround hiện tại (@mention, ghim, search, hỏi bạn) **không** đủ để ngăn bỏ sót.
- Tình huống lặp lại thường xuyên (nhiều lần mỗi tuần).

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Phần lớn interviewee không kể được lần nào bỏ sót có hậu quả → chuyển sang Pain B.
- User nói họ bỏ qua / đánh dấu đã đọc mà không có hậu quả → pain yếu.
- Hạn và việc quan trọng luôn có ở kênh khác (LMS, email, tin ghim) → chat không phải nơi pain xảy ra.
- Người kể về hậu quả chủ yếu là người đăng thông báo → đổi actor sang nhánh C.

**Solution Parking Lot**

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Tóm tắt tin chưa đọc theo chủ đề, đánh dấu tin cần mình trả lời (directive gốc) | AI |
| 2 | Tự trích hạn chót từ tin nhắn, file, ảnh và đưa vào lịch / nhắc việc | AI |
| 3 | Tách kênh "Thông báo" riêng chỉ admin đăng, khác với kênh chat chung | Không AI |
| 4 | Quy ước nhóm: mọi hạn / giao việc đăng theo mẫu cố định và ghim lại | Không AI |
| 5 | Bộ lọc "chỉ xem tin @mình, tin trả lời mình và tin của admin" | Không AI |
| 6 | Lớp trưởng gửi bản điểm tin cuối ngày | Không AI |
---

## 3. Conversation Guide (Chặng 2 — bản nhóm đã dùng để phỏng vấn, đã sửa ở Chặng 4)

> Chỗ sửa sau phỏng vấn đánh dấu **[v2]**, lý do ở bảng "Thay đổi sau phỏng vấn" (tổng hợp từ cả 3 cuộc phỏng vấn: Hoàng, Trung, Đức).

### Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|
| 1. Lần gần nhất gặp nhiều tin chưa đọc, user **thực sự đã làm gì** | Trình tự hành động cụ thể, thời gian bỏ ra, đọc tới đâu thì dừng | User bỏ qua / đánh dấu đã đọc mà không đọc và thấy ổn |
| 2. ⚠️ *(câu "đáng sợ")* User **đã từng bỏ sót** câu hỏi, việc, hạn nằm trong chat chưa — **hậu quả** là gì | Một sự kiện cụ thể: cái gì bị lỡ, phát hiện ra thế nào, hậu quả | Không có lần nào, hoặc lỡ nhưng không có hậu quả → Pain A yếu, xem lại B / C |
| 3. User đang **xoay xở bằng cách nào** và cách đó có đủ không | Workaround cụ thể + công sức; lần gần nhất workaround thất bại | @mention / ghim / hỏi bạn đã giải quyết đủ |

### Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **mở một nhóm chat học tập hoặc công việc có rất nhiều tin chưa đọc (khoảng 50 tin trở lên) và phải kéo lên đọc lại** trong vòng **7** ngày gần đây.

**Recruitment check:** "Trong 7 ngày qua, bạn có lần nào mở một nhóm chat lớp hoặc nhóm làm việc mà thấy rất nhiều tin chưa đọc không? Khoảng bao nhiêu tin?" — chỉ dùng để tuyển đúng người, không tính là evidence chính. **[v2]** Không nhắc sẵn tên app cụ thể (ví dụ "Zalo") trước khi họ tự nêu; sau khi họ trả lời "có", **bắt buộc hỏi tiếp "Khoảng bao nhiêu tin?"** để kiểm tra mốc 50+, rồi chuyển **ngay** sang story opener — không hỏi thêm câu có/không kiểu "bạn có kéo lên đọc lại không?".

### Lời mở đầu

"Mình đang tìm hiểu cách mọi người theo dõi các nhóm chat đông người trong học tập và công việc. Không có câu trả lời đúng hay sai, mình cũng không giới thiệu sản phẩm nào cả — mình chỉ muốn nghe về những lần cụ thể đã xảy ra với bạn. Mình xin phép ghi âm để nghe lại, bản ghi chỉ dùng cho bài học, chỉ giảng viên và trợ giảng nghe, không chia sẻ công khai. Bạn đồng ý không?"

**[v2]** Sau khi bấm ghi, hỏi lại **ngay ở đầu bản ghi** (không nhảy thẳng vào câu hỏi sàng lọc): "Mình đã bắt đầu ghi âm, bạn xác nhận đồng ý cho ghi âm để phục vụ bài học nhé?" — chờ họ nói "đồng ý" thành lời.

### Story opener

"Kể mình nghe về **lần gần nhất** bạn mở một nhóm chat và thấy rất nhiều tin chưa đọc?"

**[v2]** Nếu họ nói đang ở nhiều nhóm cùng lúc: "Lần gần nhất bạn mở điện thoại thấy nhiều nhóm cùng có tin chưa đọc, bạn mở nhóm nào trước? Vì sao?" · **[v2]** Nếu họ mở đầu bằng cách nói chung ("ví dụ như…", "cũng có những khoảng thời gian…"): neo ngay lại: "Lần gần nhất đúng hôm nào? Lúc đó là nhóm nào, khoảng bao nhiêu tin?"

### Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. User thực sự đã làm gì | "Lúc mở nhóm ra, bạn làm gì đầu tiên? Rồi sao nữa?" · "Bạn đọc tới đâu thì dừng, vì sao dừng ở đó?" · **[v2]** "Lần đó bạn đã làm gì để tìm lại những gì mình lỡ? Mất bao lâu?" *(**[v2]** không dùng cụm "bình thường thì…"; luôn neo bằng "lần đó…")* |
| 2. Đã từng bỏ sót, hậu quả | "Có lần nào bạn biết muộn một việc, một câu hỏi hay một hạn nộp vì nó nằm trong nhóm chat không? Kể lần gần nhất." · "Bạn phát hiện ra bằng cách nào? Chuyện đó dẫn tới điều gì?" · **[v2] Bắt buộc hỏi** ngay khi user tự nhắc "bị miss / bị lỡ": "Kể mình nghe lần gần nhất bạn bị lỡ một thông báo quan trọng. Chuyện đó dẫn tới điều gì?" · **[v2]** "Lần gần nhất bạn bị tag mà chưa đọc kịp, sau đó chuyện gì xảy ra?" · **[v2]** Khi user kể xong một lần bị lỡ, **chưa chuyển sang hỏi thay đổi thói quen** trước khi làm rõ: "Chuyện đó xảy ra đúng hôm nào? Chuyện đó dẫn tới điều gì? Tin đó nằm ở đâu trong nhóm, có tag bạn không, có gửi thêm ở kênh nào khác (Outlook / email / LMS) không? Bạn phát hiện ra lúc nào, bằng cách nào? Ai bị ảnh hưởng?" |
| 3. Workaround | "Lần gần nhất thấy có hạn nộp trong chat, bạn đã làm gì với thông tin đó?" *(**[v2]** không bỏ qua câu này khi chỉ hỏi tìm file cũ)* · "Khi cần tìm lại một tin hay file cũ trong nhóm, lần gần nhất bạn làm thế nào?" |

### Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Trước lần đó, lần gần nhất chuyện tương tự xảy ra là khi nào?" — **[v2]** dùng câu này thay cho cả câu ước lượng tần suất ("bao nhiêu lần một ngày") lẫn câu có/không ("bạn có hay gặp chuyện tương tự không?")
- **[v2]** Khi user nói không đọc / không dám đọc một nhóm: "Lần đó bạn đã làm gì với nhóm đó?" — không đoán hộ hành vi ("bạn tích đánh dấu đã đọc đúng không?")
- **[v2]** Khi hỏi hậu quả: chỉ hỏi "Chuyện đó dẫn tới điều gì?" — không gợi ý sẵn đáp án ("bị phạt hay là…")

**Ba phản xạ khi data bắt đầu lệch**

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi hỏi "Lần đó bạn đã làm gì?" |
| Câu chung chung / lời hứa tương lai ("thường thì…", "ví dụ như…", "chắc mình sẽ…") | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request ("giá mà có cái tự tóm tắt…") | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" → ghi vào Solution Parking Lot |

### Kết thúc

- "Có điều gì về chuyện theo dõi nhóm chat mà mình chưa hỏi nhưng bạn nghĩ mình nên biết?"
- **[v2]** "Tuần sau nhóm mình có thể nhờ bạn khoảng 15 phút nữa. Mình xin **số điện thoại hoặc Zalo** của bạn được không?" — sau khi họ đồng ý, hỏi và ghi lại **SĐT / Zalo** ngay (không chỉ hỏi tên) *(ghi vào `interview/<MHV>-notes.md` — cần cho lab ngày 19)*

**Tự rà soát (Chặng 2)**
- [x] Không câu nào làm lộ solution (không có AI, tóm tắt, tính năng, "nếu có…")
- [x] Không hỏi ý kiến hay dự đoán tương lai
- [x] Story opener neo vào "lần gần nhất"
- [x] Ba câu hỏi chính nối với Big 3
- [x] Có câu hỏi có thể làm giả thuyết yếu đi (Big 3 #2)
- [x] Interviewee đã qua recruitment check (2A202603366: Nguyễn Việt Hưng · 2A202603826: Nhài · 2A202604096: Đặng Minh Thu)
- [x] Mỗi thành viên biết mình phỏng vấn ai

### Thay đổi sau phỏng vấn (Chặng 4)

| Câu cũ | Câu mới | Vì sao (dẫn chứng từ bản ghi: phút, chuyện gì xảy ra) |
|---|---|---|
| Hỏi câu có/không sau sàng lọc: "Những lúc bạn miss tin nhắn thì bạn có kéo lên để đọc lại không?" | Bỏ câu này; vào thẳng story opener "lần gần nhất…" (Tiêu chí tuyển người) | 2A202603366, 00:40–00:53: câu hỏi chung, có/không → Hưng trả lời "Thường thì…", không ra được một lần cụ thể nào |
| *(không có)* — để tuỳ interviewer đào sâu | Bắt buộc hỏi "Kể lần gần nhất bạn bị lỡ một thông báo quan trọng. Chuyện đó dẫn tới điều gì?" khi user tự nhắc bị lỡ (Big 3 Questions #2) | 2A202603366, 00:35: Hưng nói "khá là nhiều lần" bị lỡ thông báo quan trọng nhưng không được hỏi tiếp → cả cuộc không có dữ kiện về hậu quả, Big 3 #2 bỏ trống |
| "Bạn mất khoảng bao lâu để lọc lại được những tin nhắn quan trọng?" | "Lần đó bạn đã làm gì để tìm lại những gì mình lỡ? Mất bao lâu?" (Big 3 Questions #1) | 2A202603366, 01:17: câu cũ mặc định user có "lọc tin quan trọng" → dẫn dắt |
| *(không có)* | "Lần gần nhất bạn bị tag mà chưa đọc kịp, sau đó chuyện gì xảy ra?" (Big 3 Questions #2) | 2A202603366, 02:02: Hưng thấy bị tag nhưng chưa đọc lại — tín hiệu không được đào |
| *(không có)* — guide chỉ nói về một nhóm | Thêm câu về nhiều nhóm: "mở nhóm nào trước, vì sao?" (Story opener) | 2A202603366, 00:24: khó khăn đầu tiên Hưng nêu là quá nhiều nhóm, không biết mở nhóm nào — nhánh pain mới chưa có trong guide |
| "Mình ghi âm cuộc hội thoại này nha" → "Mình ghi âm để thực hiện một bài lab" (lúc phỏng vấn) | Lời mở đầu nói rõ phạm vi bản ghi + hỏi xác nhận đồng ý trong bản ghi (Lời mở đầu) | 2A202603366, 00:07–00:16: Hưng phải hỏi lại "Bạn muốn ghi âm làm gì nhỉ?"; consent chỉ là "Ok ok", chưa nói bản ghi không công khai |
| "Cho mình xin thông tin tên của bạn" | Xin số điện thoại / Zalo (Kết thúc) | 2A202603366, 03:10–03:25: chỉ xin được tên + mã sinh viên, không có cách liên lạc cho lab ngày 19 |
| *(không có)* — chỉ hỏi "Bạn phát hiện ra bằng cách nào? Chuyện đó dẫn tới điều gì?" | Thêm câu đào tiếp sau khi user kể một lần bị lỡ: tin nằm ở đâu, có tag không, phát hiện lúc nào, ai bị ảnh hưởng (Big 3 Questions #2) | 2A202604096, 02:25–02:56: Thu kể bị lỡ việc được giao buổi sáng, timeline chậm, báo cáo thiếu thông tin — nhưng không được hỏi tin đó có tag không, nên không biết lỡ vì tin bị lẫn trong chat hay chỉ vì đang ngủ (Pain A vẫn chưa rõ) |
| "Kiểu như bị phạt hay là / Như thế nào" (lúc phỏng vấn) | Chỉ hỏi "Chuyện đó dẫn tới điều gì?" (Probe bank) | 2A202604096, 02:45–02:50: interviewer gợi ý sẵn đáp án "bị phạt" |
| "Bạn thử ước lượng cái tần suất mà bạn miss tin nhắn là khoảng bao lần một tuần / một ngày" (lúc phỏng vấn) | "Trước lần đó, lần gần nhất chuyện tương tự xảy ra là khi nào?" (Probe bank) | 2A202604096, 04:14–04:37: câu hỏi ước lượng → Thu trả lời chung chung, "nó còn phụ thuộc vào…", con số nghe không rõ, không ra sự kiện nào |
| "Bạn hay là tích một phát là đánh dấu đã đọc hết đúng không" (lúc phỏng vấn) | "Lần đó bạn đã làm gì với nhóm đó?" (Probe bank) | 2A202604096, 05:19–05:23: Thu vừa nói nhóm 900 mấy tin không dám đọc — tín hiệu trái giả thuyết, nhưng interviewer đoán hộ hành vi bằng câu có/không thay vì để Thu kể |
| Vào thẳng câu "khi mở Zalo lên…", không có lời mở đầu & consent trong bản ghi; sau khi user đáp "Có" không hỏi số lượng tin (lúc phỏng vấn) | Bắt buộc có lời mở đầu + xác nhận đồng ý ghi âm ngay đầu bản ghi; không nhắc sẵn tên app; hỏi tiếp "Khoảng bao nhiêu tin?" sau khi user đáp "Có" (Tiêu chí tuyển người & Lời mở đầu) | 2A202603826, 00:00–00:15: file bắt đầu thẳng vào câu hỏi có chữ "Zalo", thiếu consent trong bản ghi và chưa kiểm tra được mốc 50+ tin |
| Hỏi bằng cụm "bình thường thì…" ("bình thường thì em sẽ mất khoảng bao lâu…", "bình thường thì trong đống tin đó…") và không neo khi user nói "ví dụ như…" (lúc phỏng vấn) | Luôn dùng "lần đó…"; khi user mở đầu bằng "ví dụ như…", kéo ngay về đúng một lần cụ thể (Story opener & Big 3 Questions #1) | 2A202603826, 01:01–02:02: Nhài trả lời chung bằng "ví dụ như… cũng có những khoảng thời gian…", Trung tiếp tục hỏi "bình thường thì…" → chỉ thu được ước lượng chung ("cũng tùy lượng… 10–15 phút"), thiếu bối cảnh cụ thể |
| Sau khi user kể bị lỡ lịch, chuyển thẳng sang "sau đó thì em có thay đổi cái cách theo dõi nhóm không?" (lúc phỏng vấn) | Bắt buộc hỏi hậu quả, xác nhận sự kiện thật (hôm nào) và kiểm tra đa kênh (Outlook/email/LMS vs chat, đăng đêm muộn hay bị trôi) trước khi hỏi thay đổi thói quen (Big 3 Questions #2) | 2A202603826, 02:44–03:36: Nhài kể chưa kịp check Outlook và lab coach nhắc trên Zalo lúc ~11h đêm khi đã ngủ nên lỡ lịch (vẫn xen từ "ví dụ / chẳng hạn"), nhưng không được hỏi hậu quả và không rõ có bị trôi tin trong chat không → Pain A vẫn chưa kiểm chứng được |
| "Thế trước lần đó thì các lần gần nhất thì em có hay gặp cái chuyện tương tự xảy ra như vậy không?" (lúc phỏng vấn) | "Trước lần đó, lần gần nhất chuyện tương tự xảy ra là khi nào?" (Probe bank) | 2A202603826, 03:54–04:12: câu đóng có/không hỏi tần suất chung → Nhài chỉ đáp "khá là thường xuyên", không ra thêm sự kiện cụ thể nào |
| Xin cách liên lạc → user đồng ý → chỉ hỏi "Thế em tên là gì nhỉ?" rồi kết thúc (lúc phỏng vấn) | Sau khi user đồng ý, hỏi và ghi rõ SĐT / Zalo ngay trong ghi chép; không bỏ sót câu xử lý hạn nộp ở Big 3 #3 (Big 3 #3 & Kết thúc) | 2A202603826, 04:12–04:30 & 05:17–05:32: mới hỏi tìm file cũ (bỏ qua cách xử lý hạn nộp); cuối buổi mới ghi nhận tên "Nhài", chưa có SĐT/Zalo trong bản ghi cho lab ngày 19 |

---

## 4. Insight Summary

> Gom từ đủ 3 cuộc phỏng vấn: **2A202603366** (Hoàng phỏng vấn Nguyễn Việt Hưng — P1), **2A202603826** (Trung phỏng vấn Nhài — P2) và **2A202604096** (Đức phỏng vấn Đặng Minh Thu — P3). Quote của Hưng lấy từ bản chữ đã được Hoàng nghe lại và sửa; quote của Nhài lấy nguyên văn từ bản bóc băng `2A202603826-transcript.md` (AI nghe đối chiếu theo từng đoạn 15 giây, cần Trung tự nghe lại xác nhận); quote của Thu lấy nguyên văn từ bản bóc băng tự động `2A202604096-transcript.md` (có thể còn lỗi nhận dạng).

### Bảng gom insight

> Cột "Người dùng đã nói hoặc làm gì" chỉ ghi điều đã xảy ra, nguyên văn từ transcript (dấu " / " là chỗ xuống dòng trong transcript). Cột "Nhóm hiểu" là suy đoán của nhóm.

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm |
|---|---|---|---|
| Nguyễn Huy Hoàng (phỏng vấn Hưng) | "Thật ra thì ngày nào mình cũng gặp phải vì mình có quá nhiều nhóm chat và mình loay hoay mình không biết mở thông tin ở nhóm nào" (00:24) | Khó khăn bắt đầu **trước** khi mở một nhóm cụ thể: phải chọn nhóm nào giữa quá nhiều nhóm | Situation: **ủng hộ**. Nằm ngoài giả thuyết ban đầu (nhánh mới: ưu tiên giữa nhiều nhóm) |
| Nguyễn Huy Hoàng (phỏng vấn Hưng) | "À không, 15 phút trong cái phiên đó để mình tìm kiếm lại những cái thông tin mà mình đã bỏ lỡ" (01:42) | Tìm lại thông tin đã lỡ tốn công đáng kể mỗi lần | Pain B (tốn công): **ủng hộ** |
| Trương Anh Đức (phỏng vấn Thu) | "Hôm đấy là buổi chiều / Thì mình cũng buồn ngủ" (02:26–02:28) · "Thì mình thấy là tin nhắn của mình bị miss / Buổi sáng có người giao việc cho mình" (02:32–02:33) | Có lỡ một việc được giao trong chat, nhưng lúc đó Thu đang ngủ; chưa biết tin có bị lẫn giữa nhiều tin hay không | Pain A (bỏ sót vì tin bị lẫn): **chưa rõ** |
| Trương Anh Đức (phỏng vấn Thu) | "Mình cũng hay vào / Mấy cái nhóm / … / Mess / Bạn vào / Build phase / Nhưng mà kiểu / Đợt này / Mình bận quá / Mình không xem được" (05:06–05:11) · "900 mấy tin nhắn / Thì mình cũng không dám đọc / Tại vì / Mở ra / Mình cũng chả hiểu gì" (05:14–05:18) | Khi quá nhiều tin, user bỏ hẳn không đọc — kể cả một **nhóm học tập** (nhóm build phase trên Messenger), không chỉ nhóm vui chơi | Pain B: **ủng hộ**. Trái với giả định trong Situation & Job là user sẽ kéo lên đọc lại |
| Nguyễn Hoàng Trung (phỏng vấn Nhài) | "em nhận ra nó bằng cách phải đọc kỹ những cái tin nhắn đấy và em nghĩ là những cái đấy khiến em khá mất thời gian khi phải sàng lọc như thế" (02:16) | Tin cần biết là thông báo chung, không tag riêng, nên phải đọc kỹ từng tin để lọc | Pain B: **ủng hộ**. `@tag` không đủ (workaround không đủ: ủng hộ) |
| Nguyễn Hoàng Trung (phỏng vấn Nhài) | "Ví dụ như tối nay các anh tầm 11 giờ các anh mới post cái thông báo đấy thì lúc ấy em đã đi ngủ rồi chẳng hạn, thế mai em mới check thì mới biết là cái lịch mà em cần phải tham gia ấy nó đã bị miss đi rồi." (03:12) | Có lỡ lịch, nhưng nguyên nhân gắn với giờ đăng muộn và kênh gốc Outlook, chưa chắc do tin bị trôi trong chat | Pain A: **chưa rõ** |

### Bảng tổng hợp theo chủ đề

| | Hưng (2A202603366) | Thu (2A202604096) | Nhài (2A202603826) |
|---|---|---|---|
| Situation | Gặp nhiều tin chưa đọc "ngày nào", vì ở quá nhiều nhóm (00:24) | Sáng hôm phỏng vấn, học xong, ~2 tiếng không xem → 50 mấy tin trong nhóm khóa học (01:20–01:29) | Nhóm học chương trình AI Thực Chiến trên Zalo; các bạn hỏi đáp quá nhiều khiến bị miss tin và "không control được cái nội dung trước đấy" (01:01–01:35) — mô tả chung, chưa có mốc ngày/số tin cụ thể |
| Đã thực sự làm gì | "Thường" kéo lên đọc lại, bỏ qua đoạn không quan trọng (00:44–00:53) — mô tả chung, không có lần cụ thể | Lướt lên đọc từ đầu (01:34); tìm tin có tag mình (01:53–02:03) | Xếp nhóm vui chơi/hẹn hò sau nhóm công việc, rà soát kỹ nhóm làm việc (00:22–00:53); đọc kỹ từng tin để tự sàng lọc thông báo chung ảnh hưởng quyền lợi khỏi tin không dành cho mình (02:04–02:30) |
| Bỏ sót / hậu quả | Nói "nhiều lần" bị lỡ thông báo quan trọng (00:35) — **không có sự kiện, không có hậu quả** | Ngủ chiều, dậy mới thấy việc được giao buổi sáng, đã quá thời gian → timeline chậm, báo cáo thiếu thông tin (02:25–02:56) | Chưa kịp check Outlook (hạn gắt), lab coach nhắc trên nhóm Zalo ~11h đêm khi đã đi ngủ, hôm sau check thì đã lỡ lịch cần tham gia (02:44–03:30); nói miss tin xảy ra "khá là thường xuyên" (04:01–04:12) — **chưa có dữ kiện hậu quả cụ thể** |
| Chi phí thời gian | ~15 phút mỗi phiên tìm lại thông tin (01:32–01:54) | "mất nhiều thời gian" vì phải lướt đọc (01:42–01:44); tìm file cũ ~1 tuần "mất thời gian thật" (03:56–04:01) | ~10–15 phút đọc lại tin chưa đọc tùy lượng và tần suất vào Zalo (01:44–01:55); đọc kỹ sàng lọc "khá mất thời gian" (02:23–02:30, 05:03–05:10); tìm file cũ mất ~5 phút (04:20–04:30) |
| Workaround | Tắt thông báo sau 11 giờ tối; việc gấp thì người khác gọi điện (02:23) | Dựa vào tag; lưu tin có hạn nộp trong Zalo (03:27–03:37); đưa file lên Drive + ghim (04:05–04:08); tự check deadline trước khi làm (03:04–03:13) | Phân tầng ưu tiên nhóm công việc trước nhóm vui chơi (00:22–00:53); đọc kỹ thủ công để sàng lọc (02:16–02:30); sau lần bị lỡ thì vào app nhiều hơn để follow sát từng lượt nhắn — càng mất thời gian hơn (03:36–03:54); vào mục file tìm tài liệu cũ (04:20–04:30) |
| Tín hiệu bất ngờ | Khó nhất là **không biết mở nhóm nào** khi có quá nhiều nhóm (00:24) | Nhóm build phase trên Messenger có 900 mấy tin thì **không đọc luôn**, dù là nhóm học tập (05:06–05:18) | Tin quan trọng là **thông báo chung** ảnh hưởng quyền lợi bị "đảo lộn nhau" với tin khác nên không dựa vào `@tag` (02:04–02:30, 04:50–05:10); lần lỡ lịch liên quan **đa kênh Outlook + Zalo** và đăng lúc **11h đêm** (02:44–03:30) |

### Insight

**Insight 1 — Đọc và sàng lọc lại nhóm đông tốn công rõ rệt (10–15 phút/phiên); khi quá nhiều tin, user bỏ không đọc hoặc buộc phải vào app liên tục càng tốn thời gian hơn.** *(3/3 người đều nêu)*
- Hưng: ~15 phút mỗi phiên để tìm lại thông tin đã lỡ (01:32–01:54).
- Nhài: *"chắc cũng phải đâu đấy tầm mất khoảng 15 phút, 10–15 phút gì đấy"* (01:44–01:55) · sau khi bị lỡ lịch thì *"vào app nhiều hơn và phải follow theo cái lượt người ta nhắn và các bạn cũng nhắn, tức là nó sẽ mất thời gian của em hơn"* (03:36–03:54); tìm lại một file cũ mất ~5 phút (04:20–04:30).
- Thu: *"Mình cứ lướt lên để đọc từ đầu"* (01:34) · *"Mình nghĩ là có chứ / Tại vì là mình cứ phải lướt lên để đọc"* (01:42–01:44) · với nhóm build phase trên Messenger (05:06–05:11): *"Có hiện tận / 900 mấy tin nhắn / Thì mình cũng không dám đọc / Tại vì / Mở ra / Mình cũng chả hiểu gì"* (05:14–05:18).

**Insight 2 — Bỏ sót có xảy ra (2/3 kể được tình huống), nhưng chưa chứng minh được nguyên nhân là do tin bị lẫn trong chat hay do user đang ngủ / thông báo đăng sát giờ từ nhiều kênh.**
- Thu: *"Thì mình thấy là tin nhắn của mình bị miss / Buổi sáng có người giao việc cho mình"* (02:32–02:33) · *"Cái timeline của tin / Nó sẽ bị chậm lên / Đi rất là nhiều / Và đến lúc mà báo cáo / Mình thật đi tin nó không đủ"* (02:52–02:56). Lần đó Thu đang ngủ chiều; chưa hỏi tin có tag không.
- Nhài: thông tin nhà trường cập nhật trên Outlook với hạn gắt, lab coach nhắc trên nhóm Zalo lúc ~11h đêm khi Nhài đã đi ngủ → *"thế mai em mới check thì mới biết là cái lịch mà em cần phải tham gia ấy nó đã bị miss đi rồi"* (02:44–03:30). Chưa hỏi hậu quả cụ thể và chưa rõ tin trên Zalo có bị trôi lẫn nhiều chat không.
- Hưng: *"mình khá là nhiều lần mình bị miss tin nhắn hoặc là thông báo quan trọng"* (00:35) — nhưng không kể được lần nào, không có hậu quả.

**Insight 3 — Nhiều thông tin cần hành động trong nhóm học tập là *thông báo chung* ảnh hưởng quyền lợi (không tag riêng cá nhân) bị trộn lẫn với hỏi đáp — nên `@tag` không bao phủ hết.**
- Nhài: *"các cái tin đấy là những cái thông báo chung có ảnh hưởng đến những cái mà quyền lợi của bản thân em… và cũng có những tin nhắn không dành cho em, thì em nhận ra nó bằng cách phải đọc kỹ những cái tin nhắn đấy và em nghĩ là những cái đấy khiến em khá mất thời gian khi phải sàng lọc như thế"* (02:04–02:30) · *"có những tin nhắn không phải là dành riêng cho mình, nhưng mà có những tin nhắn nó ảnh hưởng đến quyền lợi của mình và nó bị đảo lộn nhau"* (04:50–05:03).
- Đối chiếu: Thu và Hưng có dựa vào tag để phát hiện tin liên quan trực tiếp (Thu 01:53; Hưng 02:02), nhưng với thông báo chung như Nhài nêu, user không thể chỉ lọc theo `@mention`.

**Insight 4 — Một phần pain nằm *trước* khi mở một nhóm cụ thể: quá nhiều nhóm, user phải tự phân tầng ưu tiên hoặc bỏ qua hẳn nhóm ít quan trọng.** *(rõ ở Hưng và Nhài; ở Thu chưa rõ)*
- Hưng: *"Thật ra thì ngày nào mình cũng gặp phải vì mình có quá nhiều nhóm chat và mình loay hoay mình không biết mở thông tin ở nhóm nào"* (00:24) · *"mình đang có quá nhiều cái nhóm cho nên là việc hạn chế thì mình chưa tìm ra cách nào"* (02:46).
- Nhài tự phân tầng: *"những cái nhóm group chat về hẹn hò chơi bời thì em sẽ luôn check thông tin sau những cái nhóm làm việc. Và những cái thông tin ở những cái nhóm làm việc thì em sẽ phải rà soát thật kỹ lưỡng để không bị miss tin nhắn nào"* (00:36–00:53).
- Thu: nói tập trung vào nhóm khóa học (01:00–01:08), nhưng nhóm bị bỏ qua hẳn (900 mấy tin) lại là nhóm build phase trên Messenger — cũng là nhóm học tập (05:06–05:18). Đây là bỏ qua vì quá tải, không phải tự phân tầng nhóm ít quan trọng → ủng hộ Insight 1 hơn là Insight 4.

### Giả thuyết: ủng hộ / bác bỏ / chưa rõ

| Giả thuyết | Kết luận | Vì sao |
|---|---|---|
| Situation có thật và lặp lại | **Được ủng hộ (3/3)** | Cả 3 đều gặp nhiều tin chưa đọc trong nhóm học tập / khóa học, chủ yếu trên Zalo và cả Messenger: Hưng "ngày nào" (00:24), Thu sáng hôm phỏng vấn ~50 mấy tin (01:20) và nhóm build phase trên Messenger 900 mấy tin (05:06–05:18), Nhài gặp thường xuyên trong nhóm AI Thực Chiến và các group khác (01:01–01:35, 04:01–04:12) |
| Pain A — bỏ sót câu hỏi / việc / hạn, có hậu quả | **Chưa rõ** | 2/3 kể tình huống bị lỡ việc / lịch (Thu 02:25–02:56; Nhài 02:44–03:30), nhưng mới 1 người có hậu quả cụ thể (Thu); cả 2 lần đều gắn với việc đang ngủ / thông báo đăng đêm muộn (~11h đêm) và ở Nhài còn có kênh gốc là Outlook — chưa chứng minh được nguyên nhân chính là tin bị lẫn trong chat; Hưng chưa có sự kiện và hậu quả |
| Pain B — tốn công / phải đọc kỹ sàng lọc | **Được ủng hộ mạnh (3/3)** | Hưng ~15 phút mỗi phiên (01:32–01:54); Thu lướt đọc từ đầu tốn thời gian (01:34–01:44); Nhài ~10–15 phút đọc lại, phải đọc kỹ sàng lọc thông báo chung bị "đảo lộn nhau" (01:44–02:30, 04:50–05:10) và tăng tần suất vào app càng tốn thời gian hơn (03:36–03:54) |
| Workaround hiện tại không đủ | **Có xu hướng được ủng hộ, cần kiểm chứng thêm** | Hưng "chưa tìm ra cách nào" với quá nhiều nhóm (02:46); Thu dùng tag + lưu tin Zalo + Drive/ghim vẫn bị lỡ việc (02:32); Nhài phân tầng nhóm + đọc kỹ thủ công + vào app nhiều hơn nhưng vẫn bị miss "khá là thường xuyên" (04:01–04:12) và `@tag` không bao phủ thông báo chung (02:04–02:30). Tuy nhiên vẫn cần kiểm tra cụ thể vai trò của tag/ghim trong đúng các lần bị lỡ |
| Nhánh C — pain chính ở người đăng thông báo | **Chưa kiểm tra** | Chưa phỏng vấn ai ở vai trò lớp trưởng / trưởng nhóm / lab coach |
| Nhánh mới — ưu tiên giữa quá nhiều nhóm | **Có tín hiệu lặp (2/3)** | Hưng nêu trực tiếp là khó khăn lớn nhất (00:24); Nhài tự phân tầng nhóm làm việc trước nhóm vui chơi (00:22–00:53). Thu bỏ nhóm build phase 900 tin trên Messenger vì quá tải, dù là nhóm học tập (05:06–05:18) — không tính là tự phân tầng |
| Nhánh mới — phân mảnh đa kênh (Outlook + Zalo) & thông báo chung | **Tín hiệu mới (1/3)** | Nhài nêu thông báo gốc nằm trên Outlook với hạn gắt, lab coach nhắc lại trên Zalo (02:44–03:30) và tin quan trọng là thông báo chung không tag riêng (02:04–02:30) — cần kiểm tra xem có phổ biến không |

### Ẩn số còn lại

- Trong các lần bị lỡ việc / hạn / lịch, tin đó **có tag user không**, **có bị trôi lẫn trong nhiều tin chat không**, hay chỉ bị lỡ vì **user đang ngủ / thông báo đăng sát giờ (11h đêm)**? → quyết định pain cốt lõi là "tin bị lẫn" hay "thời điểm thông báo / không mở app kịp".
- **Hậu quả thực tế** của các lần bị lỡ thông báo ở Hưng ("nhiều lần") và Nhài (lỡ lịch tham gia khóa học) là gì?
- Tần suất bị lỡ đo bằng **sự kiện cụ thể** (lần gần nhất, lần trước đó), thay cho ước lượng chung ("khá thường xuyên", "ngày nào").
- Tỷ lệ thông báo/hạn quan trọng nằm **độc lập trong chat** so với có sẵn ở kênh khác (**Outlook**, LMS, email, gọi điện) như Nhài và Hưng đề cập — nếu kênh gốc đã có Outlook/email thì chat đóng vai trò gì?
- Người đăng thông báo (lớp trưởng, trưởng nhóm, lab coach) có phải nhắc lại nhiều lần không (nhánh C)?
- Cả 3 người đã phỏng vấn đều là học viên trong cùng khóa học AI Thực Chiến → ở đợt phỏng vấn thật cần mở rộng sang người ngoài khóa (nhóm đồ án, nhóm làm việc khác) để tránh lệch mẫu.

---

## 5. Reflection (mỗi thành viên tự viết sau khi nghe lại bản ghi)

### Nguyễn Huy Hoàng — 2A202603366

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**

Giả định ban đầu thiên về việc người dùng gặp khó khi đọc tin trong một nhóm chat, nhưng qua buổi phỏng vấn xuất hiện một nhánh vấn đề rất rõ: người dùng có quá nhiều nhóm (nhất là nhóm bài lab cá nhân, build phase trong 7 ngày qua) nên lúng túng không biết mở nhóm nào trước và cảm thấy khó hạn chế việc lỡ tin. Ngoài ra, việc Hưng chưa kể ra một lần cụ thể hay hậu quả rõ ràng cho thấy Pain A về hậu quả bỏ sót hiện vẫn còn mơ hồ, cần kiểm chứng thêm bằng tình huống thực tế.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi mở được câu chuyện:*
     Câu mở đầu ở [00:16–00:24] về trải nghiệm mở nhóm chat nhiều tin chưa đọc trong 7 ngày qua (kết hợp với ý hỏi về tag ở [01:54–02:02]). Nó hiệu quả vì gắn với khung thời gian gần (7 ngày) và bối cảnh quen thuộc của sinh viên (nhóm lớp/nhóm học tập), giúp Hưng nói thật về tần suất ("ngày nào cũng gặp phải") và trạng thái lúng túng khi chọn nhóm.
   - *Chỗ dẫn dắt / bỏ lỡ tín hiệu:*
     Khi Hưng nói "ngày nào mình cũng gặp phải" ([00:24]) hoặc "nhiều lần mình bị miss tin nhắn hoặc là thông báo quan trọng" ([00:35]), mình nên chốt ngay vào một lần gần nhất (hôm qua hoặc lần gần nhất bị miss) để hỏi cụ thể nhóm nào, chuyện gì xảy ra, và hậu quả thực tế ra sao—thay vì đi tiếp sang các câu hỏi khái quát. Ngoài ra, ở cuối buổi cần xin số điện thoại/Zalo và làm rõ phạm vi bảo mật của bản ghi âm.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai:* 
   Vẫn giữ nhóm đối tượng sinh viên tham gia nhiều nhóm lớp/nhóm học tập/dự án (lab, build phase), nhưng ưu tiên những người vừa gặp tình huống trôi tin hoặc lỡ thông báo quan trọng trong 1–2 ngày gần đây để dễ neo vào sự kiện cụ thể, đồng thời có thể phỏng vấn lại Hưng (theo lịch hẹn 15 phút tuần sau) để làm rõ chi tiết và hậu quả.
   - *Hỏi gì:*
     - Luôn kéo người được phỏng vấn về một sự kiện/lần cụ thể thay vì nói chung chung: Vì cả buổi mới dừng ở mức mô tả thói quen ("thường", "ngày nào", "nhiều lần") nên chưa có câu chuyện cụ thể và chưa rõ hậu quả thực sự của việc bỏ sót tin quan trọng.
     - Khai thác sâu nhánh "nhiều nhóm chat — không biết mở nhóm nào" và xin thông tin liên lạc đầy đủ ở cuối: Đây là tín hiệu nổi bật nhất của Hưng ([00:24], [02:46]) và cũng là điều kiện thực tế để giữ liên lạc cho buổi phỏng vấn 15 phút tiếp theo.

### Trương Anh Đức — 2A202604096

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   Việc bị lỡ thông tin không chỉ nằm ở việc tin nhắn bị chìm trong nhóm chat mà còn phụ thuộc lớn vào thời điểm người dùng mở điện thoại/xem tin và có bị tag hay không. Thực tế ở tình huống của Thu cho thấy khi bỏ lỡ việc được giao buổi sáng, hậu quả đã xảy ra (timeline chậm, báo cáo thiếu thông tin), nhưng do thiếu câu hỏi về tag và cách phát hiện nên chưa kết luận được nguyên nhân gốc nằm ở đâu.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi mở được câu chuyện:*
     Story opener "kể cho mình nghe về lần gần nhất mà bạn mở cái nhóm chat và thấy rất nhiều tin chưa đọc" ([01:09–01:14]): Thu kể ngay lần sáng nay vừa học xong, khoảng 2 tiếng không xem, 50 mấy tin, phải lướt lên đọc từ đầu. Câu hỏi về lần biết muộn một việc / deadline nằm trong nhóm chat ([02:04–02:22]) cũng mở ra được một sự kiện có hậu quả: bị lỡ việc được giao buổi sáng, timeline chậm, báo cáo thiếu thông tin ([02:25–02:56]).
   - *Chỗ dẫn dắt / bỏ lỡ tín hiệu:*
     Có hai chỗ mình dẫn dắt: gợi ý sẵn hậu quả "bị phạt hay là" ([02:45]) và đoán hộ hành vi "tích một phát đánh dấu đã đọc hết đúng không" ([05:19]). Mình cũng bỏ lỡ tín hiệu quan trọng nhất: sau khi Thu kể lần bị lỡ việc, mình không hỏi tin đó có tag Thu không và Thu phát hiện ra thế nào — nên chưa biết pain nằm ở việc tin bị lẫn trong chat hay chỉ vì không mở điện thoại. Câu hỏi tần suất ([04:14]) bắt Thu ước lượng nên câu trả lời chung chung; lẽ ra nên hỏi "lần gần nhất trước đó là khi nào?". Cuối buổi mình cũng chưa xin được số điện thoại / Zalo.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai:* 
   Tiếp tục phỏng vấn sinh viên/người làm việc nhóm thường xuyên nhận giao việc hoặc deadline qua nhóm chat, đặc biệt những người có lịch học/lịch làm ngắt quãng trong ngày (như vừa học xong 1–2 tiếng mới mở máy) để kiểm chứng sâu hơn cách họ phát hiện tin liên quan đến mình và hậu quả khi lỡ thông tin.
   - *Hỏi gì:*
     - Big 3 Questions #2: thêm câu đào tiếp sau khi user kể một lần bị lỡ (tin ở đâu, có tag không, phát hiện thế nào, ai bị ảnh hưởng), vì ở [02:56] mình dừng lại nên Pain A vẫn chưa kiểm chứng được.
     - Probe bank: thay câu ước lượng tần suất bằng "lần gần nhất trước đó"; khi user nói không đọc thì hỏi "lần đó bạn đã làm gì?"; khi hỏi hậu quả không gợi ý đáp án — vì ba chỗ [02:45], [04:14], [05:19] đều làm câu trả lời bị chung chung hoặc bị mình nói hộ.

### Nguyễn Hoàng Trung — 2A202603826

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   Nỗi đau của người dùng không chỉ là nhiều tin chưa đọc mà còn là việc thông tin không liên quan đến mình và thông tin ảnh hưởng trực tiếp tới quyền lợi/lịch trình bị trộn lẫn nhau, khiến việc lọc thông tin cần thiết tốn thời gian. Bên cạnh đó, các kênh thông báo như email/Outlook và chat nhóm (như Zalo) tương tác với nhau — khi thông báo quan trọng hoặc nhắc lịch đến muộn hoặc trôi khỏi tầm nhìn đúng lúc người dùng bận/đã nghỉ, người dùng rất dễ bị lỡ lịch mà không kịp xử lý.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi mở được câu chuyện:*
     Câu hỏi Big 3 #2 ở [02:30–02:44] về lần biết muộn một việc, câu hỏi hoặc hạn nộp vì nó nằm trong nhóm chat đã mở ra được tình huống rõ nhất trong buổi: Nhài chưa kịp check Outlook khi hạn quá gắt, các anh lab coach nhắc lại trên nhóm Zalo lúc ~11h đêm khi Nhài đã đi ngủ, hôm sau check mới biết lịch cần tham gia đã bị lỡ ([02:44–03:30]). Ngoài ra, câu kết mở ở [04:30–04:39] giúp Nhài tự đúc kết rất thẳng nỗi đau cốt lõi: tin không dành cho mình và tin ảnh hưởng quyền lợi bị "đảo lộn nhau", khiến việc tìm thông tin cần biết rất mất thời gian ([04:39–05:17]).
   - *Chỗ dẫn dắt / bỏ lỡ tín hiệu:*
     - **Mở đầu, consent & sàng lọc ([00:00–00:15]):** Trong bản ghi bị thiếu lời mở đầu và lời xác nhận đồng ý ghi âm; mình cũng nhắc sẵn tên nền tảng "Zalo" ngay câu đầu và quên hỏi tiếp "Khoảng bao nhiêu tin?" sau khi Nhài trả lời "Có".
     - **Không neo vào một sự kiện cụ thể ([01:01–02:02], [03:54–04:00]):** Khi Nhài trả lời bằng "ví dụ như… cũng có những khoảng thời gian…", mình không kéo về một ngày/nhóm/số tin cụ thể mà lại hỏi tiếp bằng cụm "bình thường thì…" ([01:36], [01:55]), và sau đó hỏi tần suất bằng câu có/không "có hay gặp chuyện tương tự xảy ra như vậy không?" ([03:54]) nên dữ liệu phần lớn vẫn ở mức mô tả chung.
     - **Bỏ lỡ tín hiệu quan trọng ở [03:30] & thiếu thông tin cuối buổi ([04:12], [05:17–05:32]):** Ngay sau khi Nhài kể bị lỡ lịch tham gia, mình chuyển thẳng sang hỏi có thay đổi cách theo dõi không mà chưa hỏi **hậu quả** ("Chuyện đó dẫn tới điều gì?"), chưa xác nhận lại sự kiện thật hôm nào (vì Nhài còn dùng từ "ví dụ / chẳng hạn"), và chưa hỏi tin trên Zalo lúc đó có bị trôi lẫn nhiều chat không. Ở Big 3 #3 mình cũng bỏ sót câu xử lý hạn nộp trong chat, và cuối buổi sau khi Nhài đồng ý cho liên lạc thì trong bản ghi mới hỏi tên ("Nhài"), chưa ghi lại SĐT/Zalo.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai:* 
   Phỏng vấn sinh viên/người tham gia lab hoặc dự án có sử dụng song song nhiều kênh (nhóm chat như Zalo cùng email/Outlook/LMS) và có deadline hoặc lịch tham gia gắt, ưu tiên người vừa trải qua một lần trễ hạn hoặc lỡ lịch gần đây để dễ đào sâu chuỗi sự kiện và hậu quả thực tế.
   - *Hỏi gì:*
     - **Story opener & Big 3 #1:** Bỏ cách hỏi "bình thường thì…", bổ sung quy tắc anchor ngay khi user mở đầu bằng "ví dụ như…" — vì ở [01:01–02:02] việc hỏi theo thói quen chung khiến mình không thu được bối cảnh, thời điểm và số tin của một lần cụ thể.
     - **Big 3 #2, Lời mở đầu & Kết thúc:** Bắt buộc hỏi hậu quả, xác nhận sự kiện thật và kiểm tra vai trò đa kênh (Outlook/email/LMS vs chat, đăng đêm muộn hay bị trôi) ngay sau khi user kể một lần bị lỡ — vì ở [02:44–03:36] mình bỏ qua bước này nên Pain A vẫn chưa kiểm chứng được; đồng thời chốt quy trình đọc lời mở đầu + xác nhận consent ngay đầu bản ghi và lấy SĐT/Zalo ngay sau khi user đồng ý liên lạc.

---

## 6. AI Support Log

| Chặng | Ai dùng | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|---|
| 1 | Nguyễn Huy Hoàng (Claude — Anthropic) | Gợi ý cấu trúc chuỗi Solution → Evidence, bảng actor, hai pain cạnh tranh, Evidence Map, Solution Parking Lot — **sau** 15 phút mỗi người tự suy luận | Bản nháp đầu đưa ra quá nhiều nhánh (4 actor, 5 pain P1–P5) cho 3 cuộc phỏng vấn; chưa chọn được hướng để điều tra | Rút về 1 actor chính (sinh viên quay lại nhóm chat) và 2 pain cạnh tranh A/B; chọn A để điều tra trước, có ghi lý do |
| 2 | Nguyễn Huy Hoàng (Claude) | Gợi ý cách diễn đạt câu hỏi, rà soát câu dẫn dắt, lời mở đầu, kịch bản phỏng vấn 15 phút | Kịch bản sàng lọc có câu có/không "Lúc đó bạn có kéo lên đọc lại không?" — khi phỏng vấn, câu tương tự (00:40) khiến Hưng trả lời chung chung "Thường thì…". Guide chỉ nghĩ tới một nhóm chat, bỏ sót tình huống có quá nhiều nhóm (00:24) | Bỏ câu có/không, vào thẳng story opener; thêm câu hỏi "mở nhóm nào trước, vì sao?" (đánh dấu [v2]) |
| 3 | Nguyễn Huy Hoàng (Whisper medium, chạy trên máy) | Bóc băng tự động bản ghi 2A202603366 thành chữ có mốc thời gian | Bản chữ sai nhiều từ tiếng Việt (ví dụ "ghi âm" → "nghiêm", "vì mình" → "chức vợp", "build phase" → "bill pay", "đột xuất" → "đồ suất") | Interviewer tự nghe lại toàn bộ bản ghi và sửa bản chữ trước khi dùng làm quote; Claude chỉ thêm nhãn người nói (Hoàng / Hưng) theo nội dung từng lượt, không sửa lời → `interview/2A202603366-transcript.md` |
| 4 | Nguyễn Huy Hoàng (Claude — Anthropic) | Dựng "Bảng gom insight" theo đúng mẫu đề (6 dòng, quote lấy nguyên văn từ 3 transcript, đã đối chiếu mốc thời gian); nháp cột "Nhóm hiểu" và cột kết luận giả thuyết; sắp lại khung Reflection theo 3 câu hỏi mới, chuyển nguyên văn các câu trả lời cũ vào đúng ô — không viết thêm nội dung reflection | Cột "Nhóm hiểu" là diễn giải của AI, chưa qua thảo luận nhóm | ‹Nhóm rà lại cột "Nhóm hiểu" và kết luận — ghi rõ khi làm xong› |
| 3 | Trương Anh Đức (Whisper large-v3, chạy trên máy) | Bóc băng tự động bản ghi 2A202604096 thành chữ có mốc thời gian | Sai một số từ tiếng Việt (ví dụ "Zalo" → "gia lô", "miss" → "mít", "hạn nộp" → "hạt nộp"); không tự tách người nói; lặp một câu ở 02:30 | ‹Đức tự nghe lại bản ghi, đối chiếu và sửa transcript — ghi rõ khi làm xong› |
| 3–4 | Trương Anh Đức (Claude — Anthropic) | Chia lượt người nói trong transcript; nháp phần Ghi chép, Diễn giải, Practice Note trong `2A202604096-notes.md`; nháp Practice Reflection và các dòng "Thay đổi sau phỏng vấn" từ bản ghi của Đức | Ghi nhầm mã người tham gia là P1; một số chỗ dựa trên chữ bóc băng chưa rõ ("Hai chút lần", mục lưu tin trong Zalo) | Đức sửa mã người tham gia thành P3; ‹tự nghe lại và chỉnh nội dung notes / reflection theo đúng ý mình — ghi rõ khi làm xong› |
| 4 | Trương Anh Đức (Claude — Anthropic) | Sắp lại README theo 6 mục yêu cầu; nháp mục 4 Insight Summary (bảng gom, 3 insight kèm quote, kết luận giả thuyết, ẩn số) từ notes của Hoàng và Đức | Chưa có dữ liệu của Trung; quote của Thu lấy từ bản bóc băng tự động chưa được nghe lại | Đã bổ sung buổi của Trung (2A202603826); ‹nhóm cùng rà lại insight và kết luận giả thuyết — ghi rõ khi làm xong› |
| 3 | Nguyễn Huy Hoàng | Không dùng AI viết Practice Reflection và Practice Note | — | — |
| 3–4 | Nguyễn Hoàng Trung (Antigravity — Gemini) | Bóc băng bản ghi `2A202603826-recording.mp3` thành `2A202603826-transcript.md` có mốc thời gian (đối chiếu theo từng đoạn 15 giây); nháp `2A202603826-notes.md`, bổ sung thay đổi Conversation Guide, Reflection mục 5 và tổng hợp lại mục 4 Insight Summary cho đủ 3 cuộc phỏng vấn | Một chỗ nền ồn nghe khẽ (`[nghe chưa rõ: bạn gửi]` ở 04:22); không có thông tin SĐT/Zalo và xác nhận consent trong file ghi âm nên AI không thể tự điền; phần Reflection do AI nháp dựa trên bản ghi nên cần Trung tự rà lại bằng giọng văn của mình | ‹Trung nghe lại bản ghi kiểm chứng quote, bổ sung SĐT/Zalo + xác nhận consent của Nhài, và chỉnh lại Reflection / Insight theo đúng ý mình — ghi rõ khi làm xong› |

---

## Bản ghi phỏng vấn

Mỗi thành viên có:
- `interview/<MHV>-notes.md` — Interview Record của lượt mình làm interviewer (ví dụ: [interview/2A202603366-notes.md](interview/2A202603366-notes.md); mẫu: [interview/_mau-notes.md](interview/_mau-notes.md))
- `interview/<MHV>-recording.m4a` *(hoặc .mp3 / .mp4)*, hoặc `interview/<MHV>-recording-link.md` chứa link **chỉ chia sẻ với giảng viên / TA**, không để công khai.
