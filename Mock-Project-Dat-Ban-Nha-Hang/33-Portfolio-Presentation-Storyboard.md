# 33 — Storyboard portfolio BA trong 5 phút

## Mục đích và giới hạn

Tài liệu này là **storyboard** để luyện trình bày case study khi phỏng vấn. Deck mới [BA Portfolio — Reservation Case Study Template](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd) có 6 slide; nội dung đã được điền và screenshot cả 6 slide được kiểm tra ngày 04-12-2026. Slide 4–6 có speaker notes; ô evidence cá nhân vẫn để trống. Deck cũ tại URL trước không còn là bản tham chiếu hiện hành. Mọi stakeholder, vấn đề, dữ liệu và quyết định trong dự án đặt bàn đều là giả lập; deck do trợ lý chuẩn bị không chứng minh người học tự thực hiện. Trước khi dùng khi ứng tuyển, tạo bản sao, thay phần evidence bằng artifact bạn đã tự sửa/tự chạy, và chỉ trình bày nội dung bạn giải thích được.

**Đối tượng:** người phỏng vấn BA/BA Lead. **Thời lượng:** 5 phút trình bày + phần hỏi đáp. **Mục tiêu:** thể hiện cách tư duy, truy vết và nhận diện giới hạn, không tuyên bố kết quả kinh doanh.


## Bài thực hành Figma: sửa deck và tự QA

Dùng deck Figma Slides 6 slide ở trên làm **bản tham khảo do trợ lý tạo**. Tạo một bản sao trong workspace của bạn để thực hành; không ghi nhận bản gốc là sản phẩm cá nhân.

1. Đọc 6 slide và speaker notes; chọn một claim, tìm artifact/nguồn nào có thể chứng minh claim đó.
2. Cá nhân hóa ít nhất một slide bằng artifact hoặc phân tích do chính bạn làm. Gắn nhãn dữ liệu giả lập và ghi rõ quyết định nào còn mở; giữ các ô evidence trống nếu chưa có bằng chứng.
3. Trình chiếu lại bản sao và kiểm tra: đủ 6 slide, không tràn/cắt chữ, thứ bậc tiêu đề nhất quán, chữ phụ đọc được ở chế độ trình chiếu.
4. Lưu liên kết bản sao hoặc file export, ảnh chụp phần bạn chỉnh, và ghi 3–5 dòng về thay đổi, nguồn evidence cùng giới hạn.

**Tiêu chí hoàn tất:** người khác mở được bản sao, đọc được nội dung, thấy rõ đâu là giả lập, và bạn có thể giải thích ít nhất một trade-off bằng artifact/source. Chỉ tự chấm kỹ năng sau khi artifact cá nhân đã được tạo; khi gửi lại, mình sẽ review theo checklist này.
## Slide 1 — Case study đặt bàn nhà hàng

**Thời lượng:** 20 giây

**Trên slide:**

- BA practice case study — Restaurant Reservation
- Mô phỏng cá nhân · không phải dự án khách hàng thật
- Trọng tâm: từ vấn đề giả định đến yêu cầu có thể kiểm chứng

**Gợi ý hình:** ảnh chụp/crop từ BPMN hoặc story map, chỉ dùng sau khi tự mở file và xác minh dễ đọc.

**Lời nói:** “Tôi xin trình bày case study cá nhân để luyện BA end-to-end. Bối cảnh và stakeholder đều giả lập; tôi tập trung trình bày phương pháp phân tích và những gì cần kiểm chứng trước triển khai.”

## Slide 2 — Yêu cầu giải pháp chưa phải problem statement

**Thời lượng:** 45 giây

**Trên slide:**

- Sponsor giả lập nói: “Làm app để khỏi trùng bàn.” Đây là đề xuất giải pháp.
- **Reported:** sponsor muốn app; chưa có evidence xác nhận đã xảy ra booking trùng.
- **Hypothesis:** có thể dữ liệu booking bị ghi trùng hoặc trạng thái chưa rõ.
- **Need — draft:** giúp nhà hàng xử lý yêu cầu chính xác và cho khách biết trạng thái.
- Bước tiếp theo: hỏi một trường hợp cụ thể, quy trình hiện tại và nguồn có thể kiểm tra.

**Lời nói:** “Tôi chưa dùng câu ‘làm app’ làm problem statement. Tôi tách lời kể, giả thuyết và need nháp; sau đó kiểm tra một tình huống cụ thể trước khi đề xuất giải pháp.”

## Slide 3 — Bằng chứng cần khớp với câu hỏi

**Thời lượng:** 45 giây

**Trên slide:**

- Booking có thật sự xung đột? Xin booking và status history đã khử định danh; Operations/data owner xác nhận nguồn.
- Khách đã được thông báo gì? Xem mẫu tin hoặc log gửi đã che PII; Operations xác nhận kênh.
- Tần suất và tác động là bao nhiêu? Thống nhất khoảng thời gian, định nghĩa và mẫu số với Sponsor/data owner.
- Case chưa có dữ liệu thật; đây là kế hoạch thu thập, không phải kết quả.

**Lời nói:** “Mỗi nguồn trả lời một câu hỏi khác nhau. Status history cho biết hệ thống ghi nhận gì, không tự giải thích nguyên nhân; log gửi cho biết nội dung đã gửi, không chứng minh khách đã đọc hoặc hiểu.”

## Slide 4 — So sánh lựa chọn trước khi chốt giải pháp

**Thời lượng:** 50 giây

**Trên slide:**

- **A — Quy trình:** chuẩn hóa cách làm hiện tại; kiểm tra handoff, cập nhật trùng và công sức mỗi ca.
- **B — Form + queue:** gom yêu cầu và trạng thái; kiểm tra kênh, quyền truy cập và ai chốt capacity/PENDING.
- **C — Pilot:** thử có giới hạn trước khi đầu tư; chốt owner, outcome, guardrails và điều kiện dừng.
- Chưa chọn option thắng vì thiếu baseline, ước tính chi phí và quyết định của người có thẩm quyền.

**Lời nói:** “Tôi so sánh một thay đổi quy trình, một phương án form/queue và một pilot có giới hạn. Chúng đều là lựa chọn cần đánh giá; chưa có dữ liệu để tuyên bố phương án nào tốt nhất.”

## Slide 5 — Một lát truy vết có thể kiểm thử

**Thời lượng:** 60 giây

**Trên slide:**

```text
Need · Draft: khách cần biết yêu cầu đã được nhận, chưa phải bàn đã xác nhận
  → FR-04 · Draft: sau submit hợp lệ, hiển thị mã và trạng thái PENDING
  → AC · Draft: response/UI có mã và PENDING; không gọi đó là CONFIRMED
  → Test design: gửi request mock hợp lệ, đối chiếu mã và status
  → Evidence: Actual ________ / Verdict: Not run cho tới khi người học tự thực hiện
```

- FR-04 và response `201/PENDING` là mẫu/mock, chưa phải policy được duyệt.
- Giữ actual result trống cho tới khi người học tự chạy và lưu bằng chứng.

**Lời nói:** “Lát truy vết cho thấy need, requirement, AC và test design phải dùng cùng một ý nghĩa trạng thái. Response mock giúp luyện cách đối chiếu; nó không chứng minh người học đã chạy test hay stakeholder đã duyệt policy.”

## Slide 6 — Quyết định còn mở; evidence cá nhân để trống

**Thời lượng:** 80 giây

**Trên slide:**

- **DEC-01:** `PENDING` có giữ capacity không, trong bao lâu, ai có quyền chốt? Cần Product/Operations xác nhận.
- **AUTHZ-01:** ai được xem hoặc đổi trạng thái? Cần Product cùng Security/Engineering xác nhận; mock chưa mô hình hóa user thiếu quyền.
- **Pilot:** chốt outcome, guardrails, nguồn actual, owner và điều kiện dừng với Sponsor/Operations/Data.
- **Worked example — readiness gate (assistant-run mock, không phải evidence cá nhân):** API-03 trả `409 SLOT_UNAVAILABLE` và assertion của Postman đạt trên mock. Tuy vậy, party size 12 vượt cả hai cách diễn giải capacity đang tranh luận nên kết quả không phân biệt được policy `PENDING`. Vì policy còn mở, **UAT sign-off chưa sẵn sàng**; **release readiness chưa được đánh giá**; **benefit review chưa chạy**. Khuyến nghị: tiếp tục discovery, chốt policy với owner rồi chạy UAT phân biệt được các phương án; chưa có căn cứ go-live hay claim benefit.
- **Evidence của bạn:** artifact/link/version, ngày và phần việc tự làm, source/decision, actual/verdict hoặc `Not run/Blocked`, giới hạn và bước tiếp theo.
- Đây là case giả lập và template do trợ lý tạo; chưa có khách hàng thật, production release hay outcome xác nhận.

**Lời nói:** “API-03 pass chỉ cho biết assertion khớp với phản hồi của mock; request 12 chỗ không phân biệt được policy capacity nào đúng. Vì thế tôi chưa khuyến nghị go-live, UAT chưa sẵn sàng ký, release readiness chưa được đánh giá và benefit chưa được review. Bước tiếp theo là xin owner chốt policy rồi thiết kế UAT có khả năng phân biệt. Các quyết định capacity và authorization vẫn mở; phần evidence cá nhân tiếp tục để trống cho tới khi bạn tự làm và lưu bằng chứng.”

## Chuẩn bị trước khi trình bày

1. Chọn tối đa 3 artifact bạn **đã tự mở, chỉnh và có thể chứng minh**; thêm ảnh chụp/version/link có thể truy cập.
2. Xác minh mọi link, quyền xem, nhãn dữ liệu giả lập và không có PII/secret.
3. Dùng một ví dụ xuyên suốt; không đọc danh sách tool như thể tên tool tự chứng minh năng lực.
4. Tập 5 phút có bấm giờ; bỏ chi tiết nếu quá giờ thay vì thu nhỏ chữ.
5. Chuẩn bị trả lời: “Bạn đã tự làm phần nào?”, “Bạn sẽ xác minh giả định nào đầu tiên?”, “Vì sao chưa thể kết luận solution/KPI?”, “Nếu capacity policy thay đổi thì artifact nào bị ảnh hưởng?”

## Checklist reviewer

| Tiêu chí | Đạt khi |
|---|---|
| Tính trung thực | Nhãn case study giả lập được thấy ngay; không nhận KPI mô phỏng là kết quả thật |
| Tư duy BA | Problem/need/solution tách rõ; có stakeholder/evidence/open question |
| Requirement quality | Có source/ID/owner/status và AC kiểm thử được |
| Traceability | Một luồng cụ thể nối tới UAT/evidence, không chỉ liệt kê tài liệu |
| Giao tiếp delivery | Phân biệt trách nhiệm BA, Product, Engineering, QA/Operations |
| Trình bày | 5 phút, một câu chuyện, artifact đọc được và link mở được |

## Nối với dự án

Tham khảo [Portfolio Case Study](./18-Portfolio-Case-Study.md), [BA Tool Mastery Tracker](./24-BA-Tool-Mastery-Tracker.md), [UAT API](./05-API-and-UAT.md), [lab Context → BPMN](./37-Context-to-BPMN-Bridge-Lab.md), [Gap Analysis worksheet](./38-Gap-Analysis-Practice-Worksheet.md) và [Concurrency/Retry](./31-Concurrency-Idempotency-va-Test-Design.md). Bản trình bày cá nhân cuối cùng chỉ nên đưa claim “tôi đã làm” khi người học có thể mở artifact/version và giải thích evidence.

## Hỏi đáp phỏng vấn sau presentation

Trả lời theo cấu trúc **claim → evidence → limit → next step**. Chỉ điền phần trong ngoặc sau khi có việc tự làm thật.

### “Phần nào bạn trực tiếp làm?”

> “Đây là case study cá nhân giả lập, có AI hỗ trợ tạo bản nháp. Tôi trực tiếp làm [artifact/task cụ thể], sửa [thay đổi cụ thể] vì [lý do], và có thể mở [file/version/evidence] để giải thích. [Phần nào chưa tự làm] là template hoặc draft, nên tôi không tính là bằng chứng năng lực của mình.”

Nếu chưa tự sửa artifact nào, trả lời thẳng: “Tôi chưa thể nhận phần này là kinh nghiệm thực hành độc lập. Hiện tôi đang bắt đầu lab [draw.io/Postman/Excel] và sẽ bổ sung evidence sau.” Không dùng câu chuyện role-play giả lập như interview thật.

### “Vấn đề này đã được khách hàng xác nhận chưa?”

> “Chưa. Bối cảnh và stakeholder trong case study đều giả lập. Tôi xem bỏ lỡ request/handoff là giả thuyết; ngoài dự án học tập, tôi sẽ kiểm tra case gần nhất, quan sát ca làm, hỏi nhiều vai trò và tìm baseline có định nghĩa trước khi chốt problem statement.”

### “Tại sao bạn chọn app đặt bàn?”

> “Trong case này, app là option được dùng để luyện phân tích, chưa phải phương án được duyệt. Tôi sẽ so sánh với chuẩn hóa sổ, inbox chung hoặc queue hiện có theo outcome, rủi ro, vận hành và chi phí; sponsor quyết định sau khi xem evidence.”

### “Tại sao policy capacity/PENDING còn TBD?”

> “Đơn vị capacity, trạng thái nào giữ chỗ và thời hạn giữ ảnh hưởng trực tiếp tới khả năng nhận khách. Tôi ghi open question và owner cần quyết định thay vì tự chọn rule. Sau khi rule được duyệt, tôi sẽ cập nhật BRULE/decision table, API contract, AC, UAT và test dữ liệu/concurrency liên quan.”

### “KPI cho thấy pilot thành công không?”

> “Không. Workbook chứa số liệu giả lập để luyện công thức, không phải pilot hay outcome thật. Muốn kết luận cần baseline/pilot thật, định nghĩa metric nhất quán, nguồn dữ liệu đáng tin, thời gian so sánh phù hợp và xem yếu tố gây nhiễu.”

### “Làm sao chứng minh không overbook khi nhiều khách submit cùng lúc?”

> “UAT đơn request không đủ. Tôi viết invariant business là tổng chỗ cấp không vượt capacity, phối hợp QA/Engineering thiết kế test đồng thời và kiểm tra reservation/history/occupancy sau nhiều lần chạy. Cơ chế kỹ thuật và tải mục tiêu cần owner kỹ thuật/business chốt.”

### “Nếu scope thay đổi, bạn làm gì?”

> “Tôi ghi change request, làm rõ need/value/urgency, truy impact qua BR, requirement, model, API/data, tests, training và operation; đưa option/cost/risk cho decision owner. Tôi không âm thầm sửa baseline nếu chưa có quyết định.”

### “Bạn dùng công cụ nào thành thạo?”

> “Tôi mô tả đúng level theo evidence: [tool], tôi tự làm [nhiệm vụ], tạo [artifact], phát hiện/sửa [vấn đề], reviewer/evidence là [link]. Tôi chưa tuyên bố thành thạo tool chỉ vì đã có file mẫu hoặc đã đọc hướng dẫn.”

### “Bạn sẽ làm gì khác nếu bắt đầu lại?”

> “Tôi sẽ xác minh [assumption quan trọng nhất] sớm hơn bằng [nguồn/hoạt động], vì nó ảnh hưởng [policy/solution/test]. Tôi cũng sẽ thu được evidence cá nhân rõ hơn bằng cách [artifact tự làm/review/actual result].”

## Red flags khi trả lời

- Nói “khách hàng cần app” khi chưa phỏng vấn/quan sát hoặc chưa so sánh options.
- Trình bày số liệu mô phỏng như kết quả pilot.
- Nói “đã test” khi chỉ viết test case mà chưa chạy.
- Nói “thành thạo Jira/Figma/SQL” nhưng không chỉ ra task, artifact và evidence.
- Nhận quyết định capacity, security hoặc architecture thay người có thẩm quyền/chuyên môn.

## Phụ lục — Nội dung cho deck Figma Slides 6 slide

Deck [BA Portfolio — Reservation Case Study Template](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd) là template do trợ lý tạo. Cập nhật 04-12-2026: slide 4–6 đã được chuyển vào deck, có speaker notes và được xem screenshot cùng slide 1–3; footer và số trang ở slide bìa đã tăng tương phản. Các ô evidence cá nhân vẫn để trống. Toàn bộ case là giả lập, không phải bằng chứng người học đã tự làm.

### Slide 4 — So sánh option trước khi chọn giải pháp

**Thông điệp:** app đặt bàn chưa phải quyết định; cần so với phương án quy trình và pilot có kiểm soát.

| Option | Có thể giúp gì | Cần kiểm chứng trước khi chấm |
|---|---|---|
| A. Chuẩn hóa quy trình và sổ theo dõi hiện có | Ít thay đổi công nghệ; có thể làm rõ bàn giao/status | Tần suất yêu cầu bị bỏ sót; cách tránh hai người cùng cập nhật; công sức theo ca |
| B. Form tiếp nhận và queue cho nhân viên | Gom request và trạng thái vào một nơi | Kênh hiện dùng; quyền truy cập; tích hợp; ai quyết định capacity/PENDING |
| C. Pilot vận hành có giới hạn trước khi đầu tư | Học về volume, exception và nhu cầu thật | Người sở hữu pilot; phạm vi/thời gian; guardrail; cách ghi actual và dừng pilot |

**Không gán điểm hoặc tuyên bố option thắng:** hiện chưa có baseline, cost estimate hay stakeholder decision. Đánh giá các option theo outcome, rủi ro vận hành, privacy/access, feasibility, chi phí, khả năng đảo ngược và evidence còn thiếu.

**Lời nói:** “Tôi chưa chọn app. Tôi sẽ xác minh quy trình và tần suất trước, rồi so sánh các option với người chịu trách nhiệm nghiệp vụ và vận hành.”

### Slide 5 — Một lát trace có thể kiểm thử

```text
Need (draft): khách cần biết request đã được nhận và đang ở trạng thái nào
  → FR-04 (draft): hiển thị reservation code và trạng thái sau submit hợp lệ
  → AC (draft): response/UI có code và PENDING; không gọi là CONFIRMED
  → Test design: gửi request giả lập hợp lệ, đối chiếu code/status trong response
  → Evidence: actual còn trống cho tới khi người học tự chạy và lưu kết quả
```

- `FR-04` và ví dụ status trong repo là mẫu; policy cần owner xác nhận trước khi làm oracle chính thức.
- Postman request `01 - Create reservation - valid request` kiểm tra mock theo response dự kiến `201`/`PENDING`; mock không phải production.
- Mã trả về chỉ chứng minh request mock tạo record theo implementation hiện tại; không chứng minh bàn đã được giữ/xác nhận.

**Lời nói:** “Tôi nối nhu cầu với requirement, AC và cách kiểm thử. Tôi giữ actual riêng để không biến ví dụ trong collection thành kết quả do mình chạy.”

### Slide 6 — Quyết định còn mở và evidence cá nhân

**Quyết định/open question trong case:**

- `DEC-01`: `PENDING` có giữ capacity không, trong thời hạn nào, ai có thẩm quyền chốt?
- `AUTHZ-01`: role nào được xem/confirm/reject? Mock hiện chưa mô hình hóa nhân viên đã đăng nhập nhưng thiếu permission.
- Pilot (nếu có): outcome/guardrail, owner, nguồn actual và điều kiện dừng cần được xác định trước.
- **Readiness gate — worked example do trợ lý chạy trên mock:** API-03 trả `409 SLOT_UNAVAILABLE` và Postman assertion đạt. Request party size 12 vượt cả hai cách diễn giải capacity nên không phân biệt được policy `PENDING`. UAT chưa sẵn sàng sign-off; release readiness chưa được đánh giá; benefit review chưa chạy. Tiếp tục discovery, chốt policy với owner và thiết kế lại test có khả năng phân biệt; chưa có căn cứ go-live/claim benefit. Đây không phải evidence cá nhân.

**Ô evidence để người học tự điền:**

```text
Artifact/link + version:
Ngày và phần việc tôi trực tiếp làm:
Source/decision tôi dựa vào:
Actual result và verdict (hoặc Not run/Blocked):
Giới hạn và điều tôi sẽ làm tiếp:
```

Để trống ô evidence tới khi người học tự tạo artifact hoặc tự chạy lab. Không dùng slide mẫu, số liệu seed, hay output do trợ lý tạo để tự nhận kỹ năng cá nhân.

**Lời nói:** “API assertion pass trên mock không đồng nghĩa nghiệp vụ đã được UAT sign-off hay đủ điều kiện release. Request 12 không phân biệt được policy capacity, nên cần owner quyết định và một test có tính phân biệt. Tôi chỉ nhận phần mình đã trực tiếp làm và có thể mở bằng chứng; output mock không đại diện nhà hàng thật.”
