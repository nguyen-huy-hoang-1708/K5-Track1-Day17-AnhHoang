# K5-Track1-Day17-AnhHoang — Problem Interview · Case mở: Tóm tắt nhóm chat chưa đọc

## 1. Case đã chọn

**Use case làn mở — Nhắn tin (Zalo / Messenger): Tóm tắt nhóm chat chưa đọc.**

Nhóm **AnhHoang** — danh sách thành viên (họ tên, mã học viên) ở [TEAM.md](TEAM.md).

---

## 2. Problem Hypothesis Brief (Chặng 1)

### 2.1 Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case mở — Nhắn tin (Zalo / Messenger): Tóm tắt nhóm chat chưa đọc.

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

> Chỗ sửa sau phỏng vấn đánh dấu **[v2]**, lý do ở bảng "Thay đổi sau phỏng vấn". ‹Thêm thay đổi từ cuộc phỏng vấn của Trung.›

### Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|
| 1. Lần gần nhất gặp nhiều tin chưa đọc, user **thực sự đã làm gì** | Trình tự hành động cụ thể, thời gian bỏ ra, đọc tới đâu thì dừng | User bỏ qua / đánh dấu đã đọc mà không đọc và thấy ổn |
| 2. ⚠️ *(câu "đáng sợ")* User **đã từng bỏ sót** câu hỏi, việc, hạn nằm trong chat chưa — **hậu quả** là gì | Một sự kiện cụ thể: cái gì bị lỡ, phát hiện ra thế nào, hậu quả | Không có lần nào, hoặc lỡ nhưng không có hậu quả → Pain A yếu, xem lại B / C |
| 3. User đang **xoay xở bằng cách nào** và cách đó có đủ không | Workaround cụ thể + công sức; lần gần nhất workaround thất bại | @mention / ghim / hỏi bạn đã giải quyết đủ |

### Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **mở một nhóm chat học tập hoặc công việc có rất nhiều tin chưa đọc (khoảng 50 tin trở lên) và phải kéo lên đọc lại** trong vòng **7** ngày gần đây.

**Recruitment check:** "Trong 7 ngày qua, bạn có lần nào mở một nhóm chat lớp hoặc nhóm làm việc mà thấy rất nhiều tin chưa đọc không? Khoảng bao nhiêu tin?" — chỉ dùng để tuyển đúng người, không tính là evidence chính. **[v2]** Họ trả lời "có" là chuyển **ngay** sang story opener; không hỏi thêm câu có/không kiểu "bạn có kéo lên đọc lại không?".

### Lời mở đầu

"Mình đang tìm hiểu cách mọi người theo dõi các nhóm chat đông người trong học tập và công việc. Không có câu trả lời đúng hay sai, mình cũng không giới thiệu sản phẩm nào cả — mình chỉ muốn nghe về những lần cụ thể đã xảy ra với bạn. Mình xin phép ghi âm để nghe lại, bản ghi chỉ dùng cho bài học, chỉ giảng viên và trợ giảng nghe, không chia sẻ công khai. Bạn đồng ý không?"

**[v2]** Sau khi bấm ghi, hỏi lại: "Mình đã bắt đầu ghi âm, bạn xác nhận đồng ý cho ghi âm để phục vụ bài học nhé?" — chờ họ nói "đồng ý" thành lời.

### Story opener

"Kể mình nghe về **lần gần nhất** bạn mở một nhóm chat và thấy rất nhiều tin chưa đọc?"

**[v2]** Nếu họ nói đang ở nhiều nhóm cùng lúc: "Lần gần nhất bạn mở điện thoại thấy nhiều nhóm cùng có tin chưa đọc, bạn mở nhóm nào trước? Vì sao?"

### Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. User thực sự đã làm gì | "Lúc mở nhóm ra, bạn làm gì đầu tiên? Rồi sao nữa?" · "Bạn đọc tới đâu thì dừng, vì sao dừng ở đó?" · **[v2]** "Lần đó bạn đã làm gì để tìm lại những gì mình lỡ? Mất bao lâu?" |
| 2. Đã từng bỏ sót, hậu quả | "Có lần nào bạn biết muộn một việc, một câu hỏi hay một hạn nộp vì nó nằm trong nhóm chat không? Kể lần gần nhất." · "Bạn phát hiện ra bằng cách nào? Chuyện đó dẫn tới điều gì?" · **[v2] Bắt buộc hỏi** ngay khi user tự nhắc "bị miss / bị lỡ": "Kể mình nghe lần gần nhất bạn bị lỡ một thông báo quan trọng. Chuyện đó dẫn tới điều gì?" · **[v2]** "Lần gần nhất bạn bị tag mà chưa đọc kịp, sau đó chuyện gì xảy ra?" · **[v2]** Khi user kể xong một lần bị lỡ: "Tin đó nằm ở đâu trong nhóm, có tag bạn không? Bạn phát hiện ra lúc nào, bằng cách nào? Ai bị ảnh hưởng?" |
| 3. Workaround | "Lần gần nhất thấy có hạn nộp trong chat, bạn đã làm gì với thông tin đó?" · "Khi cần tìm lại một tin hay file cũ trong nhóm, lần gần nhất bạn làm thế nào?" |

### Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?" — **[v2]** dùng câu này thay cho hỏi ước lượng tần suất ("bao nhiêu lần một ngày")
- **[v2]** Khi user nói không đọc / không dám đọc một nhóm: "Lần đó bạn đã làm gì với nhóm đó?" — không đoán hộ hành vi ("bạn tích đánh dấu đã đọc đúng không?")
- **[v2]** Khi hỏi hậu quả: chỉ hỏi "Chuyện đó dẫn tới điều gì?" — không gợi ý sẵn đáp án ("bị phạt hay là…")

**Ba phản xạ khi data bắt đầu lệch**

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi hỏi "Lần đó bạn đã làm gì?" |
| Câu chung chung / lời hứa tương lai ("thường thì…", "chắc mình sẽ…") | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request ("giá mà có cái tự tóm tắt…") | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" → ghi vào Solution Parking Lot |

### Kết thúc

- "Có điều gì về chuyện theo dõi nhóm chat mà mình chưa hỏi nhưng bạn nghĩ mình nên biết?"
- **[v2]** "Tuần sau nhóm mình có thể nhờ bạn khoảng 15 phút nữa. Mình xin **số điện thoại hoặc Zalo** của bạn được không?" *(ghi vào `interview/<MHV>-notes.md` — cần cho lab ngày 19)*

**Tự rà soát (Chặng 2)**
- [x] Không câu nào làm lộ solution (không có AI, tóm tắt, tính năng, "nếu có…")
- [x] Không hỏi ý kiến hay dự đoán tương lai
- [x] Story opener neo vào "lần gần nhất"
- [x] Ba câu hỏi chính nối với Big 3
- [x] Có câu hỏi có thể làm giả thuyết yếu đi (Big 3 #2)
- [x] Interviewee đã qua recruitment check (2A202603366: Nguyễn Việt Hưng · 2A202604096: Đặng Minh Thu)
- [ ] Mỗi thành viên biết mình phỏng vấn ai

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
| "Bạn thử ước lượng cái tần suất mà bạn miss tin nhắn là khoảng bao lần một tuần / một ngày" (lúc phỏng vấn) | "Lần gần nhất trước đó là khi nào?" (Probe bank) | 2A202604096, 04:14–04:37: câu hỏi ước lượng → Thu trả lời chung chung, "nó còn phụ thuộc vào…", con số nghe không rõ, không ra sự kiện nào |
| "Bạn hay là tích một phát là đánh dấu đã đọc hết đúng không" (lúc phỏng vấn) | "Lần đó bạn đã làm gì với nhóm đó?" (Probe bank) | 2A202604096, 05:19–05:23: Thu vừa nói nhóm 900 mấy tin không dám đọc — tín hiệu trái giả thuyết, nhưng interviewer đoán hộ hành vi bằng câu có/không thay vì để Thu kể |
| ‹Thay đổi từ cuộc phỏng vấn của Nguyễn Hoàng Trung› | ‹…› | ‹…› |

---

## 4. Insight Summary

> Gom từ các cuộc phỏng vấn đã có notes: **2A202603366** (Hoàng phỏng vấn Nguyễn Việt Hưng) và **2A202604096** (Đức phỏng vấn Đặng Minh Thu). ‹Cuộc phỏng vấn của Nguyễn Hoàng Trung (2A202603826) chưa có notes — bổ sung khi có.› Quote của Hưng lấy từ bản chữ đã được Hoàng nghe lại và sửa; quote của Thu lấy nguyên văn từ bản bóc băng tự động `2A202604096-transcript.md` (có thể còn lỗi nhận dạng).

### Bảng gom insight

| | Hưng (2A202603366) | Thu (2A202604096) | ‹Trung (2A202603826)› |
|---|---|---|---|
| Situation | Gặp nhiều tin chưa đọc "ngày nào", vì ở quá nhiều nhóm (00:24) | Sáng hôm phỏng vấn, học xong, ~2 tiếng không xem → 50 mấy tin trong nhóm khóa học (01:20–01:29) | ‹…› |
| Đã thực sự làm gì | "Thường" kéo lên đọc lại, bỏ qua đoạn không quan trọng (00:44–00:53) — mô tả chung, không có lần cụ thể | Lướt lên đọc từ đầu (01:34); tìm tin có tag mình (01:53–02:03) | ‹…› |
| Bỏ sót / hậu quả | Nói "nhiều lần" bị lỡ thông báo quan trọng (00:35) — **không có sự kiện, không có hậu quả** | Ngủ chiều, dậy mới thấy việc được giao buổi sáng, đã quá thời gian → timeline chậm, báo cáo thiếu thông tin (02:25–02:56) | ‹…› |
| Chi phí thời gian | ~15 phút mỗi phiên tìm lại thông tin (01:32–01:54) | "mất nhiều thời gian" vì phải lướt đọc (01:42–01:44); tìm file cũ ~1 tuần "mất thời gian thật" (03:56–04:01) | ‹…› |
| Workaround | Tắt thông báo sau 11 giờ tối; việc gấp thì người khác gọi điện (02:23) | Dựa vào tag; lưu tin có hạn nộp trong Zalo (03:27–03:37); đưa file lên Drive + ghim (04:05–04:08); tự check deadline trước khi làm (03:04–03:13) | ‹…› |
| Tín hiệu bất ngờ | Khó nhất là **không biết mở nhóm nào** khi có quá nhiều nhóm (00:24) | Nhóm 900 mấy tin thì **không đọc luôn** (05:12–05:18) | ‹…› |

### Insight

**Insight 1 — Đọc lại nhóm đông tốn công; khi quá nhiều tin, user bỏ không đọc thay vì cố đọc.**
- Thu: "Mình cứ lướt lên để đọc từ đầu" (01:34) · "Mình nghĩ là có chứ / Tại vì là mình cứ phải lướt lên để đọc" (01:42–01:44, trả lời câu "có mất nhiều thời gian không")
- Thu: "Có hiện tận / 900 mấy tin nhắn / Thì mình cũng không dám đọc / Tại vì / Mở ra / Mình cũng chả hiểu gì" (05:14–05:18)
- Hưng: ~15 phút mỗi phiên để tìm lại thông tin đã lỡ (01:32–01:54)

**Insight 2 — Bỏ sót có xảy ra và có hậu quả, nhưng chưa biết nguyên nhân là tin bị lẫn trong chat hay chỉ vì không mở điện thoại.**
- Thu: "Thì mình thấy là tin nhắn của mình bị miss / Buổi sáng có người giao việc cho mình" (02:32–02:33) · "Cái timeline của tin / Nó sẽ bị chậm lên / Đi rất là nhiều / Và đến lúc mà báo cáo / Mình thật đi tin nó không đủ" (02:52–02:56). Lần đó Thu đang ngủ; chưa hỏi tin có tag Thu không.
- Hưng: "mình khá là nhiều lần mình bị miss tin nhắn hoặc là thông báo quan trọng" (00:35) — nhưng không kể được lần nào, không có hậu quả.

**Insight 3 — Một phần pain nằm *trước* khi mở nhóm: có quá nhiều nhóm, không biết ưu tiên nhóm nào.**
- Hưng: "Thật ra thì ngày nào mình cũng gặp phải vì mình có quá nhiều nhóm chat và mình loay hoay mình không biết mở thông tin ở nhóm nào" (00:24) · "mình đang có quá nhiều cái nhóm cho nên là việc hạn chế thì mình chưa tìm ra cách nào" (02:46)
- Thu cũng tự phân loại: tập trung vào nhóm khóa học (01:00–01:08), bỏ qua nhóm 900 tin (05:12–05:18).

### Giả thuyết: ủng hộ / bác bỏ / chưa rõ

| Giả thuyết | Kết luận | Vì sao |
|---|---|---|
| Situation có thật và lặp lại | **Được ủng hộ** | Cả hai kể được tình huống trong 7 ngày qua; Hưng "ngày nào" (00:24), Thu sáng hôm phỏng vấn (01:20) |
| Pain A — bỏ sót câu hỏi / việc / hạn, có hậu quả | **Chưa rõ** | 1 sự kiện có hậu quả (Thu, 02:25–02:56) nhưng nguyên nhân có thể là đang ngủ, không phải tin bị lẫn; Hưng chỉ nói chung, không có hậu quả |
| Pain B — tốn công / phải đọc hết cho chắc | **Được ủng hộ** (2/2) | Hưng ~15 phút mỗi phiên; Thu lướt đọc từ đầu, mất nhiều thời gian |
| Workaround hiện tại không đủ | **Chưa rõ** | Tag giúp nhận ra tin liên quan (Thu 01:53; Hưng 02:02) và việc gấp có người gọi điện (Hưng 02:23); nhưng Thu vẫn bị lỡ việc và Hưng "chưa tìm ra cách nào" |
| Nhánh C — pain chính ở người đăng thông báo | **Chưa kiểm tra** | Chưa phỏng vấn ai ở vai trò lớp trưởng / trưởng nhóm |
| Nhánh mới — pain ở việc chọn nhóm nào khi có nhiều nhóm | **Chưa rõ** — tín hiệu mới | Mới có 1 người nêu trực tiếp (Hưng, 00:24) |

### Ẩn số còn lại

- Khi bị lỡ việc / hạn, tin đó **có tag user không**, và user **phát hiện ra bằng cách nào**? → quyết định pain là "tin bị lẫn" hay "không mở app kịp".
- Hậu quả thật của việc Hưng "nhiều lần" bị lỡ thông báo quan trọng là gì?
- Tần suất bị lỡ đo bằng **sự kiện cụ thể** (lần gần nhất, lần trước đó), thay cho ước lượng chung.
- Hạn nộp / giao việc có luôn được nhắc lại ở kênh khác (LMS, email, gọi điện) không? Nếu có, chat không phải nơi pain xảy ra.
- Người đăng thông báo có phải nhắc lại nhiều lần không (nhánh C)?
- Mẫu mới có 2 người, đều là học viên cùng khóa → chưa đủ để khái quát; cần thêm cuộc phỏng vấn của Trung và người ngoài lớp.

---

## 5. Reflection (Chặng 4 — mỗi thành viên tự viết sau khi nghe lại bản ghi)

### Nguyễn Huy Hoàng — 2A202603366

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   Câu mở đầu ở [00:16–00:24] về trải nghiệm mở nhóm chat nhiều tin chưa đọc trong 7 ngày qua (kết hợp với ý hỏi về tag ở [01:54–02:02]). Nó hiệu quả vì gắn với khung thời gian gần (7 ngày) và bối cảnh quen thuộc của sinh viên (nhóm lớp/nhóm học tập), giúp Hưng nói thật về tần suất ("ngày nào cũng gặp phải") và trạng thái lúng túng khi chọn nhóm.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   Khi Hưng nói "ngày nào mình cũng gặp phải" ([00:24]) hoặc "nhiều lần mình bị miss tin nhắn hoặc là thông báo quan trọng" ([00:35]), mình nên chốt ngay vào một lần gần nhất (hôm qua hoặc lần gần nhất bị miss) để hỏi cụ thể nhóm nào, chuyện gì xảy ra, và hậu quả thực tế ra sao—thay vì đi tiếp sang các câu hỏi khái quát. Ngoài ra, ở cuối buổi cần xin số điện thoại/Zalo và làm rõ phạm vi bảo mật của bản ghi âm.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Luôn kéo người được phỏng vấn về một sự kiện/lần cụ thể thay vì nói chung chung: Vì cả buổi mới dừng ở mức mô tả thói quen ("thường", "ngày nào", "nhiều lần") nên chưa có câu chuyện cụ thể và chưa rõ hậu quả thực sự của việc bỏ sót tin quan trọng.
   - Khai thác sâu nhánh "nhiều nhóm chat — không biết mở nhóm nào" và xin thông tin liên lạc đầy đủ ở cuối: Đây là tín hiệu nổi bật nhất của Hưng ([00:24], [02:46]) và cũng là điều kiện thực tế để giữ liên lạc cho buổi phỏng vấn 15 phút tiếp theo.

### Trương Anh Đức — 2A202604096

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   Story opener "kể cho mình nghe về lần gần nhất mà bạn mở cái nhóm chat và thấy rất nhiều tin chưa đọc" ([01:09–01:14]): Thu kể ngay lần sáng nay vừa học xong, khoảng 2 tiếng không xem, 50 mấy tin, phải lướt lên đọc từ đầu. Câu hỏi về lần biết muộn một việc / deadline nằm trong nhóm chat ([02:04–02:22]) cũng mở ra được một sự kiện có hậu quả: bị lỡ việc được giao buổi sáng, timeline chậm, báo cáo thiếu thông tin ([02:25–02:56]).
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   Có hai chỗ mình dẫn dắt: gợi ý sẵn hậu quả "bị phạt hay là" ([02:45]) và đoán hộ hành vi "tích một phát đánh dấu đã đọc hết đúng không" ([05:19]). Mình cũng bỏ lỡ tín hiệu quan trọng nhất: sau khi Thu kể lần bị lỡ việc, mình không hỏi tin đó có tag Thu không và Thu phát hiện ra thế nào — nên chưa biết pain nằm ở việc tin bị lẫn trong chat hay chỉ vì không mở điện thoại. Câu hỏi tần suất ([04:14]) bắt Thu ước lượng nên câu trả lời chung chung; lẽ ra nên hỏi "lần gần nhất trước đó là khi nào?". Cuối buổi mình cũng chưa xin được số điện thoại / Zalo.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - Big 3 Questions #2: thêm câu đào tiếp sau khi user kể một lần bị lỡ (tin ở đâu, có tag không, phát hiện thế nào, ai bị ảnh hưởng), vì ở [02:56] mình dừng lại nên Pain A vẫn chưa kiểm chứng được.
   - Probe bank: thay câu ước lượng tần suất bằng "lần gần nhất trước đó"; khi user nói không đọc thì hỏi "lần đó bạn đã làm gì?"; khi hỏi hậu quả không gợi ý đáp án — vì ba chỗ [02:45], [04:14], [05:19] đều làm câu trả lời bị chung chung hoặc bị mình nói hộ.

### Nguyễn Hoàng Trung — 2A202603826

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   ‹…›
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   ‹…›
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   ‹…›

---

## 6. AI Support Log

| Chặng | Ai dùng | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|---|
| 1 | Nguyễn Huy Hoàng (Claude — Anthropic) | Gợi ý cấu trúc chuỗi Solution → Evidence, bảng actor, hai pain cạnh tranh, Evidence Map, Solution Parking Lot — **sau** 15 phút mỗi người tự suy luận | Bản nháp đầu đưa ra quá nhiều nhánh (4 actor, 5 pain P1–P5) cho 3 cuộc phỏng vấn; chưa chọn được hướng để điều tra | Rút về 1 actor chính (sinh viên quay lại nhóm chat) và 2 pain cạnh tranh A/B; chọn A để điều tra trước, có ghi lý do |
| 2 | Nguyễn Huy Hoàng (Claude) | Gợi ý cách diễn đạt câu hỏi, rà soát câu dẫn dắt, lời mở đầu, kịch bản phỏng vấn 15 phút | Kịch bản sàng lọc có câu có/không "Lúc đó bạn có kéo lên đọc lại không?" — khi phỏng vấn, câu tương tự (00:40) khiến Hưng trả lời chung chung "Thường thì…". Guide chỉ nghĩ tới một nhóm chat, bỏ sót tình huống có quá nhiều nhóm (00:24) | Bỏ câu có/không, vào thẳng story opener; thêm câu hỏi "mở nhóm nào trước, vì sao?" (đánh dấu [v2]) |
| 3 | Nguyễn Huy Hoàng (Whisper medium, chạy trên máy) | Bóc băng tự động bản ghi 2A202603366 thành chữ có mốc thời gian | Bản chữ sai nhiều từ tiếng Việt (ví dụ "ghi âm" → "nghiêm", "vì mình" → "chức vợp", "build phase" → "bill pay", "đột xuất" → "đồ suất") | Interviewer tự nghe lại toàn bộ bản ghi và sửa bản chữ trước khi dùng làm quote |
| 3 | Trương Anh Đức (Whisper large-v3, chạy trên máy) | Bóc băng tự động bản ghi 2A202604096 thành chữ có mốc thời gian | Sai một số từ tiếng Việt (ví dụ "Zalo" → "gia lô", "miss" → "mít", "hạn nộp" → "hạt nộp"); không tự tách người nói; lặp một câu ở 02:30 | ‹Đức tự nghe lại bản ghi, đối chiếu và sửa transcript — ghi rõ khi làm xong› |
| 3–4 | Trương Anh Đức (Claude — Anthropic) | Chia lượt người nói trong transcript; nháp phần Ghi chép, Diễn giải, Practice Note trong `2A202604096-notes.md`; nháp Practice Reflection và các dòng "Thay đổi sau phỏng vấn" từ bản ghi của Đức | Ghi nhầm mã người tham gia là P1; một số chỗ dựa trên chữ bóc băng chưa rõ ("Hai chút lần", mục lưu tin trong Zalo) | Đức sửa mã người tham gia thành P3; ‹tự nghe lại và chỉnh nội dung notes / reflection theo đúng ý mình — ghi rõ khi làm xong› |
| 4 | Trương Anh Đức (Claude — Anthropic) | Sắp lại README theo 6 mục yêu cầu; nháp mục 4 Insight Summary (bảng gom, 3 insight kèm quote, kết luận giả thuyết, ẩn số) từ notes của Hoàng và Đức | Chưa có dữ liệu của Trung; quote của Thu lấy từ bản bóc băng tự động chưa được nghe lại | ‹Nhóm rà lại insight và kết luận giả thuyết; bổ sung buổi của Trung — ghi rõ khi làm xong› |
| 3 | Nguyễn Huy Hoàng | Không dùng AI viết Practice Reflection và Practice Note | — | — |

---

## Bản ghi phỏng vấn

Mỗi thành viên có:
- `interview/<MHV>-notes.md` — Interview Record của lượt mình làm interviewer (ví dụ: [interview/2A202603366-notes.md](interview/2A202603366-notes.md); mẫu: [interview/_mau-notes.md](interview/_mau-notes.md))
- `interview/<MHV>-recording.m4a` *(hoặc .mp3 / .mp4)*, hoặc `interview/<MHV>-recording-link.md` chứa link **chỉ chia sẻ với giảng viên / TA**, không để công khai.

Kịch bản phỏng vấn dùng chung: [interview/kich-ban.md](interview/kich-ban.md)
