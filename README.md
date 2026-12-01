# K5-Track1-Day17-AnhHoang — Problem Interview · Case 10: Tóm tắt nhóm chat chưa đọc

> ⚠️ Các chỗ `‹…›` là phần **bạn tự điền**. Bản này là nháp; Chặng 1 yêu cầu mỗi người tự suy luận 15 phút đầu **không dùng AI**, rồi nhóm hội tụ — hãy đối chiếu bản này với nháp của nhóm và sửa theo kết quả thật của nhóm.

---

## 1. Case đã chọn

**Case mở — Nhắn tin (Zalo / Messenger): Tóm tắt nhóm chat chưa đọc** (một trong 6 case cho sẵn).

Nhóm **AnhHoang** — danh sách thành viên và mã học viên ở [TEAM.md](TEAM.md).

---|---|
| Mã học viên | ‹MHV› |
| Họ tên | ‹Họ và tên› |
| Tên nhóm | ‹Tên nhóm› |
| Thành viên | ‹Thành viên 1›, ‹Thành viên 2›, ‹Thành viên 3› |
| Case | Case 10 — Nhắn tin (Zalo / Messenger): Tóm tắt nhóm chat chưa đọc |

---

## 2. Problem Hypothesis Brief (Chặng 1)

Mọi nội dung dưới đây là **hypothesis**, chưa phải fact về user.

### 2.1 Solution — gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):** Khi người dùng mở một nhóm chat có nhiều tin chưa đọc, trên cùng hiện nút "Tóm tắt". AI dùng các tin chưa đọc, file và ảnh trong nhóm để: (1) tóm tắt các chủ đề chính đã bàn; (2) đánh dấu tin có nhắc tên mình hoặc đang chờ mình trả lời; (3) nhận ra các thông báo có hạn, ví dụ "nộp file trước 9h tối mai"; (4) cho nhảy thẳng tới tin gốc của từng ý.

**Phần mô tả giao diện / tên feature / công nghệ:** nút "Tóm tắt", vị trí "trên cùng", "AI", "nhảy thẳng tới tin gốc", "thêm hạn vào nhắc việc".

**Capability trung tính:** Giúp một người quay lại cuộc trò chuyện nhóm sau một thời gian vắng **nhận ra được những gì đòi hỏi mình hành động** (trả lời, làm việc, nhớ hạn) mà không phải đọc lại toàn bộ.

> Cách triển khai được giao (AI tóm tắt) không phải cách duy nhất — xem Solution Parking Lot ở 2.7.

### 2.2 Change — chuỗi thay đổi được kỳ vọng

**Solution → user *biết* ngay có gì liên quan tới mình → user *xử lý* (trả lời, làm, ghi hạn) đúng lúc thay vì bỏ sót hoặc đọc hết → Outcome: ít việc / hạn / câu hỏi bị lỡ, nhóm phối hợp trơn tru hơn, user bớt thời gian đọc lại**

1. **Hiểu biết:** user biết trong đống tin chưa đọc có câu hỏi, việc, hạn nào dành cho mình.
2. **Hành vi:** user trả lời / hành động / chuyển hạn vào nơi họ theo dõi việc — và **ngừng** kéo đọc hết (hoặc ngừng bỏ qua cả nhóm).
3. **Kết quả:** giảm số lần trễ hạn, bị nhắc lại, trả lời muộn; giảm thời gian dành cho việc đọc lại.

**Output vs outcome:** bản tóm tắt, danh sách cần trả lời, danh sách hạn là *output* team tạo ra. Việc user có thực sự trả lời đúng hạn, nộp bài đúng hạn là *outcome* team chỉ ảnh hưởng được. Nếu user đọc tóm tắt nhưng vẫn không hành động (ví dụ vẫn quên vì không ghi hạn lại) thì outcome không xảy ra.

### 2.3 Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Thành viên quay lại nhóm (sinh viên trong nhóm lớp / nhóm môn / nhóm đồ án) | Mở nhóm sau vài giờ vắng, cố nắm có gì liên quan tới mình | Bỏ sót câu hỏi, việc, hạn; tốn thời gian đọc lại; lo bị lỡ | Biết nhanh việc của mình, không trễ |
| Người đăng thông báo (lớp trưởng, trưởng nhóm, giảng viên) | Đăng thông báo, hạn nộp, giao việc trong chat | Người khác không đọc → phải nhắc lại nhiều lần, thu bài trễ | Thông báo được nhận đúng, bớt nhắc |
| Người đặt câu hỏi đang chờ trả lời | Hỏi một thành viên cụ thể trong nhóm | Bị "bơ", việc bị tắc chờ câu trả lời | Được trả lời sớm hơn |
| Cả nhóm / người chấm điểm | Phụ thuộc vào phần việc của từng người | Đồ án trễ, chất lượng giảm, mất điểm chung | Phối hợp tốt hơn |

> Người dùng nút "Tóm tắt" (người quay lại) **chưa chắc** là người sở hữu pain chính — có thể pain lớn hơn nằm ở người đăng thông báo hoặc người đang chờ câu trả lời.

**Actor chọn điều tra trước:** sinh viên là thành viên một nhóm chat lớp / môn học / đồ án, quay lại nhóm sau vài giờ vắng.

**Vì sao chọn nhánh này:** đây là người trực tiếp ở trong situation mà directive mô tả; phỏng vấn được ngay trong giờ lab (học viên ngoài nhóm) và có thể nhớ một lần cụ thể trong 7 ngày gần đây. Actor "người đăng thông báo" được giữ lại làm nhánh thay thế nếu evidence cho thấy người quay lại không thực sự thấy đau.

### 2.4 Situation & Job

Tình huống bắt đầu: vừa tan học / tan làm / ngủ dậy, mở điện thoại thấy nhóm lớp hoặc nhóm đồ án có hàng chục–hàng trăm tin chưa đọc
→ User muốn: biết có việc gì mình phải làm, phải trả lời hoặc hạn nào phải nhớ
→ Hiện tại (giả định): kéo lên từ tin chưa đọc đầu tiên và lướt; xem tin @mention; xem tin ghim; hỏi bạn thân "có gì quan trọng không"
→ Điểm vướng (giả định): tin quan trọng lẫn trong chat xã giao, ảnh, sticker; không biết đọc tới đâu là đủ

**Situation & Job:** Khi vừa mở lại một nhóm chat lớp / đồ án có rất nhiều tin chưa đọc sau vài giờ vắng, sinh viên đang cố nắm xem có việc, câu hỏi hay hạn nào dành cho mình bằng cách kéo lên từ tin chưa đọc đầu tiên và lướt đọc.

**JTBD Hypothesis:** Khi tôi quay lại một nhóm chat đông sau một thời gian không đọc, tôi muốn nắm được điều gì đang chờ tôi làm, trả lời hoặc nhớ hạn, để có thể không bỏ lỡ việc của mình và không bị nhóm coi là thiếu trách nhiệm.

### 2.5 Pain — hai cách giải thích cạnh tranh

**Pain Hypothesis A — bỏ sót:** Khi quay lại nhóm chat lớp / đồ án có rất nhiều tin chưa đọc, sinh viên gặp khó khăn trong việc nhận ra câu hỏi, việc được giao và hạn chót dành cho mình vì những tin này bị trộn lẫn trong chat xã giao và không có dấu hiệu nào làm chúng nổi bật, dẫn đến bỏ sót hoặc phản hồi trễ (trễ nộp, bị nhắc lại, bị trách).

**Pain Hypothesis B — tốn công / lo lắng, không bỏ sót:** Khi quay lại nhóm chat có rất nhiều tin chưa đọc, sinh viên gặp khó khăn trong việc biết có cần đọc hay không vì không thể đoán được trong đó có gì quan trọng, nên phải đọc hết "cho chắc", dẫn đến tốn thời gian và mệt mỏi — nhưng hiếm khi thực sự bỏ sót việc gì (vì đã có @mention, tin ghim, LMS, bạn bè nhắc).

*(Nhánh C dự phòng: pain chính không nằm ở người đọc mà ở người đăng thông báo — họ phải nhắc lại nhiều lần vì người khác không đọc.)*

**Giả thuyết chọn điều tra trước:** A

**Lý do chọn:** A có hậu quả quan sát được (trễ nộp, bị nhắc, bị trách) nên user dễ kể lại thành một sự kiện cụ thể; và A là giả định rủi ro nhất của directive — nếu user không bao giờ thực sự bỏ sót gì, phần "đánh dấu tin cần trả lời" và "nhận ra hạn" mất phần lớn giá trị và nhóm cần chuyển sang B hoặc C.

### 2.6 Evidence Map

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

## 3. Conversation Guide — phiên bản cuối (Chặng 2, đã sửa ở Chặng 4)

> Phiên bản v1 bên dưới. Sau phỏng vấn, ghi các thay đổi vào **bảng 3.8** và sửa thẳng câu hỏi trong guide.

### 3.1 Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|
| 1. Lần gần nhất gặp nhiều tin chưa đọc, user **thực sự đã làm gì** | Trình tự hành động cụ thể, thời gian bỏ ra, đọc tới đâu thì dừng | User bỏ qua / đánh dấu đã đọc mà không đọc và thấy ổn |
| 2. ⚠️ *(câu "đáng sợ")* User **đã từng bỏ sót** câu hỏi, việc, hạn nằm trong chat chưa — **hậu quả** là gì | Một sự kiện cụ thể: cái gì bị lỡ, phát hiện ra thế nào, hậu quả | Không có lần nào, hoặc lỡ nhưng không có hậu quả → Pain A yếu, xem lại B / C |
| 3. User đang **xoay xở bằng cách nào** và cách đó có đủ không | Workaround cụ thể + công sức; lần gần nhất workaround thất bại | @mention / ghim / hỏi bạn đã giải quyết đủ |

### 3.2 Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **mở một nhóm chat học tập hoặc công việc có rất nhiều tin chưa đọc (khoảng 50 tin trở lên) và phải kéo lên đọc lại** trong vòng **7** ngày gần đây.

**Recruitment check:** "Trong 7 ngày qua, bạn có lần nào mở một nhóm chat lớp hoặc nhóm làm việc mà thấy rất nhiều tin chưa đọc không? Khoảng bao nhiêu tin?" — chỉ dùng để tuyển đúng người, không tính là evidence chính.

### 3.3 Lời mở đầu

"Mình đang tìm hiểu cách mọi người theo dõi các nhóm chat đông người trong học tập và công việc. Không có câu trả lời đúng hay sai, mình cũng không giới thiệu sản phẩm nào cả — mình chỉ muốn nghe về những lần cụ thể đã xảy ra với bạn. Mình xin phép ghi âm để nghe lại, bản ghi chỉ dùng cho bài học và không chia sẻ công khai. Bạn đồng ý không?"

*(Chỉ bắt đầu ghi khi họ đồng ý. Không nhắc AI, "tóm tắt", "tính năng".)*

### 3.4 Story opener

"Kể mình nghe về **lần gần nhất** bạn mở một nhóm chat và thấy rất nhiều tin chưa đọc?"

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. User thực sự đã làm gì | "Lúc mở nhóm ra, bạn làm gì đầu tiên? Rồi sao nữa?" · "Bạn đọc tới đâu thì dừng, vì sao dừng ở đó?" · "Lần đó mất khoảng bao lâu?" |
| 2. Đã từng bỏ sót, hậu quả | "Có lần nào bạn biết muộn một việc, một câu hỏi hay một hạn nộp vì nó nằm trong nhóm chat không? Kể lần gần nhất." · "Bạn phát hiện ra bằng cách nào? Chuyện đó dẫn tới điều gì?" |
| 3. Workaround | "Lần gần nhất thấy có hạn nộp trong chat, bạn đã làm gì với thông tin đó?" · "Khi cần tìm lại một tin hay file cũ trong nhóm, lần gần nhất bạn làm thế nào?" |

### 3.6 Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"

**Ba phản xạ khi data bắt đầu lệch**

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi hỏi "Lần đó bạn đã làm gì?" |
| Câu chung chung / lời hứa tương lai ("thường thì…", "chắc mình sẽ…") | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request ("giá mà có cái tự tóm tắt…") | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" → ghi vào Solution Parking Lot |

### 3.7 Kết thúc

- "Có điều gì về chuyện theo dõi nhóm chat mà mình chưa hỏi nhưng bạn nghĩ mình nên biết?"
- "Tuần sau nhóm mình có thể nhờ bạn khoảng 15 phút nữa, mình xin cách liên lạc được không?" *(ghi vào `interview/<MHV>-notes.md` — cần cho lab ngày 19)*

**Tự rà soát (Chặng 2)**
- [x] Không câu nào làm lộ solution (không có AI, tóm tắt, tính năng, "nếu có…")
- [x] Không hỏi ý kiến hay dự đoán tương lai
- [x] Story opener neo vào "lần gần nhất"
- [x] Ba câu hỏi chính nối với Big 3
- [x] Có câu hỏi có thể làm giả thuyết yếu đi (Big 3 #2)
- [ ] Interviewee đã qua recruitment check
- [ ] Mỗi thành viên biết mình phỏng vấn ai

### 3.8 Thay đổi sau phỏng vấn (Chặng 4)

| Câu cũ | Câu mới | Vì sao (dẫn chứng từ bản ghi: phút, chuyện gì xảy ra) |
|---|---|---|
| ‹…› | ‹…› | ‹…› |
| ‹…› | ‹…› | ‹…› |

---

## 4. Practice Reflection (Chặng 4 — mỗi thành viên tự viết sau khi nghe lại bản ghi, không dùng AI)

### Nguyễn Huy Hoàng — 2A202603366

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   ‹…›
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   ‹…›
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   ‹…›

### ‹Họ tên thành viên 2› — ‹MHV›

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   ‹…›
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   ‹…›
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   ‹…›

### ‹Họ tên thành viên 3› — ‹MHV›

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   ‹…›
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   ‹…›
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   ‹…›

---

## 5. AI Support Log

| Chặng | Ai dùng | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|---|
| 1 | Nguyễn Huy Hoàng (Claude — Anthropic) | Gợi ý cấu trúc chuỗi Solution → Evidence, bảng actor, hai pain cạnh tranh, Evidence Map, Solution Parking Lot — **sau** 15 phút mỗi người tự suy luận | ‹…› | ‹…› |
| 2 | Nguyễn Huy Hoàng (Claude) | Gợi ý cách diễn đạt câu hỏi, rà soát câu dẫn dắt, lời mở đầu, kịch bản phỏng vấn 15 phút | ‹…› | ‹…› |
| ‹…› | ‹Thành viên khác, nếu có dùng› | ‹…› | ‹…› | ‹…› |
| 3–4 | — | Không dùng AI cho interview data, quote, notes hay reflection | — | — |

---|---|---|---|
| 1 | Claude (Anthropic) gợi ý cấu trúc chuỗi Solution → Evidence, bảng actor, hai pain cạnh tranh, Evidence Map, Solution Parking Lot — **sau** 15 phút nhóm tự suy luận | ‹…› | ‹…› |
| 2 | Gợi ý cách diễn đạt câu hỏi, rà soát câu dẫn dắt, lời mở đầu | ‹…› | ‹…› |
| 3–4 | Không dùng AI cho interview data, quote, notes hay reflection | — | — |

---

## Bản ghi phỏng vấn

Mỗi thành viên có:
- `interview/<MHV>-notes.md` — Interview Record của lượt mình làm interviewer (ví dụ: [interview/2A202603366-notes.md](interview/2A202603366-notes.md); mẫu: [interview/_mau-notes.md](interview/_mau-notes.md))
- `interview/<MHV>-recording.m4a` *(hoặc .mp3 / .mp4)*, hoặc `interview/<MHV>-recording-link.md` chứa link **chỉ chia sẻ với giảng viên / TA**, không để công khai.

Kịch bản phỏng vấn dùng chung: [interview/kich-ban.md](interview/kich-ban.md)
