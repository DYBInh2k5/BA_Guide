# 65 — Xin dữ liệu để quyết định policy capacity

## Mục tiêu học tập

BA cần yêu cầu một gói evidence đủ để business owner so sánh cách xử lý `PENDING` và auto-confirm. SQL fixture chỉ cho biết query làm gì trên dữ liệu giả; nó không chứng minh rule vận hành hay tần suất conflict.

Tài liệu này là mẫu học tập. Không gửi yêu cầu dữ liệu ra ngoài nhóm học tập, không dùng dữ liệu khách thật trong repo hoặc portfolio.

## Câu hỏi quyết định cần hỗ trợ

1. Reservation ở trạng thái nào chiếm capacity, bắt đầu từ thời điểm nào và khi nào được giải phóng?
2. Nguồn capacity authoritative có bao gồm online, điện thoại, tại quầy, walk-in và chỉnh sửa thủ công không?
3. Auto-confirm có thể giảm thời gian chờ mà vẫn giữ invariant capacity theo policy được duyệt không?

Business/Operations authority quyết định policy. System/data owner xác nhận nguồn và chất lượng dữ liệu. QA/Engineering đánh giá khả năng tái hiện và kiểm chứng concurrency. BA quản lý câu hỏi, traceability, caveat và decision log; không tự duyệt policy.

## Phiếu yêu cầu dữ liệu

Điền và review với data owner trước khi export bất kỳ dữ liệu nào.

| Trường | Nội dung cần ghi |
|---|---|
| Request ID / status | `DR-CAP-01` / Draft cho đến khi data owner chấp nhận |
| Business decision | DEC-01 / CR-02 auto-confirm, hiện Open / Under discovery |
| Mục đích sử dụng | So sánh occupancy theo các policy candidate; ước lượng thời gian xử lý và phát hiện khoảng trống đa kênh |
| Population / scope | Các reservation/request và capacity snapshot thuộc slot, ngày, kênh và cơ sở được business/data owner xác định |
| Thời gian lấy mẫu | Data owner đề xuất khoảng đủ bao phủ giờ cao điểm, ngày thường/cuối tuần và mùa vụ liên quan; ghi timezone, ngày bắt đầu/kết thúc, lý do và giới hạn |
| Kênh | Online, điện thoại, tại quầy/walk-in và kênh liên quan khác; mỗi kênh phải được đánh dấu covered, excluded có lý do, hoặc unknown |
| Grain | Một row cho event trạng thái hoặc snapshot có timestamp; không trộn event history với snapshot mà không ghi rõ |
| Định danh | ID giả danh ổn định để nối event cùng reservation; không lấy tên, số điện thoại, email hoặc nội dung trao đổi nếu không có mục đích đã duyệt |
| Người phê duyệt truy cập | Data owner và privacy/security contact theo quy trình tổ chức; ghi người/role và ngày xác nhận |
| Nơi lưu / retention | Môi trường được phép, thời hạn lưu và cách xóa do owner xác nhận; không commit raw export hoặc token vào Git |
| Người nhận / version | Người nhận được ủy quyền, file/version, ngày nhận, checksum nếu quy trình cần |

## Data dictionary tối thiểu để thảo luận

Đây là candidate field list, không khẳng định source hiện có các trường này.

| Trường ứng viên | Dùng để trả lời | Cần owner xác nhận |
|---|---|---|
| `reservation_id_pseudo` | Nối trạng thái cùng một reservation mà không lộ danh tính | Cách giả danh và khả năng ID lặp giữa hệ thống |
| `slot_id_pseudo` | Nhóm event vào cùng resource/slot | Slot đại diện ghế, bàn, khu vực hay capacity pool |
| `event_type` / `status` | Theo dõi `PENDING`, `CONFIRMED`, `REJECTED`, `CANCELLED`, `EXPIRED` hoặc state khác | State mapping và trạng thái nào giữ chỗ |
| `event_at` | Sắp thứ tự và tính thời gian chờ | Timezone, đồng hồ nguồn, độ trễ, event time hay ingestion time |
| `party_size` | Tính nhu cầu theo ghế trong scenario | Có thay đổi theo event không; giá trị tại từng thời điểm |
| `channel` | Kiểm tra coverage đa kênh | Taxonomy chuẩn và kênh thiếu/được nhập thủ công |
| `capacity_value` + `capacity_unit` | Tái dựng giới hạn slot | Nguồn chuẩn, đơn vị, lịch sử cập nhật và ngoại lệ |
| `actor_role` / `source_system` | Hiểu ai/nguồn nào tạo đổi trạng thái | Phân biệt automation, staff, khách và import |
| `reason_code` | Phân loại conflict/không đáp ứng | Danh mục reason đã được dùng nhất quán hay chưa |

Không yêu cầu full payload hoặc ghi chú tự do nếu không cần; những trường đó có thể chứa dữ liệu định danh.

### Ví dụ profiling trên fixture học tập

Sau khi tạo các temporary tables trong [lab SQL](./Reservation-Capacity-Analysis-Lab.sql), có thể dùng truy vấn chỉ đọc dưới đây để kiểm tra phân bố seed theo channel/state:

```sql
SELECT
    channel,
    status,
    COUNT(*) AS row_count,
    COUNT(DISTINCT reservation_id) AS reservation_count,
    SUM(party_size) AS seats
FROM ba_lab_reservation_asof
GROUP BY channel, status
ORDER BY channel, status;
```

Với seed hiện có, kết quả mô phỏng là: `ONLINE / CONFIRMED` = 1 row, 5 ghế; `PHONE / CONFIRMED` = 1 row, 4 ghế; `IN_PERSON / PENDING` = 1 row, 2 ghế. Đây chỉ mô tả ba row được cố ý tạo trong fixture.

Một phép đếm row **không chứng minh coverage**. Fixture chỉ có một slot, một snapshot timestamp và ba reservation cũ; không có event history để tái dựng trạng thái qua thời gian, không có `CANCELLED`/`EXPIRED`, và không có xác nhận rằng mọi kênh đã được đưa vào. Vì thế query này không đủ để ước lượng conflict rate, queue aging hay policy thật. Kết quả trên là worked example của trợ lý, không phải execution evidence của người học.

## Chất lượng dữ liệu và điều kiện sử dụng

Trước khi dùng để đề xuất policy, ghi kết quả từng kiểm tra. `Unknown` không đồng nghĩa `Pass`.

| Check | Cách kiểm tra | Kết quả / owner xác nhận |
|---|---|---|
| Coverage kênh | Đối chiếu inventory nguồn với scope; ghi số row theo channel và nguồn |  |
| Timestamp/timezone | Xác nhận timezone, event-vs-ingestion time, null/invalid/out-of-order |  |
| State mapping | So sánh code trong source với state catalog được authority xác nhận |  |
| Duplicate/replay | Tìm event trùng, retry và record bị replay; không xóa trước khi biết nghĩa |  |
| Snapshot completeness | Xác định có thể tái dựng capacity tại thời điểm nhận hay chỉ snapshot hiện tại |  |
| Capacity changes | Bao phủ chỉnh capacity, đóng slot, walk-in và đổi bàn/resource |  |
| Missingness | Đếm state/event thiếu theo channel/ngày; đánh giá bias do thiếu |  |
| Join/key quality | Đếm orphan event và collision của pseudonymous ID |  |
| Privacy/access | Xác nhận minimization, quyền truy cập, nơi lưu và retention |  |
| Reproducibility | Ghi query/version, source version, as-of time và người chạy |  |

Nếu thiếu lịch sử event, không suy occupancy quá khứ từ snapshot hiện tại. Nếu thiếu kênh, không dùng tỷ lệ online làm đại diện toàn bộ nhà hàng. Nếu status mapping chưa duyệt, báo cáo riêng từng raw status thay vì tự gộp.

## Metric cần định nghĩa trước khi tính

- **Time to decision:** từ event nhận request tới event quyết định cuối theo timezone được chọn. Request còn `PENDING` tại thời điểm chốt dữ liệu là unresolved; nếu tính thời gian xử lý, chưa có event kết thúc nên phải báo riêng, không âm thầm loại khỏi mẫu số.
- **Capacity conflict:** business cần định nghĩa sự kiện nào là conflict và hậu quả nào được xác minh. Request bị từ chối vì thiếu capacity không tự động là overbooking.
- **Over-capacity outcome:** phải dùng một invariant về resource/slot, trạng thái chiếm chỗ và thời điểm đã được owner duyệt; đối chiếu reservation, history và capacity snapshot.
- **Pending queue:** nêu population, thời điểm snapshot, aging buckets và rule loại request đã hủy/đóng.
- **Channel coverage:** dùng số request theo nguồn và ghi missing/unknown channel; không giả định một nguồn đại diện tất cả.

Không đặt target/SLA hoặc kết luận nguyên nhân từ descriptive count. Business owner đặt mức chấp nhận; data owner xác nhận measure; QA/Engineering xác minh kỹ thuật sau khi policy có hiệu lực.

## Bảng kết luận sau phân tích

```text
Question / decision ID:
Source + owner + version:
Population, date range, timezone, channel coverage:
Raw states and approved mapping:
Quality checks / limitations:
Query or workbook version + as-of timestamp:
Observed result (with denominator):
Inference and confidence:
What this evidence does NOT prove:
Option(s) supported / weakened:
Follow-up evidence + owner + due/review trigger:
Decision authority + status:
```

## Trace và trạng thái

`DR-CAP-01 (Draft) → DEC-01 / BRULE-02 (Open) → CR-02 Issue #2 (Under discovery) → approved policy → revised AC/UAT/concurrency test → execution evidence`.

Policy-dependent acceptance remains `Blocked/TBD` until the authority and rule version are recorded. A populated request form is not proof that data was supplied; a SQL result is not proof that the policy is correct; a written test is not evidence the test ran.

Related materials: [decision brief BRULE-02](./28-Decision-Brief-BRULE-02.md), [GitHub Issue #2](https://github.com/DYBInh2k5/BA_Guide/issues/2), [SQL capacity fixture](./Reservation-Capacity-Analysis-Lab.sql), [traceability / impact analysis](./22-Traceability-va-Impact-Analysis.md), [DEC-01](./DEC-01-Capacity-Policy-Draft.md).

### Thực hành Excel — yêu cầu DR-CAP-01

Trong bản [workbook CR-02 có ví dụ DR-CAP-01](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/CR02-Impact-Analysis-DR-CAP-01.xlsx), sheet `Evidence Log`, dòng `EV-07` nối câu hỏi về nguồn/coverage capacity với impacts I-02 và I-05. Dòng này là mẫu do trợ lý soạn: source, period, denominator, owner và reviewer vẫn chưa được thu thập/gán.

**Bài làm của bạn:** (1) giải thích vì sao cần kiểm kê nguồn cho online, điện thoại và walk-in; (2) nêu cách xác minh timezone, raw state mapping và khả năng dựng lại lịch sử; (3) ghi rõ dữ kiện nào sẽ khiến bạn đổi kết luận; (4) đề xuất đúng vai trò evidence owner, reviewer và decision authority theo governance, không tự gán tên; (5) cập nhật dòng EV-07 trên một bản làm việc riêng sau khi có câu trả lời. Không biến dữ liệu giả lập hoặc câu hỏi trong mẫu thành evidence đã thu thập.

## Bài tự làm

Chọn một field ứng viên và điền: nguồn, owner, định nghĩa, timezone/format, nullability, privacy risk, quality check và quyết định nào nó hỗ trợ. Sau đó viết một câu hỏi mở để xác minh coverage của kênh điện thoại hoặc walk-in. Không ghi câu trả lời mô phỏng thành evidence thật.
