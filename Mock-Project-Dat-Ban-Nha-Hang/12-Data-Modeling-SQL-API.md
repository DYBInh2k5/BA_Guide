# 12 — Data modeling, SQL và Postman cho BA

## Mục tiêu
Đọc yêu cầu theo góc nhìn dữ liệu và API: dữ liệu nào được thu, liên kết ra sao, quy tắc nào phải kiểm tra, lỗi nào người dùng cần hiểu. Schema và API dưới đây phục vụ luyện tập, không phải thiết kế đã được phê duyệt.

## 1. Mô hình dữ liệu

```mermaid
erDiagram
  AVAILABILITY_SLOT ||--o{ RESERVATION : accepts
  RESERVATION ||--o{ RESERVATION_STATUS_HISTORY : records
  STAFF_USER o|--o{ RESERVATION_STATUS_HISTORY : changes
  AVAILABILITY_SLOT {
    int slot_id PK
    datetime start_at UK
    int capacity
    boolean is_open
  }
  RESERVATION {
    int reservation_id PK
    string reservation_code UK
    int slot_id FK
    string customer_name
    string phone
    string email
    int party_size
    string status
    string note
    datetime created_at
  }
  RESERVATION_STATUS_HISTORY {
    int history_id PK
    int reservation_id FK
    string old_status
    string new_status
    int changed_by_staff_id FK
    datetime changed_at
    string reason
  }
  STAFF_USER {
    int staff_id PK
    string display_name
    string role
    boolean is_active
  }
```

Một Reservation thuộc một slot, còn một slot có thể có nhiều reservation. Lịch sử tách riêng để giữ được mọi chuyển trạng thái, thay vì ghi đè trạng thái cũ. `changed_by_staff_id` để trống cho sự kiện do hệ thống tạo; trong mô hình thật cần phân biệt rõ actor hệ thống và nhân viên.

**Đọc cardinality history đúng cách:** `RESERVATION ||--o{ RESERVATION_STATUS_HISTORY` nghĩa là mỗi history row thuộc đúng một reservation, còn một reservation có thể có 0 hoặc nhiều history rows trong cấu trúc dữ liệu. Đây chưa tự đảm bảo invariant nghiệp vụ “reservation mới thành công phải có event khởi tạo `PENDING`”; UC-01 hiện yêu cầu ghi event đó. Nếu invariant này phải luôn đúng, cần chốt cách xử lý khi một trong hai thao tác ghi thất bại, transaction/retry/reconciliation và expected outcome với Product/Engineering/QA. Chỉ đổi ký hiệu ERD sang 1..many không khiến database tự đảm bảo có history ngay lúc tạo reservation; hãy phân biệt cardinality, constraint vật lý và hành vi nghiệp vụ.

### Data dictionary — schema SQLite thực hành

Bảng dưới đây mô tả các field trong [Reservation-Practice.sql](./Reservation-Practice.sql), không phải data contract đã được duyệt cho hệ thống thật. `NOT NULL`, `CHECK`, unique key và FK là constraint của fixture SQL; chúng không tự chứng minh business owner đã phê duyệt ý nghĩa nghiệp vụ.

| Entity.field | Ý nghĩa trong fixture | Constraint hiện có | Cần xác nhận trước khi dùng thật |
|---|---|---|---|
| `availability_slot.start_at` | Thời điểm bắt đầu slot | `TEXT NOT NULL UNIQUE`; seed dùng ISO 8601 có offset | Time zone chuẩn, thời lượng slot, cách xử lý đổi giờ/DST và nguồn lịch |
| `availability_slot.capacity` | Ngưỡng được dùng làm số ghế trong view | `INTEGER NOT NULL`, không âm | Đơn vị capacity, cách tính bàn ghép/walk-in và owner nguồn chuẩn |
| `availability_slot.is_open` | Cờ slot đang nhận yêu cầu trong mock | `INTEGER` 0/1 | Ai/điều gì đóng slot; lịch mở/đóng hiệu lực theo ngày nào |
| `reservation.reservation_code` | Mã tham chiếu reservation | `TEXT NOT NULL UNIQUE` | Có hiển thị cho khách không; không mặc định đây là thông tin xác thực để tra cứu |
| `reservation.party_size` | Số khách trong yêu cầu | `INTEGER NOT NULL CHECK > 0` | Giới hạn tối đa và quan hệ với capacity/ghế; không tự suy ra capacity unit |
| `reservation.status` | Trạng thái hiện tại | Giá trị giới hạn bởi `CHECK` | Transition hợp lệ, actor có quyền, thời điểm giữ/nhả chỗ; danh sách trạng thái là fixture |
| `reservation.customer_name`, `phone`, `email` | Thông tin liên hệ trong fixture | Tên bắt buộc; ít nhất phone hoặc email; hai kênh có thể cùng tồn tại | Mục đích, field tối thiểu cần thu, người được xem, masking và thời hạn lưu theo policy owner |
| `reservation.note` | Ghi chú tùy chọn | Có thể `NULL`, không có giới hạn độ dài trong fixture | Có thật sự cần thu không; nội dung có thể chứa dữ liệu nhạy cảm, nên cần giới hạn, quyền xem và retention |
| `reservation.created_at` | Thời điểm tạo reservation | `TEXT NOT NULL`; seed dùng ISO 8601 offset | Time zone lưu/hiển thị, độ chính xác và nguồn timestamp |
| `reservation_status_history.old_status/new_status` | Trạng thái trước/sau của event | `old_status` có thể `NULL`; `new_status` bắt buộc, cả hai bị giới hạn giá trị | Event khởi tạo, transition hợp lệ, thứ tự event và xử lý khi ghi history lỗi |
| `reservation_status_history.changed_by_staff_id` | Staff tham gia thay đổi; `NULL` dùng cho event khởi tạo trong seed | FK có thể `NULL` | Cách biểu diễn actor hệ thống, quyền actor và audit identity |

`reservation.note` được thêm vào ERD vì đã có trong schema SQL; điều đó chỉ đồng bộ mô hình bài tập, không phải quyết định thêm field cho sản phẩm. Nếu field không có mục đích được xác nhận, BA nên đưa vào open question/change review thay vì mặc định giữ dữ liệu vì schema đã có.

### Worksheet — kiểm kê dữ liệu theo mục đích

Dùng worksheet này để nối một trường dữ liệu với nhu cầu nghiệp vụ và cách xử lý. Đây là khung discovery, không phải privacy approval hay legal assessment. Chỉ người có thẩm quyền theo governance/policy tổ chức mới duyệt mục đích, access và retention.

| Field / data item | Need hoặc bước quy trình cần nó | Bắt buộc hay tùy chọn? Nguồn quyết định | Ai cần xem / hành động nào? | Rủi ro nếu thừa/sai/lộ | Retention / deletion owner + nguồn | Masking trong log / portfolio | Câu hỏi mở, approver, test/evidence |
|---|---|---|---|---|---|---|---|
| `reservation.note` | TBD — chưa có mục đích nghiệp vụ được xác nhận | Fixture cho phép `NULL`; schema không cho biết field có thật sự cần hay không | TBD — xác minh vai trò nào cần đọc/sửa | Có thể chứa thông tin ngoài mục đích nếu nhập tự do; cần xác minh | TBD — data/privacy owner theo policy | Không chép note thật vào log hoặc portfolio; dùng giá trị giả | Product/Ops xác nhận use case; privacy/data owner rà mục đích, quyền, giới hạn và retention; test quyền/validation sau khi requirement được duyệt |

Khi làm với `phone`/`email`, hỏi kênh nào cần cho từng use case, có preference/contact rule nào, ai được tra cứu và cách tránh lộ giá trị trong log/export. Với `customer_name`, hỏi thao tác nghiệp vụ nào cần tên; đừng coi field bắt buộc trong fixture là quyết định đã duyệt. Không tự điền thời hạn lưu, legal basis hoặc consent rule nếu chưa có nguồn/owner.

**Bài tập:** trong bản cá nhân, điền worksheet cho `reservation.note` và một trong `phone`/`email`. Ghi ít nhất một phương án thu ít dữ liệu hơn, ai phải duyệt, và một test hoặc review evidence có thể chứng minh quyền truy cập/masking phù hợp sau khi policy được chốt. Giữ `TBD` khi chưa có căn cứ; bài tập mô phỏng không phải approval.

Mở [Reservation-Practice.sql](./Reservation-Practice.sql) để xem schema SQLite, khóa, ràng buộc, index, view tính sức chứa và dữ liệu hoàn toàn giả lập. Quy tắc mẫu đang tính cả PENDING và CONFIRMED vào số chỗ đã dùng; cần xác nhận với stakeholder. Với cơ sở dữ liệu thực, cần xử lý cập nhật sức chứa nguyên tử khi có nhiều yêu cầu đồng thời.

Luyện KPI và kiểm tra cohort trong [lab SQL tỷ lệ khách đến](./58-Attendance-Rate-SQL-Practice.md) với fixture riêng; schema reservation gốc chưa lưu outcome check-in.

Worked example có kết quả fixture, hai cách tính sức chứa, câu hỏi policy và giới hạn evidence: [Capacity policy sensitivity](./outputs/sql-capacity-demo/Capacity-Policy-Sensitivity.md).

### Data request map — CHAT-DB-01 (scenario riêng, giả lập)

Scenario hai nhóm cùng nói đã đặt lúc 19:30 trong cuộc hội thoại không thuộc role-play `RP-01` ở bài 32. Trước khi query, BA xác định claim, source, quyền truy cập, timestamp/snapshot và các trường thực sự tồn tại. Dùng mã/alias đã khử định danh; không đưa tên, phone, email hay message raw có PII vào portfolio.

| Câu hỏi/hypothesis | Dữ liệu tối thiểu có thể cần nếu được lưu | Giới hạn phải ghi |
|---|---|---|
| H-01: Có booking được gán cùng bàn với thời gian overlap không? | Request/booking reference đã giả danh; `table_id` nếu có; thời gian bắt đầu/kết thúc hoặc duration; assignment event/time | Schema `RESERVATION` mẫu hiện không có `table_id`, thời lượng bàn hoặc lịch sử gán bàn; query hiện tại không thể chứng minh table overlap |
| H-02: Tổng khách có vượt capacity theo rule hiệu lực không? | Slot/timezone; `party_size`; trạng thái tại thời điểm incident; occupancy cùng slot; policy ID/version/effective date | `capacity` và `status` trong schema mẫu không tự chứng minh policy được duyệt; không có policy/version đúng thời điểm thì kết luận `Unknown` |
| H-03: Có một thao tác retry tạo nhiều request không? | Request/reference IDs đã giả danh; timestamp; channel/source; correlation/idempotency key nếu hệ thống có | Schema mẫu không lưu idempotency/correlation key; hai request độc lập có thể giống dữ liệu nhưng không đủ chứng minh cùng một thao tác |
| Q-01: Khách nhận thông điệp nào và hiểu ra sao? | Nội dung template đã duyệt; send/delivery timestamp/status; phỏng vấn người nhận nếu có căn cứ và được cho phép | Schema mẫu không lưu message body/delivery; log gửi thành công không chứng minh người nhận đã đọc/hiểu |

Schema mẫu có `reservation_code`, `slot_id`, `party_size`, `status`, `created_at` và history, nhưng thiếu table assignment, message evidence, retry key và policy version. Vì vậy, `Reservation-Practice.sql` chỉ hỗ trợ một phần câu hỏi capacity; không dùng fixture đó trả lời incident CHAT-DB-01 hoặc tự thêm các field trên vào canonical model. Nếu xác nhận có need và owner cho những dữ liệu mới, mới lập data requirement/change request, privacy/retention review và model change.

## 2. Truy vấn SQL để BA kiểm tra dữ liệu

**Sức chứa còn lại theo slot**
```sql
SELECT start_at, capacity, seats_occupied, seats_remaining
FROM slot_utilization
ORDER BY start_at;
```

**Tìm đặt bàn đang chờ của một ngày**
```sql
SELECT r.reservation_code, r.customer_name, r.party_size,
       s.start_at, r.status
FROM reservation r
JOIN availability_slot s ON s.slot_id = r.slot_id
WHERE s.start_at >= '2026-12-05T00:00:00+07:00'
  AND s.start_at <  '2026-12-06T00:00:00+07:00'
  AND r.status = 'PENDING'
ORDER BY s.start_at;
```

**Kiểm tra lịch sử trạng thái**
```sql
SELECT r.reservation_code, h.old_status, h.new_status,
       h.changed_at, u.display_name, h.reason
FROM reservation_status_history h
JOIN reservation r ON r.reservation_id = h.reservation_id
LEFT JOIN staff_user u ON u.staff_id = h.changed_by_staff_id
ORDER BY r.reservation_code, h.changed_at;
```

Đối chiếu kết quả với AC và quy tắc nghiệp vụ; đếm hàng có thể kiểm tra dữ liệu, nhưng không chứng minh một quy trình nghiệp vụ đúng.

### Bài thực hành — grain và reservation thiếu event khởi tạo

Trước khi đếm, hãy viết grain ra một câu: **mỗi dòng của câu trả lời đại diện cho reservation hay cho một lần đổi trạng thái?** Trong fixture mẫu có 3 reservation và 5 history events. JOIN một-nhiều làm mỗi reservation lặp lại theo số event của nó:

```sql
-- Đếm event history: kết quả ở grain một hàng/event.
SELECT COUNT(*) AS history_event_count
FROM reservation_status_history;

-- Đếm reservation có ít nhất một event, không đếm lặp reservation.
SELECT COUNT(DISTINCT r.reservation_id) AS reservations_with_history
FROM reservation r
JOIN reservation_status_history h
  ON h.reservation_id = r.reservation_id;
```

Query thứ hai dùng `JOIN` nên bỏ qua reservation chưa có history. Để rà invariant “reservation mới phải có event khởi tạo `PENDING`”, dùng `LEFT JOIN` rồi lọc ở `HAVING`:

```sql
SELECT r.reservation_code, r.status,
       SUM(CASE
             WHEN h.old_status IS NULL AND h.new_status = 'PENDING' THEN 1
             ELSE 0
           END) AS initial_pending_event_count
FROM reservation r
LEFT JOIN reservation_status_history h
  ON h.reservation_id = r.reservation_id
GROUP BY r.reservation_id, r.reservation_code, r.status
HAVING SUM(CASE
             WHEN h.old_status IS NULL AND h.new_status = 'PENDING' THEN 1
             ELSE 0
           END) = 0;
```

Kết quả query cuối là các reservation không có event khởi tạo theo mẫu đang xét; **đây là anomaly cần điều tra**, chưa tự động là defect. Chỉ kết luận vi phạm khi invariant đã được duyệt, query chạy trên đúng snapshot/build, và nhóm thống nhất cách xử lý tình huống ghi reservation thành công nhưng ghi history thất bại. Query này cũng chưa phát hiện event khởi tạo bị lặp; nếu đó là yêu cầu, cần định nghĩa khóa/điều kiện duy nhất và kiểm tra riêng.

**Bài tập:** lưu ba query vào bản copy cá nhân, chạy trên fixture, ghi số hàng mỗi query trả về, nêu grain của từng kết quả, và viết một câu giải thích vì sao `COUNT(*)` sau JOIN không còn đếm reservation. Nếu chưa tự chạy, ghi `Not run`; số fixture trong file không phải execution evidence cá nhân.

### So sánh khi `PENDING` có/không giữ chỗ

View `slot_utilization` hiện tính `PENDING` và `CONFIRMED` là đã dùng chỗ. Nếu business owner quyết định chỉ `CONFIRMED` mới giữ chỗ, query phân tích cần đổi điều kiện trạng thái:

```sql
SELECT
    s.start_at,
    s.capacity,
    COALESCE(SUM(CASE WHEN r.status = 'CONFIRMED'
                      THEN r.party_size ELSE 0 END), 0) AS seats_held,
    s.capacity - COALESCE(SUM(CASE WHEN r.status = 'CONFIRMED'
                                   THEN r.party_size ELSE 0 END), 0) AS seats_available_by_policy
FROM availability_slot s
LEFT JOIN reservation r ON r.slot_id = s.slot_id
GROUP BY s.slot_id, s.start_at, s.capacity
ORDER BY s.start_at;
```

Điều kiện SQL chỉ phản ánh policy **nếu policy đã được duyệt**. Đổi query không làm hệ thống tự an toàn hơn: nếu `PENDING` thật sự không giữ chỗ, nhiều khách vẫn có thể cùng nhìn thấy capacity rồi cùng gửi request. Cần xác định thời điểm giữ chỗ, transaction/kiểm tra đồng thời và cách xử lý yêu cầu cạnh tranh; đây là phần cần phối hợp Product/Operations/Engineering/QA.

Trước khi dùng kết quả báo “còn chỗ”, xác minh ít nhất: capacity tính theo ghế hay bàn/tổ hợp bàn; request từ điện thoại/đi bộ có cùng nguồn dữ liệu không; cancellation/hold expiry được phản ánh ra sao; slot và timezone dùng chuẩn nào; dữ liệu là snapshot thời điểm nào; truy vấn có thể quan sát cùng lúc request đang được tạo hay không. Thiếu một nguồn ngoài hệ thống có thể làm query đúng trên database nhưng sai với tình hình vận hành.

## 3. API contract và Postman

Collection [Postman-Collection.json](./Postman-Collection.json) có hai request minh họa cho API giả định `POST /api/reservations`: tạo thành công và slot không khả dụng. Collection không tự khởi động backend. Có thể dùng mock cục bộ [practice-api/server.js](./practice-api/server.js); hướng dẫn chạy nằm trong [Bài 15](./15-Postman-Practice-Lab.md).

### Candidate FN-07 — khách tra cứu trạng thái

`FN-07`/`DEC-03` đang là candidate; backlog chưa có FR/UC được duyệt cho khách quay lại tự tra cứu. API collection và mock hiện không có endpoint tra cứu trạng thái của khách. ERD mẫu chỉ có `RESERVATION` và `RESERVATION_STATUS_HISTORY`, không có mô hình credential/access grant cho customer lookup. `reservation_code` là mã định danh; chưa có quyết định rằng chỉ biết mã đó đủ để được quyền xem.

Trước khi thêm endpoint, entity hay Postman request, hãy đóng `DEC-03`: self-service có thuộc scope không; access method và expiry là gì; response được phép lộ những field nào; hành vi khi mã sai/hết hạn; rate limit, audit và retention theo policy nào. Nếu được duyệt, cập nhật FR/Use Case/API/data model/UAT cùng traceability; tới lúc đó giữ `FN-07` ở trạng thái candidate và không coi mã đặt bàn là thông tin xác thực.

Trong Postman:
1. Chọn **Import**, kéo thả collection JSON trong thư mục này.
2. Chọn collection, mở tab **Variables** hoặc **Environments**, đặt `baseUrl` thành URL của backend/mock server mà đội cung cấp.
3. Gửi request hợp lệ; so status code, response body và mã trạng thái với contract trong [05-API-and-UAT.md](./05-API-and-UAT.md).
4. Gửi request slot unavailable; xác nhận mã lỗi nghiệp vụ và rằng hệ thống không tạo reservation.
5. Xem tab **Test Results**; các test trong collection là assertion mẫu, cần điều chỉnh cho contract đã được đội duyệt.
6. Lưu request/response giả lập không chứa dữ liệu cá nhân thật; ghi lại endpoint, test case và kết quả liên quan tới Story/AC.

### Câu hỏi BA cần hỏi đội API
- Trường nào bắt buộc? Chấp nhận phone, email hay một trong hai?
- Định dạng múi giờ và slot được quyết định thế nào?
- `400`, `409`, `401`, `403`, `404`, `500` nghĩa là gì với người gọi API?
- API có idempotency key không, để gửi lại khi timeout không tạo đặt bàn trùng?
- Nếu client timeout, có reference/endpoint nào để tra cứu request trước khi user gửi thao tác mới không? Retry cùng key có replay kết quả nào?
- Khi email lỗi, API trả gì và trạng thái đặt bàn được lưu ở đâu?
- Có phân trang, giới hạn tốc độ, log, quyền truy cập và chính sách lưu dữ liệu nào?

## 4. Ánh xạ yêu cầu → dữ liệu/API → UAT

### SQL lab — đối soát trạng thái hiện tại với history

Trên fixture SQLite giả lập trong `Reservation-Practice.sql`, có thể so trạng thái hiện tại của từng reservation với event mới nhất:

```sql
WITH latest_history AS (
    SELECT
        reservation_id,
        new_status,
        changed_at,
        ROW_NUMBER() OVER (
            PARTITION BY reservation_id
            ORDER BY changed_at DESC, history_id DESC
        ) AS rn
    FROM reservation_status_history
)
SELECT
    r.reservation_code,
    r.status AS current_status,
    h.new_status AS latest_history_status,
    CASE
        WHEN h.reservation_id IS NULL THEN 'MISSING_HISTORY'
        WHEN r.status <> h.new_status THEN 'STATUS_MISMATCH'
        ELSE 'MATCH'
    END AS reconciliation
FROM reservation r
LEFT JOIN latest_history h
    ON h.reservation_id = r.reservation_id
   AND h.rn = 1
ORDER BY r.reservation_code;
```

Trên seed hiện có, ba record trả về `MATCH`. Đây là kết quả phân tích fixture, không phải test sản phẩm hay bằng chứng history production đầy đủ. Query chỉ so state cuối; không chứng minh transition hợp lệ, không có event thiếu ở giữa, actor được phép, hay event đến đúng thứ tự nghiệp vụ. Fixture dùng timestamp cùng định dạng/múi giờ; với nguồn thật cần chuẩn hóa thời gian/offset và một sequence có thẩm quyền để xử lý event trùng timestamp, thay vì giả định ID luôn là thứ tự nghiệp vụ.

**Bài tự làm:** copy database vào memory/test DB, thêm một reservation không có history, rồi xem query đánh dấu `MISSING_HISTORY`. Sau đó tạo một history cuối khác `reservation.status`; ghi output và giải thích đây là data-quality signal cần điều tra, chưa tự kết luận bản ghi nào đúng. Không sửa source fixture dùng chung.

| Mục tiêu/AC | Dữ liệu/API cần quan sát | Kiểm tra nghiệp vụ |
|---|---|---|
| Tạo yêu cầu hợp lệ | reservationCode, status, slot_id, party_size | Có đúng một mã, trạng thái PENDING, sức chứa không vượt |
| Slot hết chỗ | error code / HTTP 409 đề xuất | Không có reservation mới; slot vẫn đúng khả năng nhận |
| Xác nhận/từ chối | status và reservation_status_history | Người/thời điểm/lý do được lưu đúng |
| Nhân viên không đăng nhập | HTTP 401/403 đề xuất | Không trả dữ liệu khách |

Mã HTTP trong bảng là gợi ý để thống nhất với kỹ thuật, không phải chuẩn giao diện đã phê duyệt.

## Bài tập
1. Chạy các truy vấn SQL với SQLite nếu bạn có môi trường phù hợp; giải thích vì sao reservation bị từ chối không còn chiếm chỗ theo quy tắc giả lập.
2. Trong Postman, xác định điều gì xảy ra nếu `baseUrl` chưa trỏ tới backend.
3. Đề xuất một request cho thiếu thông tin liên hệ: status/error body nào phù hợp, và AC nào kiểm tra được?
4. Hãy tìm một điều còn mơ hồ trong schema, chẳng hạn trạng thái PENDING có giữ chỗ không, rồi viết câu hỏi cho stakeholder.

**Đáp án khung:** RES-DEMO-003 ở trạng thái REJECTED nên `slot_utilization` không tính 3 khách đó; đây chỉ là quy tắc mẫu. Nếu `baseUrl` sai hoặc service chưa chạy, Postman báo lỗi kết nối và chưa có HTTP response. Lỗi validation nên có field và code ổn định để UI/QA kiểm tra; nhóm API cần quyết định status code/shape.

**Bài tiếp nối:** dùng [Lab 47 — API timeout, retry và đối soát](./47-API-Timeout-Retry-Reconciliation-Lab.md). Timeout phía client không nói chắc server chưa commit; cần request identity, oracle và khả năng tra cứu/đối soát trước khi quyết định hướng dẫn retry.

## Checklist review
- Mỗi cột có nguồn yêu cầu và định nghĩa rõ.
- Khóa ngoại phản ánh quan hệ; trạng thái được giới hạn; lịch sử không bị ghi đè.
- Dữ liệu giả lập không chứa PII thật.
- API success/error examples khớp AC và UAT.
- Giả định về sức chứa, múi giờ, hủy và retention được ghi thành câu hỏi/open decision.



## Test design — reservation lưu nhưng history lỗi

**Mục đích:** làm rõ tính nhất quán giữa trạng thái hiện tại và audit history. Đây là scenario cần phối hợp với Engineering/QA; BA mô tả kết quả nghiệp vụ mong muốn và không tự chọn transaction hay kiến trúc lưu trữ.

| Trường | Nội dung dự thảo |
|---|---|
| Test ID | DATA-ATOMIC-01 |
| Test basis | Draft requirement: một reservation được chấp nhận phải có thể truy vết sự kiện khởi tạo; policy cần được Product/Operations xác nhận |
| Precondition | Dùng database kiểm thử; chuẩn bị dữ liệu hợp lệ và slot đủ chỗ; test harness có thể làm lỗi thao tác ghi history một cách có kiểm soát |
| Action | Gửi một request mới đúng một lần trong khi history write được cấu hình thất bại |
| Expected cần chốt | Chọn một hợp đồng lỗi/recovery rõ ràng bên dưới trước khi gán Pass/Fail |
| Evidence | API response; tra cứu reservation; truy vấn history; log/outbox hoặc trạng thái retry nếu kiến trúc có dùng |

**Hai hợp đồng có thể đánh giá:**

1. **Cùng transaction:** nếu không ghi được history thì rollback cả reservation và history; response báo lỗi theo contract đã thống nhất. Hậu kiểm phải không tìm thấy reservation mới và không có event khởi tạo mồ côi.
2. **Lưu reservation kèm outbox/recovery:** reservation được chấp nhận khi event audit đã được ghi bền vững vào cơ chế hàng đợi/outbox để xử lý lại; cần quan sát được event pending/retry và không được âm thầm mất event. Chi tiết retry, trạng thái hiển thị và thời hạn khắc phục cần thống nhất với Product/Engineering.

Không mặc định “reservation thành công, history bị mất” là chấp nhận được. Cũng không bắt buộc transaction DB nếu Engineering dùng kiến trúc khác nhưng đạt được invariant đã thống nhất. Nếu chưa chọn hợp đồng, test basis còn thiếu và case là `Blocked`/`Draft`, không phải Pass.

**Giới hạn mock hiện tại:** `practice-api/server.js` thêm reservation và history vào hai array trong memory liên tiếp; không có persistent database, history write failure injection, transaction, outbox hoặc retry. Vì thế DATA-ATOMIC-01 là **Not executable against current mock**. Không sửa kết quả worksheet hoặc gây lỗi thủ công rồi gọi đó là bằng chứng của hệ thống thật.

**Câu hỏi elicitation:** “Nếu tạo reservation thành công nhưng không lưu được audit history, nghiệp vụ muốn giữ reservation để xử lý/retry hay hủy toàn bộ thao tác? Bằng chứng nào cho phép vận hành biết và khắc phục sự cố này?” Engineering/QA tiếp theo xác nhận cách kiểm thử fault injection và bằng chứng hậu kiểm.
