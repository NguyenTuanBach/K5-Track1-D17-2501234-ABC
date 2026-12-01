# Lab ngày 17: Reverse solution thành pain và problem interview

## 1. Thông tin cá nhân và nhóm

| Mục | Nội dung |
|---|---|
| Mã học viên | 2A202603596 |
| Họ tên | Nguyen Tuan Bach |
| Tên nhóm | ABC |
| Thành viên | Nguyen Tuan Bach (2A202603596) — hiện nhóm mới có 1 thành viên |
| Case đã chọn | Case 5. Ghi chú: Gom việc từ ghi chú |

## 2. Problem Hypothesis Brief

Mọi nội dung trong mục này là **giả thuyết**, chưa phải fact về user.

### 2.1 Solution

**Solution directive (nguyên văn):**

> Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.

**Phần chỉ là hình thức triển khai:** app ghi chú, AI đọc mỗi tối, danh sách xếp theo hạn, nhắc việc từng mục.

**Capability trung tính:** Một việc được ghi vội ở bất kỳ đâu quay lại với người ghi vào lúc họ còn kịp làm, mà họ không phải tự nhớ là mình đã ghi.

### 2.2 Change

Solution → việc được tách khỏi ghi chú và gắn với thời điểm → người ghi gặp lại việc khi còn kịp → người ghi bắt tay vào làm → **Outcome:** ít việc bị quên hoặc làm trễ hơn.

Các thay đổi được kỳ vọng:

1. Người ghi gặp lại việc mà không phải tự lục lại nơi đã ghi.
2. Người ghi thực sự hành động khi gặp lại, thay vì gạt đi.
3. Người ghi ngừng giữ việc trong đầu và tin vào nơi mình đã ghi.

- **Output team tạo ra được:** danh sách việc và lời nhắc.
- **Outcome team chỉ ảnh hưởng được:** việc được làm đúng lúc.
- **Mắt xích yếu nhất:** thay đổi số 2. Nếu hành vi này không đổi, outcome không xảy ra dù output hoàn hảo.

### 2.3 Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Người tự ghi việc (học viên vừa học vừa có việc khác) | Ghi vội ở nơi tiện nhất lúc đó | Không gặp lại việc đúng lúc, mất công tìm, làm trễ | Trực tiếp |
| Người đang chờ việc đó (bạn cùng nhóm, người nhà) | Chờ phần việc được hứa | Bị kẹt, phải hỏi lại | Gián tiếp |
| Người giao việc (giảng viên, TA, trưởng nhóm) | Nhắn hoặc nói yêu cầu và hạn | Phải nhắc lại, nhận bài trễ | Gián tiếp |
| Đơn vị làm app ghi chú | Muốn người dùng quay lại app | Người dùng ghi ở nơi khác | Tăng mức sử dụng. Đây là lợi ích của app, không phải pain của user |

**Actor điều tra trước:** học viên tự ghi việc cần làm cho chính mình.

**Vì sao:** họ vừa tạo ghi chú, vừa phải tìm lại, vừa phải đổi hành vi, và có mặt trong lớp để kể sự kiện gần đây. Điều chưa chắc là họ có phải người chịu pain nặng nhất không: có thể hậu quả rơi vào người đang chờ việc.

### 2.4 Situation & Job

Nghe hoặc thấy một việc phải làm lúc đang bận → muốn không bỏ sót việc đó → ghi vội ở nơi tiện tay (tin nhắn tự gửi, ảnh chụp màn hình, app ghi chú, giấy) → vướng mắc có thể bắt đầu khi cần tới việc đó mà không thấy nó.

**Situation & Job:** Khi được giao hoặc chợt nhớ ra một việc lúc đang dở việc khác, học viên đang cố giữ lại việc đó để làm sau bằng cách ghi vội vào nơi tiện nhất.

**JTBD Hypothesis:** Khi một việc xuất hiện lúc tôi không thể làm ngay, tôi muốn yên tâm rằng mình sẽ gặp lại nó lúc còn kịp, để có thể làm xong đúng hẹn mà không phải giữ nó trong đầu.

### 2.5 Pain

**Pain Hypothesis A (không gặp lại):** Khi ghi vội một việc để làm sau, học viên gặp khó khăn trong việc quay lại với nó đúng lúc vì ghi chú nằm rải rác ở nhiều nơi và thiếu ngữ cảnh, dẫn đến mất thời gian tìm, phải hỏi lại người khác hoặc làm trễ.

**Pain Hypothesis B (gặp lại nhưng không làm):** Khi ghi vội một việc để làm sau, học viên gặp khó khăn trong việc bắt tay vào làm vì ghi chú chưa rõ bước đầu tiên hoặc việc khác luôn cấp bách hơn, dẫn đến hoãn tới sát hạn dù vẫn nhớ và vẫn tìm thấy ghi chú.

A và B dẫn tới hai hướng giải quyết khác nhau: nếu B đúng, giúp người ghi gặp lại việc sẽ không thay đổi kết quả.

**Giả thuyết chọn điều tra trước:** A.

**Lý do chọn:** directive đang ngầm dựa vào A, và A bị bác bỏ được chỉ bằng một câu chuyện cụ thể: lúc trễ, họ không thấy ghi chú hay đã thấy mà chưa làm?

### 2.6 Evidence

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Situation có thật | Kể được một lần cụ thể: ghi gì, ở đâu, lúc nào, khi nào cần lại | Chỉ nói "thường thì", không nhớ được lần nào |
| Pain có ý nghĩa | Đã lục nhiều nơi, phải hỏi lại người khác hoặc bỏ dở việc đang làm | Tìm ra trong vài giây, không nhớ là phiền |
| Workaround tồn tại | Tự ghim, tự gửi lại, đặt báo thức, chép sang nơi khác, nhờ người nhắc | Chưa từng thử gì, không thấy cần |
| Consequence tồn tại | Trễ hạn, làm thiếu, làm lại, người khác phải chờ | Việc vẫn xong, không ai bị ảnh hưởng |
| Pattern có lặp | Kể được một lần khác trước đó với diễn biến tương tự | Chỉ xảy ra một lần vì hoàn cảnh đặc biệt |

### 2.7 Chốt

**Problem Hypothesis mang sang Chặng 2:** Khi ghi vội một việc để làm sau lúc đang bận, học viên gặp khó khăn trong việc quay lại với việc đó đúng lúc vì ghi chú nằm rải rác và thiếu ngữ cảnh, dẫn đến mất công tìm, phải hỏi lại hoặc làm trễ.

**Điều gì phải đúng để giả thuyết đứng vững:**

1. Nguyên nhân là họ không gặp lại ghi chú, không phải đã gặp mà hoãn.
2. Chuyện này gây chi phí quan sát được (thời gian, trễ hạn, làm phiền người khác).
3. Nó lặp lại đủ để họ đã tự tìm cách xử lý.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ:**

- Từ 2 trong 3 người tìm thấy hoặc vẫn nhớ việc nhưng chưa làm: chuyển sang điều tra B.
- Từ 2 trong 3 người tìm ra nhanh và không có hậu quả: có thể đây chỉ là bất tiện nhỏ.
- Cách đang dùng đã đủ tốt và họ không tìm cách khác: pain có thể không đủ mạnh.

Các ngưỡng này chỉ dùng để quyết định điều tra gì tiếp. Ba cuộc phỏng vấn không đủ để kết luận validated.

**Giới hạn:** tiêu chí tuyển đã chọn sẵn người từng phải tìm lại ghi chú. Vì vậy việc họ "có phải tìm lại" không được tính là evidence, và không suy ra được tần suất trong cả lớp.

### 2.8 Solution Parking Lot

| Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|
| 1. Chọn một nơi ghi duy nhất, mở lại vào giờ cố định mỗi ngày | Không sử dụng AI |
| 2. Mẫu ghi nhanh bắt buộc ba ô: việc, bước đầu tiên, hạn | Không sử dụng AI |
| 3. Người giao việc gửi yêu cầu kèm lời mời lịch có hạn | Không sử dụng AI |
| 4. Hai bạn cùng nhóm đọc lại việc của nhau cuối ngày | Không sử dụng AI |
| 5. Tìm ghi chú cũ (chữ, ảnh, thoại) bằng câu hỏi tự nhiên | AI |
| 6. Nhận ra việc và hạn ngay lúc ghi, hỏi lại khi thiếu | AI |
| 7. Directive gốc: cuối ngày gom việc từ ghi chú và nhắc | AI |

## 3. Conversation Guide phiên bản cuối

> Trạng thái: **bản v2, đã sửa sau phỏng vấn**. Bảng thay đổi chi tiết ở mục 3.8.

### 3.1 Big 3

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|
| 1. Từ lúc ghi tới lúc cần lại, họ đã đi qua những bước nào? | Nơi ghi, nơi đã tìm, số bước, cách đang dùng | Tìm ra ngay ở nơi đầu tiên |
| 2. **(Câu đáng sợ)** Việc bị kẹt vì không gặp lại ghi chú, hay đã gặp mà chưa làm? | Thời điểm nhớ ra hoặc thấy lại, và hành động ngay sau đó | Đã thấy hoặc vẫn nhớ mà vẫn hoãn: B mạnh hơn A |
| 3. Chuyện đó khiến họ mất gì, và họ đã làm gì sau đó? | Hậu quả thật, thay đổi đã thực hiện, lần lặp trước | Không mất gì, không đổi gì |

### 3.2 Tuyển người

**Tiêu chí:** Chúng tôi cần nói chuyện với người đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại, trong vòng 7 ngày gần đây.

**Recruitment check** (không tính là evidence chính): "Trong 7 ngày vừa rồi, có lần nào bạn ghi lại một việc phải làm, ở bất kỳ đâu, rồi sau đó phải tìm lại nó không?"

### 3.3 Lời mở đầu

"Cảm ơn bạn. Mình đang tìm hiểu cách mọi người xoay xở với những việc phải làm hằng ngày. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe chuyện đã xảy ra với bạn, khoảng 15 phút. Mình xin phép ghi âm để nghe lại và làm bài tập; bản ghi không chia sẻ công khai, chỉ mình và giảng viên/TA nghe. Bạn có thể dừng bất cứ lúc nào. Bạn đồng ý không?"

Chỉ bấm ghi sau khi họ đồng ý. Khi đã ghi, nhờ họ xác nhận lại: "Bạn xác nhận giúp mình là bạn đồng ý cho ghi âm nhé?"

### 3.4 Story opener

"Kể mình nghe về lần gần nhất bạn ghi lại một việc phải làm lúc đang bận. Bạn bắt đầu từ lúc ghi nhé, rồi sau đó chuyện gì xảy ra với việc đó?"

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng (v2) |
|---|---|
| 1 | "Đến lúc cần lại việc đó, bạn đã làm những gì, theo thứ tự?" |
| 2 | "Từ lúc ghi tới lúc đó, có những lúc nào bạn nghĩ tới hoặc thấy lại việc ấy, và ngay sau đó bạn làm gì?" |
| 3a | "Cuối cùng việc đó kết thúc ra sao?" |
| 3b | "Sau lần đó bạn đã làm gì khác đi, hay vẫn như cũ?" |

### 3.6 Probe bank

Chỉ dùng khi cần đào sâu:

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?" (chấp nhận câu trả lời "không có gì khó")
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?" (chấp nhận câu trả lời "không có")
- "Lần gần nhất trước đó là khi nào? Lần đó diễn ra thế nào?"

### 3.7 Ba phản xạ khi data lệch

| User đưa ra | Phản xạ | Câu quay lại evidence |
|---|---|---|
| Lời khen | Deflect | "Cảm ơn bạn. Quay lại lần đó, bạn làm gì tiếp theo?" |
| Câu chung chung hoặc lời hứa tương lai | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

**Không nói trong phỏng vấn:** AI, tự động, gom việc, nhắc việc, tên tính năng, "bạn có muốn", "bạn có dùng". Nếu user tự nhắc tới những thứ này thì hỏi tiếp họ đã làm gì, không giải thích.

**Phân công:**

| Interviewer | Interviewee (mã) | Đúng tiêu chí tuyển? |
|---|---|---|
| Nguyen Tuan Bach | P1 (Vũ, ngoài nhóm) | Có |

Ghi chú: nhóm hiện chỉ có 1 thành viên (Nguyen Tuan Bach) nên một mình bạn đảm nhận lượt phỏng vấn.

Cách liên lạc của interviewee (cần cho ngày 19) lưu trong tài liệu riêng của nhóm, không đưa vào repo.

### 3.8 Thay đổi sau phỏng vấn

| Câu ở v1 | Chuyện gì đã xảy ra khi hỏi | Câu ở v2 | Vì sao sửa |
|---|---|---|---|
| Story opener: "Kể mình nghe về lần gần nhất bạn ghi lại một việc rồi sau đó phải tìm lại nó." | P1 chững lại, hỏi lại "ý bạn là phải tìm lại á?" → câu mở đã mặc định là có việc phải tìm lại, dễ ép user xác nhận giả thuyết A | "Kể mình nghe về lần gần nhất bạn ghi lại một việc phải làm lúc đang bận, rồi sau đó chuyện gì xảy ra với việc đó?" | Bỏ giả định "phải tìm lại" để không dẫn dắt; để user tự kể chuyện A hay B |
| Câu 3: "Cuối cùng việc đó kết thúc ra sao, và sau lần đó bạn đã làm gì khác đi?" | P1 trả lời nửa đầu (kết thúc) rồi quên mất nửa sau (đổi hành vi), phải hỏi lại | Tách thành 3a "Cuối cùng việc đó kết thúc ra sao?" và 3b "Sau lần đó bạn đã làm gì khác đi, hay vẫn như cũ?" | Một câu hỏi hai ý khiến user bỏ sót một ý |

## 4. Practice Reflection

Tự viết sau khi đọc lại tin nhắn và note, kèm số tin nhắn để TA đối chiếu.

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** Câu "Đến lúc cần lại việc đó, bạn đã làm những gì, theo thứ tự?" (tin số 3) — buộc P1 kể lại trình tự mở Zalo, kéo xuống, đọc lại, thay vì trả lời chung chung.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** Lần sau phải hỏi ngay "lúc đó bạn mất bao lâu?" (tin số 4) thay vì bỏ lỡ; và tuyệt đối không gợi ý giải pháp như câu "nếu có cái gì tự gom việc giúp bạn thì sao?" (tin số 9) vì nó chỉ nhận về lời khen, không phải evidence.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** Sửa story opener cho bớt giả định "phải tìm lại" và tách câu 3 thành 3a/3b (xem mục 3.8), vì P1 chững lại ở opener và bỏ sót ý ở câu 3.

## 5. AI Support Log

| Phần | AI (Claude Code) đã làm gì | Điểm sai hoặc hời hợt | Học viên/nhóm đã tự sửa thế nào |
|---|---|---|---|
| Mục 1, case | Đề xuất Case 5, học viên xác nhận chọn | AI tự rà: chọn case trước khi biết nhóm có người phù hợp để phỏng vấn | Nhóm xác nhận có sẵn P1 (Vũ) đúng tiêu chí tuyển trong 7 ngày gần đây nên giữ Case 5 |
| Mục 2, Problem Hypothesis Brief | Viết toàn bộ nội dung theo mẫu | AI tự rà: hậu quả gộp ba ý (mất công tìm, hỏi lại, trễ) nên khó bác bỏ từng ý; actor "học viên" còn rộng | Nhóm thu hẹp actor còn "học viên tự ghi việc cho chính mình", và tách hậu quả thành ý chính (mất công tìm) khi viết câu chốt |
| Mục 3, Conversation Guide v1 | Viết toàn bộ guide và câu hỏi v1, rà lỗi dẫn dắt và lộ solution | AI tự rà: câu 3 hỏi hai ý một lúc; story opener đã mặc định có việc phải tìm lại; lời mở đầu chỉ nói ghi âm, chưa hợp với tin nhắn | Sửa theo mục 3.8 (tách câu 3, bỏ giả định ở opener); đổi lời mở đầu sang xin phép dùng tin nhắn thay vì chỉ ghi âm |
| `interview/notes.md` | Tạo khung trống, không có nội dung phỏng vấn | Không có nội dung để sai | Điền facts từ buổi phỏng vấn P1, tách rõ facts và diễn giải |
| `interview/breakdown.md` | Tạo bảng trống, không có nội dung phỏng vấn | Không có nội dung để sai | Bóc tách từng tin nhắn, gắn nhãn tín hiệu, đối chiếu Evidence Map |
| Mục 4, Reflection | Để trống ba câu trả lời | AI để trống vì cần chính trải nghiệm của người phỏng vấn | Tự viết dựa trên tin số 3, 4, 9 để TA đối chiếu |
