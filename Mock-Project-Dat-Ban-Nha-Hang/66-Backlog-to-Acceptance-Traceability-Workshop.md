# 66 — Từ change request đến backlog và kiểm thử có truy vết

## Mục tiêu

Thực hành chuyển một đề xuất thay đổi thành các work item có dependency, điều kiện sẵn sàng và đường trace tới kiểm thử. Case này nối [GitHub Issue #2 — CR-02](https://github.com/DYBInh2k5/BA_Guide/issues/2), [decision brief BRULE-02](./28-Decision-Brief-BRULE-02.md), [bài backlog refinement](./49-Backlog-Refinement-va-Story-Splitting-Lab.md) và [bài capacity data request](./65-Capacity-Data-Request-and-Quality-Checklist.md).

Đây là case study giả lập. Issue hiện ghi `Under discovery`; chưa có business approval hay evidence vận hành thật. Bảng và AC dưới đây là scaffold học tập, chưa phải Jira backlog được duyệt.

## 1. Phân biệt trạng thái và loại artifact

| Artifact | Câu hỏi nó trả lời | Trạng thái trong case |
|---|---|---|
| GitHub Issue #2 | Đang theo dõi đề xuất thay đổi nào? | `Open`; nội dung ghi `Under discovery` |
| DR-CAP-01 | Cần xin dữ liệu gì để hỗ trợ quyết định? | Draft; data owner chưa chấp nhận request |
| DEC-01 / BRULE-02 | Business cần chốt policy nào? | Open; chưa có policy version được duyệt |
| Story CAP-01 | Hành vi nào tạo giá trị khi policy đã rõ? | Candidate; chưa Ready |
| AC-CONC-01 | Invariant nào phải được kiểm chứng khi có request đồng thời? | Draft/TBD theo capacity source và policy |
| Test execution | Lần chạy cụ thể cho thấy gì? | Not run nếu chưa có build, oracle và actual evidence |

Issue Open không đồng nghĩa policy đã duyệt. Story đã viết không đồng nghĩa story Ready. Test case đã soạn không đồng nghĩa test đã chạy hoặc Pass.

## 2. Chẻ công việc theo quyết định và outcome

| ID | Loại | Đầu ra cần có | Dependency / readiness |
|---|---|---|---|
| DR-CAP-01 | Discovery task | Inventory capacity source, đơn vị, lịch sử và coverage các kênh liên quan; ghi quality limitation | Data owner và Operations xác nhận scope, source, period và quyền truy cập |
| DEC-01 | Business decision | Chốt trạng thái nào chiếm capacity, thời điểm giữ/giải phóng và xử lý request cạnh tranh | Business authority duyệt policy/version sau khi review evidence và trade-off |
| CAP-01 | Story candidate | Đánh giá request theo capacity policy được duyệt | Chỉ refinement sau khi có policy, capacity source và outcome khi thiếu chỗ |
| AC-CONC-01 | Cross-cutting acceptance / test basis | Chứng minh xử lý đồng thời giữ invariant capacity theo policy | Engineering/QA xác nhận cách tạo concurrency và đo persisted outcome sau khi policy được duyệt |

DR-CAP-01 hỗ trợ DEC-01. DEC-01 là dependency cho CAP-01 và AC-CONC-01. Không gán điểm ưu tiên giả định hoặc kéo CAP-01 vào sprint khi decision gate còn mở.

## 3. Story và acceptance criterion nháp

**CAP-01 — draft:** Là nhân viên xử lý đặt bàn, tôi muốn mỗi request được đánh giá theo capacity policy đã duyệt, để trạng thái request và số chỗ còn lại không mâu thuẫn với quyết định vận hành.

**AC-CONC-01 — draft, chưa phải oracle được duyệt:**

```gherkin
Given capacity source và occupancy policy có version hiệu lực cho slot S
And trạng thái ban đầu cùng các reservation chiếm capacity đã được xác định
When nhiều request cho slot S được xử lý đồng thời
Then tổng occupancy được chấp nhận không vượt capacity theo policy hiệu lực
And từng request có trạng thái lưu để đối chiếu kết quả xử lý
```

Còn phải chốt: resource/slot grain, cách tính capacity, trạng thái chiếm chỗ, thời điểm snapshot, conflict response, retry/idempotency và rule giải phóng. Không tự điền status code, timeout hay expected business outcome khi contract/authority chưa duyệt.

## 4. Traceability slice

```text
CR-02 Issue #2
  → DR-CAP-01 (nguồn/coverage/history)
  → DEC-01 / BRULE-02 (policy authority + version)
  → CAP-01 + AC-CONC-01
  → UAT concurrency scenario
  → actual evidence + decision/sign-off
```

Bài SQL capacity và request UAT-05 hiện là fixture/mock. Chúng có thể chứng minh truy vấn hoặc mock branch chạy theo fixture, nhưng không chứng minh policy thật, capacity đa kênh hay hành vi production.

## 5. Jira hoặc GitHub: ghi work item thế nào

Nếu dùng Jira, giữ Issue #2 làm change/discovery container theo quy ước team; tạo work item riêng cho discovery task và story sau khi scope/project đã được xác định. Gắn liên kết dependency bằng issue link phù hợp, không dùng trường Parent để thay cho quan hệ `blocks`.

Nếu chưa có Jira project, dùng Markdown/CSV staging. Ghi tối thiểu:

- stable ID, summary, type, source issue và owner role;
- status, acceptance criteria hoặc evidence requested;
- dependency, decision ID, risk và review trigger;
- tool link và trạng thái evidence: `Not run`, `Blocked`, `Pass` hay `Fail` theo định nghĩa team.

Không đưa thông tin khách thật, token hoặc raw export vào GitHub.

## 6. Bài thực hành cá nhân

Tạo bản copy riêng rồi điền:

```text
Change source + status:
Discovery task + evidence requested:
Decision ID + authority role:
Story candidate + user/business outcome:
AC ID + source/oracle version:
Dependency:
Test ID:
Actual/evidence (để trống nếu Not run):
Điều kiện khiến story chuyển sang Ready:
Giới hạn chưa thể kết luận:
```

Tự review bằng cách hỏi: mỗi work item có một đầu ra kiểm chứng được không? Story có dependency chưa được giải quyết không? AC có oracle/version không? Có câu nào đang biến fixture thành policy thật không?

## Evidence portfolio

Lưu bản người học tự tạo, version, tool, ngày và nguồn. Khi demo, mở được Issue/artifact, giải thích dependency và chỉ ra evidence gap. Không ghi scaffold này như sản phẩm cá nhân; không ghi policy đã duyệt hoặc test Pass nếu chưa có authority và execution record.
