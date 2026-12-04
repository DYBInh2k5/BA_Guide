# 02 — Stakeholders & Elicitation

## Stakeholder map

| Stakeholder | Mối quan tâm | Ảnh hưởng | Cách làm việc |
|---|---|---:|---|
| Chủ nhà hàng | Doanh thu, trải nghiệm khách, chi phí | Cao | Phỏng vấn, chốt mục tiêu và chính sách |
| Quản lý ca | Sức chứa, vận hành giờ cao điểm | Cao | Workshop quy trình và ngoại lệ |
| Lễ tân | Tốc độ thao tác, danh sách khách | Cao | Quan sát công việc, prototype review |
| Khách hàng | Đặt nhanh, biết trạng thái | Trung bình | Phỏng vấn ngắn/khảo sát |
| Dev/QA | Logic rõ, trạng thái và ngoại lệ | Trung bình | Refinement, review acceptance criteria |

## Kế hoạch elicitation
1. Xem sổ đặt bàn và các kênh hiện tại (document analysis).
2. Quan sát một ca thường và một giờ cao điểm.
3. Phỏng vấn chủ/quản lý, lễ tân và 3–5 khách.
4. Workshop xác định trạng thái, chính sách và ngoại lệ.
5. Vẽ quy trình As-Is/To-Be, xác nhận bằng ví dụ cụ thể.

### Evidence log — sự cố “hai nhóm cùng lúc 19:30”

Ví dụ dưới đây chỉ dựa trên role-play trong chat; đây là lời kể giả lập, không phải sự cố hay dữ liệu nhà hàng thật.

Sơ đồ editable đi kèm: [Double-Booking Incident Stakeholder/Evidence Map](./Double-Booking-Incident-Stakeholder-Evidence-Map.drawio). Đây là bản mẫu do trợ lý soạn để luyện stakeholder discovery, không phải bằng chứng cá nhân của người học.

| ID | Claim / câu hỏi | Nguồn và loại | Trạng thái evidence | Bước xác minh tiếp |
|---|---|---|---|---|
| E-01 | Hai nhóm cùng nói họ đã đặt lúc 19:30 | Chị Lan trong role-play; lời nhớ lại | Reported, chưa đối chiếu | Xin ngày/ca cụ thể; so sánh hai booking đã khử định danh và nội dung đã gửi cho từng nhóm |
| H-01 | Hai booking được gán cùng một bàn | Giả thuyết BA | Chưa có evidence | Hỏi nhà hàng có gán bàn cố định không; kiểm tra lịch bàn và thời điểm gán |
| H-02 | Tổng khách vượt sức chứa của slot | Giả thuyết BA khác với H-01 | Chưa có evidence; không suy ra từ “cùng giờ” | Đối chiếu số khách, capacity policy đã duyệt và các booking cùng slot |
| H-03 | Một khách gửi lại tạo request thứ hai | Giả thuyết BA khác với H-01/H-02 | Chưa có evidence | Đối chiếu request/reference ID, thời gian gửi và retry log đã khử định danh; xem [lab API retry](./47-API-Timeout-Retry-Reconciliation-Lab.md) để phân biệt request ID với idempotency key |
| Q-01 | Mỗi nhóm được báo điều gì: đã nhận request hay đã xác nhận bàn? | Open question | Chưa trả lời | So nội dung xác nhận và lịch sử trạng thái; hỏi nhân viên ca đó |

Khi lập evidence log, ghi riêng **reported claim**, **hypothesis** và **open question**; thêm ngày, người cung cấp, artifact nguồn, người chịu trách nhiệm follow-up và kết quả xác minh khi có. Không lưu tên/số điện thoại khách vào bài tập hoặc portfolio; dùng mã giả danh và bản trích xuất đã khử định danh theo quy định của tổ chức. Không đánh dấu hypothesis là fact chỉ vì nhiều người nhắc lại cùng một câu chuyện.

**Bài tập:** chọn một hàng H-01/H-02/H-03, viết một câu hỏi trung lập để kiểm tra và chỉ ra artifact nào có thể trả lời. Nếu không có artifact hoặc quyền truy cập, ghi rõ blocker thay vì tự điền kết quả.

### Interview guide ngắn — truy lại một sự cố được kể

**Mở đầu:** “Em muốn hiểu đúng trường hợp chị vừa nhắc để phân biệt điều đã xảy ra với nguyên nhân mình còn cần kiểm tra. Đây là bài tập mô phỏng; nếu làm với dữ liệu thật, mình chỉ xem nội dung đã được phép truy cập và đã xóa thông tin nhận dạng khách. Em xin ghi chú nguồn và điều chưa rõ, chưa chọn giải pháp ở buổi này.”

Hỏi từng câu một; chọn follow-up theo câu trả lời, không đọc cả danh sách như bảng kiểm:

1. “Chị có thể nhớ sự việc đó xảy ra ngày/ca nào và mỗi nhóm đã nói gì khi đến không?”
2. “Theo chị nhớ, mỗi nhóm đã được nhà hàng nói điều gì trước khi đến?”
3. “Ai đã nhận và xử lý từng yêu cầu? Chị có thể chỉ giúp bước đầu tiên mình nên kiểm tra với nhân viên nào không?”
4. “Khi chị nói ‘trùng bàn’, chị mô tả chính xác chuyện gì đã xảy ra?”
   - **Follow-up nếu câu trả lời chưa làm rõ:** “Trong hồ sơ, mỗi yêu cầu có gán bàn cụ thể hay chỉ ghi khung giờ và số khách?”
5. “Có hồ sơ nào được phép đối chiếu để xác nhận thời điểm gửi, nội dung phản hồi và trạng thái của từng yêu cầu không?”
6. Sau khi nghe xong, paraphrase: “Em đang hiểu rằng …; phần … vẫn là điều mình chưa xác minh. Em hiểu đúng chưa, và ai có thể bổ sung?”

Câu 4 trước tiên để stakeholder tự định nghĩa “trùng bàn”; chỉ dùng follow-up sau nếu vẫn cần phân biệt booking cùng một bàn với ghi nhận theo khung giờ/số khách. Câu 5 tìm nguồn kiểm chứng; câu 6 cho stakeholder cơ hội sửa phần BA hiểu sai. Không suy ra nguyên nhân chỉ từ một lời kể, không xin thông tin nhận dạng thật để đưa vào workbook/portfolio, và không tự gán quyền duyệt policy cho người được phỏng vấn.

### Chọn evidence khớp với claim

Không có một loại nguồn luôn mạnh nhất; hãy chọn nguồn có thể trả lời đúng câu hỏi và ghi rõ giới hạn:

| Claim cần kiểm tra | Evidence phù hợp | Evidence đó không tự chứng minh |
|---|---|---|
| Hai request có cùng trạng thái trong hệ thống vào thời điểm sự cố? | Hai record/reference đã khử định danh và lịch sử trạng thái tại thời điểm đó | Khách đã đọc/hiểu phản hồi; quy trình được phê duyệt |
| Mỗi nhóm đã nhận thông điệp gì? | Nội dung phản hồi gửi đi, delivery evidence nếu có, và hỏi người nhận trong bối cảnh được cho phép | Nhà hàng đã dành bàn cụ thể nếu thông điệp chỉ nói đã nhận request |
| Nhân viên thường xử lý request ra sao? | Quan sát nhiều trường hợp/ca phù hợp, hướng dẫn hiện hành và phỏng vấn người trực tiếp làm | Quy tắc chính thức hoặc quyền quyết định |
| Quy tắc capacity/confirmation nào đang có hiệu lực? | Policy/decision có owner, approver, version và ngày hiệu lực | Quy trình thực tế luôn tuân thủ policy đó |

Một lời kể là evidence rằng stakeholder đã báo điều đó; nó có thể đủ để mở câu hỏi discovery, nhưng chưa tự xác minh nguyên nhân/tần suất. Một record hệ thống cũng chỉ phản ánh những gì hệ thống ghi lại. Ghi riêng **claim**, **source**, **thời điểm/phạm vi**, **giới hạn**, và **quyết định/evidence còn cần**.

## Câu hỏi cho chủ/quản lý
- Hiện đặt bàn đi qua những kênh nào? Ai chịu trách nhiệm xác nhận?
- Trường hợp nào được xem là trùng bàn? Xin ví dụ gần nhất.
- Khung giờ, thời lượng giữ bàn, sức chứa và buffer giữa lượt là bao nhiêu?
- Khi hết chỗ, nhân viên đề xuất giờ khác hay từ chối?
- Thành công sau 1 tháng sẽ được đo bằng chỉ số nào?

## Câu hỏi cho lễ tân
- Bạn cần nhìn thấy thông tin gì để xử lý một yêu cầu?
- Có thể sửa số người/giờ sau khi xác nhận không? Ai được phép?
- Cách xử lý khách đến trễ, đổi bàn, khách không đến?
- Điều gì khiến thao tác hiện tại chậm hoặc dễ nhầm?

## Câu hỏi cho khách
- Bạn thường đặt bàn trước bao lâu và qua kênh nào?
- Thông tin nào cần biết trước khi gửi yêu cầu?
- Bạn muốn xác nhận ngay hay chấp nhận chờ nhân viên duyệt?
- Bạn mong nhận thông báo qua email, SMS hay kênh khác?

## Kỹ thuật BA cần thực hành
Phân biệt stated solution với underlying need; hỏi “vì sao” và dùng ví dụ gần nhất; ghi lại fact/assumption/open question riêng; paraphrase và xin stakeholder xác nhận.

## Worksheet — workshop làm rõ trạng thái booking (45 phút)

Đây là agenda luyện tập cho case study mô phỏng. Mục tiêu là làm rõ một quyết định cụ thể, không ép nhóm phải thống nhất mọi chính sách trong một buổi. Ví dụ chủ đề: **`PENDING` nghĩa là gì, và trạng thái đó ảnh hưởng thế nào tới việc giữ sức chứa?** Chỉ người có thẩm quyền được xác minh mới chốt business policy.

### Trước buổi họp

- **Decision cần làm rõ:** viết thành một câu hỏi có phạm vi, ví dụ: “Khi request ở `PENDING`, hệ thống có giữ chỗ trong capacity không?”
- **Người tham gia:** người có quyền quyết định (hoặc ghi rõ chưa xác định), người trực tiếp xử lý booking, BA facilitator, note-taker; mời engineering/QA khi cần làm rõ tác động hệ thống và kiểm thử.
- **Pre-read/evidence:** trạng thái hiện có, 2–3 scenario đã khử định danh hoặc dữ liệu giả, rule/policy hiện hành nếu có, sơ đồ quy trình đang dùng. Ghi nguồn và giới hạn; không gửi dữ liệu khách thật vào bài tập.
- **Phân vai:** facilitator giữ câu hỏi trung lập và timebox; note-taker ghi quyết định, nguồn, người duyệt và câu chưa chốt. Một người có thể kiêm vai trò nếu nhóm nhỏ.
- **Điều kiện đầu ra:** biết quyết định đã được duyệt hay còn mở; nếu chưa biết authority/evidence thì ghi owner follow-up, hạn cần phản hồi và ảnh hưởng.

### Agenda

| Phút | Hoạt động | Câu hỏi/đầu ra |
|---:|---|---|
| 0–5 | Mục tiêu và working agreement | Chốt câu hỏi hôm nay; tách fact, assumption, option và decision; ai có quyền duyệt? |
| 5–15 | Đi qua scenario và evidence | Request đến trước giờ cao điểm thì ai thấy gì, lúc nào, thông báo gì? Nguồn nào xác minh được? |
| 15–30 | Vẽ trạng thái và ngoại lệ | Map `PENDING`, `CONFIRMED`, `REJECTED`, `CANCELLED` theo trigger, actor, thông báo và tác động capacity; đánh dấu chỗ chưa biết. |
| 30–40 | Ghi quyết định và câu còn mở | Với từng câu hỏi: chọn option nếu đủ authority/evidence, hoặc ghi rõ chưa quyết; giao owner và ngày follow-up. |
| 40–45 | Read-back và xác nhận | Đọc lại decision, open question và action; người duyệt xác nhận nội dung/phạm vi hoặc sửa. |

Nếu nhóm bất đồng, facilitator ghi riêng các lựa chọn, lý do, evidence còn thiếu và người có thẩm quyền quyết. Đưa câu ngoài phạm vi vào “parking lot” kèm owner; không coi im lặng hay đa số phiếu là approval nếu governance chưa quy định như vậy.

### Mẫu ghi đầu ra

```text
Workshop:
Ngày / phiên bản:
Câu hỏi và phạm vi:
Người tham gia / vai trò:
Decision owner / approver (đã xác minh hay TBD):
Evidence đã xem / nguồn / giới hạn:

Decision log
- ID:
- Trạng thái: Proposed | Approved | Rejected | Deferred
- Quyết định hoặc option đang xét:
- Lý do / evidence:
- Người quyết và ngày hiệu lực (nếu đã duyệt):
- Artifact bị ảnh hưởng:

Open question / action
- ID và câu hỏi:
- Owner:
- Hành động hoặc evidence cần tìm:
- Hạn phản hồi:
- Ảnh hưởng nếu chưa có câu trả lời:

Read-back: nội dung nào cần sửa hoặc xác nhận thêm?
```

**Ví dụ mô phỏng:** “PENDING có giữ capacity không?” được ghi là `Deferred` nếu chưa xác minh được policy owner. Action có thể là quản lý ca tìm quy trình đang áp dụng và business owner xác nhận; BA không tự biến option thành rule. Khi có câu trả lời, cập nhật decision log và trace tới state model, business rule, acceptance criteria và test scenario.

**Bài tập thực hành:** tự điền worksheet cho một tình huống giả định về khách đổi giờ. Tô nhãn từng câu là `Fact`, `Assumption`, `Decision` hay `Open question`; để trống authority nếu chưa có căn cứ. Đây là bài tập cá nhân, không thay thế bằng chứng bạn đã điều phối workshop thật.
