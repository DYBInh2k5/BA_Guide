# 64 — GitHub Issues cho BA: Change Request và decision trace

## Mục tiêu

Thực hành dùng GitHub Issues để ghi nhận một thay đổi, giữ evidence/open question rõ ràng, liên kết phân tích với tài liệu và thể hiện trạng thái trung thực. Issue là nơi cộng tác/tracking; nó không tự phê duyệt requirement hoặc thay thế governance của dự án.

## Bài lab dùng Issue #1

Mở [Issue #1 — CR-01: đề xuất thêm SMS](https://github.com/DYBInh2k5/BA_Guide/issues/1). Nội dung hiện là tình huống giả lập do trợ lý chuẩn bị. Chỉ phần bạn tự viết/chỉnh sửa và có thể giải thích mới là evidence học tập của bạn.

### Thao tác

1. **Đọc issue trước khi sửa.** Tách request “thêm SMS” khỏi need “giảm việc hỏi lại trạng thái”. Ghi nội bộ ba nhóm: reported, measured, unknown. Hiện chưa có metric vận hành đã xác thực.
2. **Viết phân tích của bạn thành comment riêng.** Nêu một decision question trung lập; ba giả thuyết về lý do khách liên hệ; evidence/owner cần hỏi; và điều gì sẽ khiến bạn đổi recommendation. Không chép nguyên phần mẫu rồi nhận là tự làm.
3. **Vẽ impact trace ở bản nháp riêng:** `Need → requirement → process/data/API → AC → UAT → metric`. Ghi `Draft/TBD` cho trigger SMS, consent, retry/provider, owner và mục tiêu chưa được duyệt.
4. **Ghi quyết định tách khỏi trạng thái kỹ thuật GitHub.** Trong bài lab hiện tại, chưa có business approver hoặc evidence để approve/reject/defer; vì thế decision status vẫn `Open / Under Analysis`.
5. **Liên kết artifact.** Đính kèm đường dẫn tới bản nháp trong comment hoặc tạo file Markdown trong nhánh học tập của bạn. Ghi ngày, version, tool và phần AI hỗ trợ.
6. **Chỉ chuyển issue sang Closed khi** có disposition đã được người có thẩm quyền ghi nhận, hoặc issue bị thay thế và có link truy vết. Không đóng chỉ vì đã viết phân tích.

### Phân biệt Issue, Pull Request và decision

| Thành phần | Vai trò | Không chứng minh điều gì |
|---|---|---|
| GitHub Issue | Ghi nhận request, câu hỏi, owner, trao đổi và công việc cần xử lý | Không tự chứng minh request hợp lệ, được ưu tiên hay được duyệt |
| Pull Request (PR) | Review thay đổi file/spec sau khi có quyết định phù hợp | Merge không đồng nghĩa business approver đã chấp nhận outcome, trừ khi governance nói rõ |
| Business decision | Người được ủy quyền chọn approve/reject/defer, ghi rationale/điều kiện/ngày hiệu lực | Không thay cho implementation, verification hay release readiness |

`Open/Closed` là trạng thái GitHub. `New/Under Analysis/Approved/Rejected/Deferred/Implemented` là trạng thái change workflow của case study; ghi chúng trong body, field/project phù hợp hoặc decision log. Không suy ra Approved từ trạng thái Open, label, comment của BA hay merge PR.

### Mẫu comment để bạn tự điền

```text
My analysis — [ngày]

Decision question:
Reported need (source):
Measured evidence (nguồn/coverage):
Unknowns + evidence owner:
Hypotheses:
1.
2.
3.
Options/trade-offs:
Potential impact + dependencies:
Recommendation (claim → evidence → limitation → next step):
Decision owner/status:
Artifact link/version:
AI/tool assistance and my own contribution:
```

## Worked classification

- SMS đang nằm ngoài phạm vi MVP trong charter ⇒ đề nghị thêm là **Change Request** cần phân tích.
- “SMS xác nhận” chưa nói nhận request hay booking đã được nhà hàng xác nhận ⇒ **clarification/open question**, chưa viết AC cuối.
- Nếu sau baseline được duyệt yêu cầu gửi message ở một trigger cụ thể, nhưng build không gửi và lỗi tái hiện được ⇒ có thể là **defect** so với baseline đó.

Không tạo defect từ một tính năng chưa thuộc baseline. Không sửa expected result hồi tố để khớp implementation.

## Worked trace — kiểm tra baseline hiện có trước khi thêm story

Backlog hiện đã có lát cắt liên quan tới trạng thái sau submit:

```text
Need (reported, chưa xác minh): khách muốn biết request đã được nhận/chưa
  → FR-04: hiển thị mã request và trạng thái “Chờ xác nhận”
  → US-01 / AC-US01-01: submit hợp lệ tạo mã và PENDING
  → UAT-01: gửi form hợp lệ, kiểm tra mã + trạng thái
  → Metric cần discovery: repeat status inquiry (định nghĩa/grain/source còn TBD)
```

Đây là **trace trên artifact mẫu**, không chứng minh nội dung/need đã được stakeholder thật duyệt. Trước khi tạo requirement trùng, BA kiểm tra xem vấn đề nằm ở wording/state của FR-04, khách không quay lại trang, khách hiểu `PENDING` là đã xác nhận, hay một quyết định chưa được xử lý. Các nguyên nhân này có thể cần giải pháp và metric khác nhau.

**Phân tích lát cắt:**

- Nếu khách chưa biết request đã được nhận, review FR-04, copy trên trạng thái sau submit và bằng chứng usability/inquiry; có thể khoảng trống nằm ở cách hiển thị.
- Nếu khách chờ biết nhà hàng đã quyết định, email hiện thuộc FR-06 sau khi trạng thái thay đổi; cần đo trạng thái thực tế và notification outcome trước khi kết luận nên thêm SMS.
- Nếu muốn gửi SMS ở một trigger mới, CR-01 cần quyết định trigger, consent/policy, retry/duplicate, provider, support, cost, UAT và release impact trước khi baseline.

**Tool action:** trong Issue #1, comment link tới FR-04, US-01/AC-US01-01 và UAT-01; ghi `overlap to investigate`, không đổi baseline/AC. Giữ Issue `Open` cho tới khi decision owner ghi disposition. Nếu quyết định đã duyệt làm đổi tài liệu, dùng PR để review thay đổi và trace version; issue, PR và business decision vẫn là ba record riêng.

## Tiêu chí tự review

| Tiêu chí | Đạt khi |
|---|---|
| Evidence | Phân biệt reported với measured; chỉ rõ nguồn, coverage và unknown |
| Need/options | Không xem SMS là giải pháp duy nhất; nêu option và trade-off |
| Impact | Có requirement/process/data/API/test/operations/metric và dependency liên quan |
| Governance | Decision owner/status rõ; không tự phê duyệt thay |
| Tool use | Comment/artifact có ngày/version/link; phân biệt Issue với PR và decision |
| Integrity | Dùng dữ liệu giả; không để lộ thông tin cá nhân, bí mật hoặc dữ liệu khách |

Chấm mỗi dòng 0–2. Chỉ lưu điểm sau khi bạn tự làm và có artifact xem được. Issue hiện do trợ lý tạo; comment tự viết và bản phân tích tự làm có thể trở thành evidence của bạn sau khi review, nhưng không tự chứng minh bạn thành thạo GitHub hoặc BA.

## Lab tiếp theo — Issue #2: CR-02 capacity auto-confirm

Mở [Issue #2 — phân tích đề xuất tự xác nhận booking](https://github.com/DYBInh2k5/BA_Guide/issues/2). Issue này nối với [decision brief BRULE-02](./28-Decision-Brief-BRULE-02.md), [SQL fixture](./Reservation-Capacity-Analysis-Lab.sql), [impact analysis](./22-Traceability-va-Impact-Analysis.md) và [DEC-01](./DEC-01-Capacity-Policy-Draft.md).

Thực hành như BA phụ trách change control:

1. Tách phần đã báo cáo, số liệu đã đo và phần chưa biết; không gọi kết quả fixture là vận hành thật.
2. Chọn hai vùng impact, nêu evidence owner, reviewer và decision authority cho từng vùng.
3. Viết AC cho hai request gần đồng thời. Gắn `Draft/TBD` vào kết quả phụ thuộc policy `PENDING` hoặc capacity chưa được duyệt.
4. Nêu điều kiện evidence có thể làm bạn đổi khuyến nghị.

Issue do trợ lý tạo và vẫn Open/Under discovery. Không bình luận vào GitHub thay người học; chỉ bài tự viết, có thể giải thích và được review mới được ghi nhận là evidence cá nhân.

## Bước sau khi có disposition thật trong mô phỏng

Nếu decision log ghi `Approved`, tạo PR cập nhật đúng artifact bị ảnh hưởng, ghi lý do/trace và yêu cầu review. Chỉ dùng từ khóa đóng issue trong PR (ví dụ `Closes #1`) nếu PR thực sự hoàn tất scope được duyệt và quy trình review/verification đã đạt. Nếu `Rejected` hoặc `Deferred`, giữ rationale, owner và review trigger trong issue/decision log; không tạo thay đổi implementation.
