# K5-Track1-Day17-VuTuanDat

Lab ngày 17 · Track 1 AI Product Management · ngày 1/12/2026.

**Làm cá nhân.** Mình vắng buổi lab nhóm nên tự làm cả bốn chặng (thành viên: xem [TEAM.md](TEAM.md)). Các bước "mỗi người nháp rồi nhóm hội tụ" mình làm như sau:

1. Tự viết nháp Chặng 1, giữ nguyên văn tại [process/chang1-nhap-2A202603744.md](process/chang1-nhap-2A202603744.md).
2. Nhờ AI đóng vai thành viên phản biện.
3. Tự chọn hướng rồi chốt.

Mọi chỗ AI tham gia đều khai ở mục 6.

**Chỗ khác format của đề vì làm một mình:**

| Đề yêu cầu | Bài này | Ảnh hưởng |
|---|---|---|
| Nhóm 3 người, 3 cuộc phỏng vấn | 1 người, **1 cuộc phỏng vấn** (P1) | Không có đối chiếu giữa các người được phỏng vấn. Mục 4 chỉ là tín hiệu từ một ca, không nói tới pattern |
| Phỏng vấn học viên ngoài nhóm, ngay trong giờ lab | Phỏng vấn **một người quen ngoài lớp**, vì mình vắng buổi học | P1 không biết gì về case, nên cũng không có nguy cơ đã nhìn thấy directive. P1 đồng ý thử prototype ngày 19 |
| Ghép cặp, đổi vai interviewer và interviewee | Không có lượt đổi vai, mình chỉ làm interviewer | Mình không có trải nghiệm ở vai người được hỏi |
| Mỗi người nháp Chặng 1 rồi nhóm hội tụ | Tự nháp, nhờ AI phản biện thay cho thành viên nhóm | Phần phản biện của AI được khai đầy đủ ở mục 6 |

> Toàn bộ mục 2 và 3 là **giả thuyết**, chưa phải fact về người dùng. Câu chuyện ở mục 2.4 lấy từ trải nghiệm của chính mình nên **không được tính là evidence**.

---

## 1. Case đã chọn

**Case 3: Ví điện tử, chuyển tiền bằng một câu**

> Trên ví điện tử có ô "Nói hoặc gõ". Người dùng gõ hoặc nói một câu, ví dụ "chuyển 200 nghìn cho Lan tiền cơm hôm qua". AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

| Thành phần | Solution đã mô tả |
|---|---|
| Trigger | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| Input | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| AI action | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| Output | Lệnh chuyển tiền đã điền sẵn |
| User control | Người dùng xem lại và xác nhận trước khi chuyển |

Người phù hợp để phỏng vấn: trong bảy ngày gần đây đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng.

---

## 2. Problem Hypothesis Brief

### 2.1 Solution: gỡ khỏi hình thức cụ thể

**Phần nào của directive đang tả giao diện hay công nghệ:** ô "Nói hoặc gõ", câu lệnh bằng giọng nói hoặc chữ, "AI nhận ra người nhận", màn xác nhận điền sẵn, PIN hoặc vân tay. Bỏ hết những thứ đó đi thì vẫn còn lại một khả năng cần tạo ra.

**Capability trung tính:** giúp người dùng chuyển đúng số tiền cho đúng người, kèm đúng lý do, **ngay lúc phát sinh khoản phải trả**, mà không phải tự đi tìm và nhập lại thông tin người nhận, số tiền và nội dung.

**Giả định ẩn trong directive.** Phản biện chỉ ra điểm này, nháp ban đầu chưa thấy. AI tìm người nhận dựa trên **danh bạ và lịch sử chuyển tiền**. Như vậy directive ngầm tin rằng **người nhận là người quen, đã có sẵn trong danh bạ hoặc từng được chuyển tiền**. Nếu phần lớn các lần chuyển là tới một số tài khoản mới (ví dụ người trả hộ gửi số tài khoản vào nhóm chat), tính năng gần như không bỏ được bước tốn công nhất.

### 2.2 Change: chuỗi thay đổi được kỳ vọng

Solution → người dùng tạo lệnh chuyển **ngay lúc nhận yêu cầu trả tiền**, bằng một câu thay vì nhập tay từng mục → **ít khoản bị "để lát chuyển" rồi quên** → **Outcome:** các khoản tiền nhỏ giữa bạn bè và người thân được trả đúng lúc, không ai phải đi nhắc.

Các thay đổi được kỳ vọng:
1. **Biết hoặc làm được điều mới:** tạo xong lệnh chuyển dù đang bận tay hoặc đang di chuyển, không phải chép số tài khoản và chọn ngân hàng.
2. **Hành vi đổi:** chuyển ngay khi vừa nhận yêu cầu, thay vì hoãn tới "lúc rảnh".
3. **Trạng thái đổi:** số khoản bị quên hoặc trễ giảm, người trả hộ ít phải nhắc, người chuyển không bị mang tiếng nợ dai.

**Output và outcome:** lệnh chuyển điền sẵn là *output*, team làm ra được. Còn "trả đúng lúc, không ai phải nhắc" là *outcome*, team chỉ ảnh hưởng tới được. Nếu người dùng vẫn hoãn vì lý do khác (chưa có tiền, thấy không gấp, đợi gom nhiều khoản), lệnh có nhanh tới đâu thì outcome vẫn không xảy ra.

### 2.3 Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người chuyển** (người còn nợ phần của mình) | Nhận tin chia tiền hoặc tự nhớ mình nợ ai đó, rồi mở app ngân hàng hoặc ví để chuyển | Ngại thao tác khi đang bận, để sau rồi quên. Bị nhắc, thấy ngại, mang tiếng nợ dai | Trả xong nhanh, khỏi phải nhớ |
| **Người trả hộ / người nhận** | Trả trước cho cả nhóm, tính phần từng người, gửi số tài khoản, theo dõi xem ai đã trả | Phải nhớ ai chưa trả, ngại đòi, có khi mất luôn khoản tiền | Nhận đủ tiền mà không phải nhắc |
| **Người giữ quỹ / trưởng nhóm** | Gom hoá đơn của cả chuyến đi, đối soát nhiều khoản, nhắc từng người | Đối soát mất công, dễ sai, căng thẳng trong nhóm | Quỹ rõ ràng, không phải đòi |
| **Ví điện tử / ngân hàng** | Cung cấp kênh chuyển tiền | Người dùng chuyển qua app khác, ít giao dịch hơn | Nhiều giao dịch hơn, người dùng gắn bó hơn |

**Actor chọn điều tra trước:** người chuyển.

**Vì sao:** directive nhắm thẳng vào người chuyển, và tiêu chí tuyển của case cũng là người chuyển. Muốn biết tính năng có đánh trúng điểm nghẽn không thì phải hiểu vì sao họ hoãn trước. Nhánh **người trả hộ** vẫn được giữ làm cách giải thích cạnh tranh (Pain B), và guide có câu hỏi riêng để chạm tới nhánh này.

### 2.4 Situation & Job

**Tình huống bắt đầu → việc muốn hoàn thành → cách làm hiện tại → chỗ bắt đầu vướng.** Đây là chuyện của chính mình, chỉ dùng để đặt giả thuyết:
- **Tình huống:** ăn trưa xong với nhóm bạn, một người đứng ra trả cả hoá đơn rồi nhắn số tiền chia đều và số tài khoản vào nhóm chat.
- **Việc muốn hoàn thành:** trả phần của mình.
- **Cách làm hiện tại:** đọc tin nhắn → copy số tài khoản → thoát app chat, mở app ngân hàng → đăng nhập → dán số tài khoản → tìm đúng tên ngân hàng → nhập số tiền → sửa nội dung → xác nhận bằng vân tay hoặc PIN.
- **Chỗ bắt đầu vướng:** phải chuyển qua lại giữa hai app và dò tên ngân hàng trong danh sách dài, nhất là khi đang đi bộ hoặc vội quay lại làm việc.

**Mô tả Situation & Job:** Khi nhận tin nhắn chia tiền nhóm lúc đang di chuyển hoặc bận tay, người chuyển đang cố trả phần của mình bằng cách copy số tài khoản từ app chat sang app ngân hàng rồi nhập tay số tiền và nội dung.

**JTBD Hypothesis:** Khi tôi vừa biết mình đang nợ một khoản nhỏ với bạn bè hoặc người thân, **tôi muốn trả xong phần của mình trước khi kịp quên**, để **không bị nhắc và không mang tiếng nợ dai**.

*(Nháp ban đầu viết "thanh toán ngay với ít thao tác nhất". Mình đã bỏ cụm "ít thao tác nhất" vì nó tả cách làm chứ không phải job.)*

### 2.5 Pain: hai cách giải thích cạnh tranh

**Pain Hypothesis A (người chuyển, rào cản thao tác):** Khi nhận yêu cầu trả tiền lúc đang bận tay hoặc di chuyển, người chuyển khó trả ngay phần của mình vì phải chuyển qua lại giữa app chat và app ngân hàng để chép số tài khoản, chọn ngân hàng và nhập tay từng mục. Hệ quả là họ để sau, một phần khoản tiền bị quên tới khi bị nhắc, và họ thấy ngại, mang tiếng nợ dai.

**Pain Hypothesis B (người trả hộ, rào cản đòi tiền):** Khi đã trả trước cho cả nhóm, người trả hộ khó thu đủ tiền vì phải tự nhớ ai đã trả, ai chưa, và ngại nhắc người quen. Hệ quả là họ mất công theo dõi, có khi chịu mất luôn khoản tiền, quan hệ thì căng. Theo cách giải thích này, phía người chuyển chỉ hơi bất tiện. Chuyển tiền đã đủ nhanh, ví dụ nhờ mã QR, còn việc trễ chủ yếu do không ai nhắc.

*Vì sao A và B thật sự cạnh tranh:* nếu A đúng thì giảm thao tác cho người chuyển là hướng hợp lý. Nếu B đúng thì tính năng của directive giải sai người, và hướng cần làm là giúp người trả hộ theo dõi và nhắc.

*(Pain B trong nháp ban đầu là "không nhớ số tài khoản hoặc số tiền". Sau phản biện mình thay bằng nhánh người trả hộ, vì B cũ cùng gốc "thao tác rườm rà" với A, phỏng vấn xong sẽ khó phân biệt.)*

**Giả thuyết điều tra trước:** A.

**Lý do chọn:** người phù hợp để phỏng vấn của case là người chuyển, và A là giả định trực tiếp của directive. Phải kiểm A trước thì mới biết directive đứng hay đổ. B được kiểm song song bằng câu hỏi thứ 3 trong Big 3.

### 2.6 Evidence Map

| Cần kiểm tra | Evidence làm mình tin hơn | Evidence làm mình nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Kể được một lần cụ thể trong 7 ngày qua: ai, khoản gì, nhận yêu cầu lúc nào, lúc đó đang ở đâu và làm gì | Không nhớ ra lần cụ thể, chỉ nói chung chung "thường thì…" |
| **Pain có ý nghĩa** | Lần gần nhất có khoảng trễ rõ giữa lúc biết phải trả và lúc trả, và họ nói được lý do là đang bận hoặc ngại thao tác | Chuyển xong trong vài giây ngay lúc nhận tin. Nếu có trễ thì vì chưa có tiền, thấy không gấp, đợi gom khoản (động lực, không phải thao tác) |
| **Workaround tồn tại** | Có cách tự xoay: tự nhắn nhắc mình, đánh dấu tin nhắn, chụp màn hình số tài khoản, lưu sẵn người nhận | Không cần workaround vì đã có mã QR kèm số tiền hoặc người nhận đã lưu sẵn |
| **Consequence tồn tại** | Đã từng quên tới khi bị nhắc, thấy ngại, hoặc người trả hộ phải đòi nhiều lần | Chưa từng quên, hoặc quên cũng không ai để ý, không ảnh hưởng gì |
| **Pattern có lặp** | Chuyện này xảy ra nhiều lần mỗi tháng (ăn chung, mua hộ, quỹ nhóm…) và người nhận thường là người quen đã từng chuyển | Hiếm khi xảy ra. Hoặc người nhận thường là số tài khoản mới, không có trong danh bạ (giả định ẩn của directive đổ) |

### 2.7 Problem Hypothesis chốt

**Problem Hypothesis mang sang Chặng 2:**

> Khi nhận yêu cầu trả một khoản tiền nhỏ cho bạn bè hoặc người thân lúc đang bận tay hoặc di chuyển, người chuyển **hoãn việc trả** vì thao tác lấy thông tin người nhận và nhập lệnh chuyển quá tốn công so với hoàn cảnh lúc đó. Một phần các khoản bị hoãn **bị quên tới khi bị nhắc**, gây ngại cho cả người chuyển lẫn người trả hộ.

**Điều gì phải đúng để giả thuyết đứng vững:**
1. Trong lần chuyển gần nhất (hoặc lần gần đó), người dùng **thực sự đã hoãn** sau khi biết mình phải trả.
2. Lý do hoãn là **thao tác hoặc hoàn cảnh bận tay**, không phải chưa có tiền hay thấy không gấp.
3. Việc hoãn **có hậu quả họ để ý**: quên, bị nhắc, thấy ngại.
4. Tình huống **lặp lại** đủ thường xuyên, nhiều lần mỗi tháng.
5. *(Giả định ẩn của directive)* Người nhận thường là **người quen đã có trong danh bạ hoặc lịch sử chuyển tiền**.

**Điều gì sẽ khiến mình sửa hoặc bác bỏ giả thuyết:**
- Người dùng chuyển ngay trong vài giây nhờ mã QR hoặc người nhận đã lưu sẵn: **A yếu đi**.
- Họ có hoãn, nhưng vì tiền, vì thấy không gấp hoặc vì đợi gom khoản: **pain có thật nhưng không nằm ở thao tác**, directive giải sai chỗ.
- Câu chuyện đáng kể nhất lại là lúc họ trả hộ rồi phải đi đòi: **B mạnh hơn A**, cần đổi actor.
- Người nhận thường là số tài khoản mới: **giả định ẩn của directive đổ**, tính năng không bỏ được bước tốn công nhất.

### 2.8 Solution Parking Lot

Để riêng ở đây, không mang vào phỏng vấn.

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | **Danh bạ chuyển nhanh:** ghim 3–5 người hay chuyển nhất kèm số tiền mặc định ngay màn hình chính, chạm một lần là chuyển | Không AI |
| 2 | **Nút chuyển tiền trong app chat:** gắn @tên kèm số tiền ngay trong nhóm chat, người gửi xác nhận tại chỗ | Không AI |
| 3 | **Link hoặc mã QR chia tiền:** người trả hộ nhập tổng tiền hoặc chụp hoá đơn, app chia đều rồi gửi link hoặc QR có sẵn số tiền của từng người vào nhóm *(hợp với Pain B)* | Không AI |
| 4 | **Đọc ảnh chụp màn hình hoặc tin nhắn:** share ảnh hay tin nhắn có số tài khoản và số tiền sang app ngân hàng, AI bóc tách rồi điền sẵn lệnh chuyển | AI |
| 5 | **Nhắc và lên lịch chuyển thông minh:** AI nhận ra các khoản lặp lại (tiền trọ, tiền ăn trưa) và gửi nhắc có nút "Chuyển ngay" đúng khung giờ quen thuộc | AI |

---

## 3. Conversation Guide

### 3.1 Big 3: ba điều quan trọng nhất cần học

| # | Điều cần học | Evidence cần tìm | Điều gì khiến mình xem lại giả thuyết? |
|---|---|---|---|
| 1 | **Người chuyển có thật sự hoãn không, và vì sao?** *(câu "đáng sợ")* | Mốc thời gian của lần gần nhất: biết phải trả lúc nào, trả lúc nào, khoảng giữa đang làm gì. Lý do họ tự nói ra khi hoãn | Họ trả ngay trong vài giây. Hoặc hoãn vì tiền, vì thấy không gấp, không phải vì thao tác |
| 2 | **Lấy thông tin người nhận và số tiền từ đâu, người nhận có quen không?** | Từng bước thực tế: quét QR, copy số tài khoản, chọn người đã lưu. Người nhận đã từng được chuyển tiền chưa | Gần như toàn quét QR có sẵn số tiền (thao tác không phải pain). Hoặc người nhận thường là số tài khoản mới (giả định ẩn đổ) |
| 3 | **Ai chịu hậu quả khi một khoản bị trễ?** *(kiểm Pain B)* | Một lần cụ thể họ bị nhắc, hoặc một lần chính họ trả hộ rồi phải đi đòi: đã làm gì, mất bao lâu, cảm giác ra sao | Câu chuyện đáng kể nhất nằm ở vai người trả hộ, không ở vai người chuyển: B mạnh hơn A |

### 3.2 Tuyển người

**Tiêu chí tuyển:** mình cần nói chuyện với người đã **chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng** trong vòng **7 ngày** gần đây.

**Recruitment check** (dùng để tuyển, không tính là evidence):
> "Trong 7 ngày vừa rồi bạn có chuyển tiền cho bạn bè hay người nhà qua ví hoặc app ngân hàng lần nào không?"

Nếu câu trả lời là không, cảm ơn họ và tìm người khác.

### 3.3 Lời mở đầu

> "Mình đang làm bài tập cho khoá học về product, tìm hiểu cách mọi người xử lý các khoản tiền nhỏ với bạn bè và người thân trong cuộc sống hằng ngày. Không có câu trả lời đúng sai, mình chỉ muốn nghe những chuyện đã thật sự xảy ra. Cuộc nói chuyện khoảng 15 phút. Mình xin phép ghi âm để nghe lại cho bài học, bản ghi chỉ nộp cho giảng viên, không chia sẻ công khai. Bạn đồng ý không?"

Chỉ bấm ghi âm sau khi họ đồng ý, rồi hỏi lại một lần nữa trong lúc đang ghi: "Bạn đồng ý cho mình ghi âm nhé?"

**Không nói:** "tính năng", "AI", "giọng nói", "ra lệnh", "bọn mình muốn xin feedback".

### 3.4 Story opener

> "Kể mình nghe về **lần gần nhất** bạn chuyển tiền cho bạn bè hoặc người thân. Chuyện gì khiến bạn phải chuyển khoản đó?"

### 3.5 Câu hỏi cho Big 3

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Có hoãn không, vì sao | "Từ lúc bạn biết là phải trả khoản đó đến lúc chuyển xong là bao lâu? Khoảng đó bạn đang ở đâu, làm gì?" → nếu họ chuyển ngay: "Gần đây có lần nào bạn định chuyển mà để sau không? Kể mình nghe lần đó." |
| 2. Thông tin người nhận | "Lúc đó bạn lấy số tài khoản và số tiền từ đâu? Bạn làm những bước nào cho tới khi tiền đi?" → "Người đó bạn đã từng chuyển tiền lần nào trước đây chưa?" |
| 3. Ai chịu hậu quả | "Lần gần nhất có ai phải nhắc bạn trả tiền, hoặc bạn phải nhắc người khác trả tiền cho mình, là khi nào? Chuyện đó diễn ra thế nào?" |

### 3.6 Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"

### 3.7 Ba phản xạ khi data bắt đầu lệch

| Người dùng đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung hoặc lời hứa tương lai ("thường thì…", "chắc mình sẽ…") | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request ("giá mà app có…") | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### 3.8 Câu KHÔNG được hỏi

- "Bạn có thấy chuyển khoản phiền không?" (câu dẫn dắt, gợi sẵn câu trả lời)
- "Nếu chỉ cần nói một câu là chuyển được tiền thì bạn có dùng không?" (lộ solution, hỏi về tương lai)
- "Bạn có hay quên trả tiền không?" (hỏi ý kiến chung chung, dễ bị trả lời cho đẹp)

### 3.9 Tự rà soát

| Câu kiểm tra | Kết quả |
|---|---|
| Có câu nào làm lộ solution không? | Không. Không câu nào nhắc tới nói hoặc gõ lệnh, AI hay điền sẵn |
| Có câu nào hỏi ý kiến hoặc dự đoán tương lai không? | Không. Mọi câu đều hỏi về lần đã xảy ra |
| Story opener đã neo vào "lần gần nhất" chưa? | Rồi |
| Ba câu hỏi chính có nối với ba điều cần học không? | Có, mỗi câu ứng với một dòng của Big 3 |
| Có câu nào có thể làm giả thuyết yếu đi không? | Có. Câu 1 (họ có thể đã chuyển ngay) và câu 3 (B có thể mạnh hơn A) |
| Interviewee đã đúng tiêu chí tuyển chưa? | Kiểm bằng recruitment check trước khi bắt đầu |
| Ai phỏng vấn ai? | Vũ Tuấn Đạt phỏng vấn P1, một người quen ngoài lớp |

---

## 4. Insight Summary

Dựa trên **1 cuộc phỏng vấn** (P1, xem [notes](interview/2A202603744-notes.md) và [transcript](interview/2A202603744-transcript.md)). Một cuộc là quá ít để nói tới pattern, nên mọi kết luận dưới đây đều là tín hiệu ban đầu.

### 4.1 Bảng gom insight

Thành viên: Vũ Tuấn Đạt (2A202603744), phỏng vấn P1, cho tất cả các dòng. Cột thứ hai chỉ ghi điều đã xảy ra. Cột thứ ba là diễn giải của mình.

| # | Người dùng đã nói hoặc làm gì? (nguyên văn) | Mình hiểu điều đó nghĩa là gì? | Với giả thuyết |
|---|---|---|---|
| 1 | Tin chia tiền tới lúc 1:15, P1 "vừa ngồi vào bàn làm việc để chuẩn bị họp đầu giờ chiều nên lướt qua tin nhắn rồi tắt màn hình điện thoại luôn", định chuyển sau khi họp "nhưng họp xong lại bị cuốn vào việc khác nên quên bẵng đi". Tới 4:30 mới chuyển | Có hoãn thật, rồi quên thật, và lúc nhận tin P1 đang **bận** (sắp họp). Đúng situation và mắt xích "hoãn → quên" của A | **Ủng hộ** situation và phần "hoãn rồi quên" của A |
| 2 | "Lúc đã mở app ngân hàng ra bấm thì nhanh, chỉ mất tầm 15–20 giây thôi". Khi dán số tài khoản, "app tự nhận ra tên ngân hàng và tên chị ấy" | Ở ca này, các bước **bên trong app ngân hàng** (chọn ngân hàng, nhập số tiền, xác thực) không phải chỗ nghẽn. Con số 15–20 giây là P1 tự ước lượng | **Bác bỏ ở ca P1** phần "chọn ngân hàng và nhập tay từng mục" của A |
| 3 | "…sắp vào họp rồi, mà chị ấy chỉ chụp mỗi tờ hóa đơn tổng chứ không ghi rõ mỗi người bao nhiêu, nên mình nghĩ mở máy tính hoặc ngồi cộng trừ nhân chia lại mất thời gian". Sau đó P1 lấy số theo tin nhắn của người khác: "lấy luôn số 52.000 cho đỡ phải mở lại ảnh hóa đơn để chia" | Lúc 1:15 P1 nêu **hai lý do hoãn**: sắp họp, và **chưa biết mình nợ bao nhiêu**. Lý do thứ hai không phải thao tác chuyển tiền. Về sau P1 né việc tự tính bằng cách lấy số của người khác | **Ngoài giả thuyết.** Gần với Pain B cũ trong nháp ("không biết số tiền lẻ chính xác") |
| 4 | "Cái lâu nhất là lúc phải lội ngược tin nhắn trên nhóm chat để tìm xem số tài khoản chị ấy nằm ở đâu" | Lúc chuyển (4:30), phần tốn công nhất là **tìm số tài khoản trong chat**. Bước này nằm trước app ngân hàng. P1 **không** nêu nó là lý do hoãn lúc 1:15 | **Ủng hộ** phần "chép số tài khoản từ app chat" của A, nhưng như chi phí lúc chuyển, không như nguyên nhân hoãn |
| 5 | Đã chuyển cho chị này "5–6 lần" nhưng vẫn chọn "Người nhận mới", vì "lười bấm nút lưu danh bạ" và hay "nhầm mấy người trùng tên… hoặc trùng họ Nguyễn" | Người nhận **là người quen, có trong lịch sử chuyển tiền**, đúng như giả định ẩn của directive. Nhưng P1 không dùng danh bạ đã lưu, vì sợ nhầm người trùng tên, và chọn copy số tài khoản "cho chắc ăn" | **Ủng hộ** giả định ẩn (người nhận quen). **Chưa rõ:** người dùng có tin AI chọn đúng người hơn tin danh bạ không |
| 6 | "Tại 4 rưỡi có một bạn khác trong nhóm chuyển xong rồi nhắn 'em bank rồi nhé'… mình mới giật mình nhớ ra" | Thứ làm P1 nhớ ra là **tín hiệu xã hội trong nhóm**, không phải lời nhắc của app | **Ngoài giả thuyết.** Gợi ý về Pain B: việc "ai đã trả" hiện ra trong nhóm có tác dụng |
| 7 | Ở vai người trả hộ: sau 2 ngày "vẫn còn 2 đứa chưa chuyển"; "nhắc thẳng tên thì sợ bạn nghĩ mình chi li, mà không nhắc thì mình bị hụt mất 160 nghìn"; phải "nhắn một câu bâng quơ vào nhóm chung" | Người trả hộ chịu **cả thiệt tiền lẫn ngại xã hội**, và đã phải tự nghĩ ra cách nhắc khéo | **Ủng hộ** Pain B |

### 4.2 Đối chiếu với giả thuyết

- **Điều gì lặp lại ở 2 người trở lên?** Chỉ có 1 interviewee nên chưa có lặp lại giữa các người. Trong câu chuyện của P1, chuỗi "**để sau rồi quên, tới khi có tín hiệu trong nhóm mới trả**" xuất hiện ở cả hai vai: P1 khi là người chuyển, và 2 người bạn khi P1 là người trả hộ. Lời của 2 người bạn ("ôi tao quên mất") là P1 kể lại, nên chỉ là bằng chứng gián tiếp.
- **Giả thuyết nào có bằng chứng, giả thuyết nào bị bác bỏ?**
  - Pain A **chỉ đứng được một phần**. Situation (đang bận) và chuỗi "hoãn → quên" có bằng chứng. Nhưng lý do hoãn P1 nêu là *sắp họp* và *chưa biết mình nợ bao nhiêu*, không phải thao tác chuyển tiền. Lúc chuyển thật, phần tốn công là tìm số tài khoản trong chat, còn bấm trong app ngân hàng thì nhanh. Phần hậu quả của A (người chuyển "thấy ngại, mang tiếng nợ dai") **chưa có bằng chứng**: P1 không nhắc tới cảm giác này khi kể vai người chuyển.
  - Pain B **có bằng chứng ủng hộ** từ chính trải nghiệm làm người trả hộ của P1.
- **Điều bất ngờ:**
  - Một lý do hoãn là **chưa biết phần tiền của mình** (chia bill), không phải thao tác chuyển tiền.
  - Người nhận quen tới 5–6 lần mà vẫn bị nhập như người nhận mới.
  - Thứ nhắc P1 nhớ ra là một tin nhắn "em bank rồi nhé" của đồng nghiệp.
- **Điều vẫn chỉ là giả định:** người khác có giống P1 không, tình huống này xảy ra bao nhiêu lần mỗi tháng, và 52k có đúng phần của P1 không. P1 có gọi thêm một món riêng, nhưng không nói 52k đã tính món đó hay chưa.

### 4.3 Insight Summary

- **Insight 1: Trong ca này, chỗ nghẽn nằm trước app chuyển tiền, không nằm trong app.** Lúc nhận tin, P1 hoãn vì đang sắp họp và chưa biết mình nợ bao nhiêu. Lúc chuyển thật, phần lâu nhất là lục chat tìm số tài khoản. Bấm trong app ngân hàng thì nhanh.
  > "Chị ấy chỉ chụp mỗi tờ hóa đơn tổng chứ không ghi rõ mỗi người bao nhiêu" … "Lúc đã mở app ngân hàng ra bấm thì nhanh, chỉ mất tầm 15–20 giây thôi. Cái lâu nhất là lúc phải lội ngược tin nhắn trên nhóm chat…"
- **Insight 2: Ở ca P1, khoản bị hoãn bị quên, và P1 chỉ nhớ ra nhờ tín hiệu từ nhóm,** không nhờ tự nhớ hay nhờ app.
  > "Họp xong lại bị cuốn vào việc khác nên quên bẵng đi" … "có một bạn khác trong nhóm chuyển xong rồi nhắn 'em bank rồi nhé'… mình mới giật mình nhớ ra"
- **Insight 3: Khi P1 là người trả hộ, P1 chịu cả thiệt tiền lẫn ngại xã hội, và tự nghĩ ra cách nhắc khéo.**
  > "Nhắc thẳng tên thì sợ bạn nghĩ mình chi li, mà không nhắc thì mình bị hụt mất 160 nghìn"

**Giả thuyết của mình: chưa đủ bằng chứng, nhưng đã phải sửa.** Ở ca này, phần "đang bận → hoãn → quên" của A được ủng hộ. Phần "chọn ngân hàng, nhập tay trong app" bị bác bỏ ở ca P1. Phần "người chuyển thấy ngại" chưa có bằng chứng. B có bằng chứng ủng hộ. Mới có 1 cuộc phỏng vấn nên chưa kết luận gì cho người khác, và không tuyên bố validated.

**Hệ quả với directive.** Đây vẫn là diễn giải, chưa phải kết luận.
- **Phần directive có thể giúp:** P1 đã chuyển cho chị này 5–6 lần. Nếu các lần đó nằm cùng một app, thì chị đã có trong lịch sử chuyển tiền, và về lý thuyết việc AI tự tìm người nhận có thể bỏ được bước "lội ngược tin nhắn" tìm số tài khoản, đúng bước P1 nói là lâu nhất.
- **Rủi ro:** P1 đang tránh chọn người nhận theo tên vì "hay bị nhầm mấy người trùng tên". Chưa biết P1 có tin AI chọn đúng người không.
- **Phần directive không giải:** để nói được câu "chuyển 52 nghìn cho chị X", người dùng phải biết trước mình nợ bao nhiêu, mà đây lại là một trong hai lý do P1 hoãn. Hướng số 3 trong Parking Lot (người trả hộ tạo link hoặc QR có sẵn số tiền của từng người) đáng xem lại.

**Ẩn số còn lại (kiểm tiếp ở ngày 19 hoặc với người khác):**
1. Người khác có hoãn vì **chưa biết số tiền** như P1 không, hay vì lý do khác?
2. Cách người trả hộ báo tiền (ảnh hoá đơn tổng, số chia đều, hay QR có sẵn số tiền) có làm thay đổi tốc độ trả không?
3. Lịch sử chuyển tiền trong app ngân hàng (P1 đã chuyển 5–6 lần) có giúp nhận ra đúng người nhận hơn danh bạ đã lưu không, khi trùng tên là chuyện P1 hay gặp?
4. Nếu đổi actor chính sang người trả hộ, thì họ có tự theo dõi ai đã trả, ai chưa không, và theo dõi bằng cách nào?

---

## 5. Reflection

### Vũ Tuấn Đạt · 2A202603744

**1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**

Thao tác bấm trên app ngân hàng thực chất rất nhanh (15–20 giây); ở ca P1, người dùng không ngại thao tác trong app như giả thuyết Pain A. P1 trì hoãn vì đang bận (sắp vào họp, đúng situation của A) và vì ngại tự tính chia bill lẻ, một rào cản nằm ngoài cả A lẫn B. Khi chuyển thật, phần lâu nhất lại là lội tin nhắn tìm số tài khoản, tức là ở khâu trước khi mở app. Đồng thời, áp lực tâm lý rõ hơn lại nằm ở người ứng tiền trước (ngại nhắc nợ lắt nhắt).

**2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**

- **Câu hỏi hiệu quả:** câu hỏi về mốc thời gian trì hoãn ("Từ lúc biết phải trả đến lúc chuyển xong là bao lâu?") và câu hỏi đào sâu vào thói quen cũ ("Chuyển 5–6 lần rồi sao vẫn chọn người nhận mới?") giúp bóc tách được hành vi thật thay vì lời nói chung chung.
- **Chỗ dẫn dắt / bỏ lỡ:** câu "Phần nào làm bạn thấy lâu nhất?" hơi hướng người dùng tìm ra cái khó. Ngoài ra, mình đã bỏ lỡ hai tín hiệu đắt giá: (1) P1 kể chị đồng nghiệp quét mã QR trả cả bill "để cả nhóm đi về cho nhanh" nhưng mình chưa đào sâu xem vì sao không ai chia tiền ngay tại quán; (2) P1 nhắc có gọi thêm một cái nem cua bể riêng nhưng vẫn chuyển 52k theo tin nhắn của bạn khác "cho đỡ phải mở lại ảnh hóa đơn để chia". Mình chưa hỏi số đó đã tính món riêng chưa, và P1 có làm gì với phần chênh không.

**3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**

- **Hỏi ai:** phỏng vấn nhóm người thường xuyên đứng ra ứng tiền hoặc giữ quỹ nhóm (như chị đồng nghiệp trả bill bún chả) để hiểu nỗi đau ở chiều ngược lại.
- **Hỏi gì:** tập trung vào khoảnh khắc ngay tại bàn ăn, lúc phát sinh giao dịch (ví dụ: "Lúc chị ấy quét mã trả tiền ở quán, mọi người xung quanh đang làm gì?"), và hỏi lần gần nhất có người gọi món riêng thì cả nhóm đã chia tiền thế nào.

---

## 6. AI Support Log

Công cụ: Claude (Claude Code). Người dùng: Vũ Tuấn Đạt.

| Bước | AI đã giúp gì | Điểm sai/hời hợt và cách mình tự sửa |
|---|---|---|
| Nháp Chặng 1 | Không dùng AI. Mình tự viết, bản gốc giữ nguyên tại [process/chang1-nhap-2A202603744.md](process/chang1-nhap-2A202603744.md) | — |
| Phản biện nháp Chặng 1 | AI đóng vai thành viên nhóm, chỉ ra 4 điểm: (1) directive đặt ô nhập lệnh trong ví chứ không trong app chat, và ngầm giả định người nhận đã có trong danh bạ hoặc lịch sử chuyển tiền; (2) Pain A và B cùng gốc "thao tác", chưa cạnh tranh thật; (3) JTBD chứa solution ("ít thao tác nhất"); (4) còn thiếu bảng Evidence và phần chốt. AI đưa ra hai hướng cho B là B1 (động lực) và B2 (người trả hộ) | Mình chọn B2. Đã tự đọc lại và giữ cả 4 góp ý |
| Hoàn thiện Chặng 1 vào README | AI biên tập nháp của mình thành bản chốt, bổ sung bảng Actor, Evidence Map, mục "điều phải đúng" và "điều bác bỏ" | Đã tự đọc lại, không sửa thêm |
| Soạn Conversation Guide | AI soạn nháp Big 3, lời mở đầu và câu hỏi, rồi rà xem có câu dẫn dắt hay lộ solution không | Đã tự đọc lại, không sửa thêm. Dùng đúng bản này khi phỏng vấn |
| Transcript | Không dùng AI để chép lời. Mình tự gõ từng chữ khi nghe ghi âm (riêng mục 0 diễn ra trước khi bật ghi âm nên ghi theo trí nhớ). AI chỉ định dạng file: đổi tên thật thành `P1` hoặc `[tên]`, đặt tiêu đề mục và ghi chú "[Đào sâu]" trong ngoặc vuông | Đã nghe lại ghi âm để đối chiếu với transcript, không phải sửa |
| Interview Record (notes) | AI xếp các câu trong transcript vào 5 ô của mẫu Interview Record. Chỉ dùng câu có trong transcript | Bản đầu AI viết dùng chuyện sân cầu lông để xác nhận tiêu chí tuyển, trong khi lời P1 về chuyện này không khớp nhau. Đã sửa: chỉ dựa vào chuyện bún chả. Đã tự đọc lại, không sửa thêm |
| Insight Summary | AI gom các câu nguyên văn từ transcript vào bảng, đề xuất diễn giải, nhãn ủng hộ/bác bỏ và 3 insight. AI có đánh dấu những chỗ chỉ là suy đoán (ví dụ số 52k có khớp phần của P1 không), và lời của bạn bè P1 là P1 kể lại | **Bản đầu AI viết có lỗi, phát hiện khi rà lại toàn bài:** (1) quy "lục chat tìm số tài khoản" thành lý do hoãn, trong khi P1 chỉ nói đó là bước lâu nhất lúc chuyển; (2) bỏ sót lý do "sắp vào họp"; (3) ghi phần "bị nhắc, thấy ngại" của A là được ủng hộ, trong khi P1 không nói vậy; (4) kết luận directive "chỉ rút ngắn 15–20 giây", bỏ qua việc tìm người nhận theo lịch sử có thể bỏ được bước lục chat. Tất cả đã sửa lại theo đúng lời trong transcript. Đã tự đọc lại từng nhãn ủng hộ/bác bỏ, không sửa thêm |
| Reflection | Mình tự viết. AI chỉ rà bản của mình, đối chiếu với transcript, rồi chỉ ra các chỗ sai hoặc mâu thuẫn với README: gắn nhãn "Pain B" cho rào cản tính bill (B đã đổi thành người trả hộ); thêm "di chuyển" trong khi P1 không nói; viết "không hề", "lớn nhất" khi mới có 1 người; tả sai chuyện mã QR; gộp việc lục tin nhắn vào lý do hoãn; ghi "chưa hỏi lý do" chuyện 52k trong khi P1 đã nói lý do; và một câu hỏi về "tâm lý" thay vì hành vi | Mình tự quyết định sửa tất cả các chỗ trên. Nội dung và nhận định là của mình |

AI **không** được dùng để tạo dữ liệu phỏng vấn, viết quote hay viết Reflection.
