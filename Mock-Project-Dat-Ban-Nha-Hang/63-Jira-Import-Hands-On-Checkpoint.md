# 63 — Jira CSV import: bài thực hành cá nhân

## Mục tiêu

Tự kiểm tra một work item trước và sau bước import, phân biệt hierarchy với dependency, và ghi lại bằng chứng do chính người học tạo. Đây là bài mô phỏng trên CSV; không cần tạo issue trong Jira của tổ chức.

## Chuẩn bị

- Đọc [lab CSV staging](./51-Jira-CSV-Backlog-Staging-Lab.md).
- Tạo bản sao của [CSV mẫu](./Jira-Backlog-Import-Staging.csv); giữ nguyên file gốc.
- Chọn dòng `Work item ID=3` — Story “Hệ thống đánh giá khung giờ và sức chứa”. Dùng dữ liệu giả lập.

## Phần A — Review trước import

Điền câu trả lời vào bản sao hoặc ghi trong tài liệu cá nhân:

| Câu hỏi review | Ghi chú của người học |
|---|---|
| Actor, mục tiêu và giá trị trong user story là gì? | |
| Có bao nhiêu AC? Mỗi AC có thể quan sát/kiểm tra được không? | |
| Nguồn requirement nào được nêu? | |
| Quyết định hoặc assumption nào đang mở? Ai cần xác nhận? | |
| `Parent=1` thể hiện điều gì? Nó có chứng minh dependency không? | |
| Trước import, cần xác nhận field/work type nào trong project đích? | |
| Nếu chưa có sandbox được cấp, trạng thái nào là trung thực để ghi? | |

## Phần B — Mapping và QA sau import (mô phỏng nếu không có sandbox)

Lập bảng mapping; tên field Jira có thể khác theo project:

| Cột CSV | Field đích dự kiến | Cách xác minh sau import |
|---|---|---|
| Work item ID |  |  |
| Work type |  |  |
| Summary |  |  |
| Description |  |  |
| Labels |  |  |
| Parent |  |  |

Sau đó ghi checklist kết quả:

- Story xuất hiện đúng một lần: `Chưa thử / Đạt / Không đạt`
- Work type và summary đúng: `Chưa thử / Đạt / Không đạt`
- AC, source, open decision không bị mất/cắt: `Chưa thử / Đạt / Không đạt`
- Parent trỏ đến đúng Epic: `Chưa thử / Đạt / Không đạt`
- Dependency chỉ được thêm riêng sau khi team xác nhận: `Chưa thử / Đạt / Không đạt`
- Nơi lưu bằng chứng, ngày, lỗi/mapping cần sửa: `Chưa có / ghi đường dẫn hoặc mô tả`

## Worked example — review Story ID 3

> Phần này là lời giải minh họa do trợ lý soạn để bạn đối chiếu cách lập luận. Không được tính là evidence tự thực hành của người học.

| Câu hỏi | Nhận xét mẫu |
|---|---|
| Actor, mục tiêu, giá trị | Khách muốn biết slot nào có thể nhận request để tránh gửi yêu cầu cho slot không phục vụ được. |
| AC có thể kiểm tra? | Có 3 AC. AC1 có hậu điều kiện quan sát được (lý do không khả dụng, không tạo reservation), nhưng lý do/code và hai trường hợp “slot đóng”/“không đủ capacity” cần định nghĩa. AC2 phụ thuộc policy chưa duyệt nên chưa có expected result cuối. AC3 nêu invariant nhưng cần capacity unit, trạng thái chiếm chỗ và scenario cạnh tranh do owner xác nhận; Engineering/QA chọn cách kiểm chứng. |
| Gap giữa story và AC | Story hứa khách “biết khung giờ có thể nhận yêu cầu”, còn AC chủ yếu mô tả kiểm tra khi gửi. Cần hỏi Product: khách cần xem availability trước khi gửi, hay chỉ cần được từ chối rõ ràng khi submit? Không tự thêm màn hình/API khi chưa xác nhận. |
| Source | `FR-03`, `BRULE-02`; BRULE-02 đang Draft/TBD, vì vậy source trace tồn tại nhưng chưa phải policy đã duyệt. |
| Open decision / authority | Capacity unit, `PENDING` occupancy và nguồn capacity authoritative. Business owner/Operations chốt rule; data/system owner xác nhận nguồn; Engineering/QA đánh giá khả năng thực thi/kiểm chứng. Tên cá nhân chưa có. |
| `Parent=1` | Chỉ khai báo Story thuộc Epic ID 1 trong staging. Nó không nói Story bị Task 7 chặn hay Task 7 phải hoàn tất trước. |
| Dependency đề xuất | CSV hiện không có cột link dependency. Sau import vào sandbox, nếu team xác nhận Task 7 chặn refinement của Story 3, tạo issue link tương ứng (ví dụ `is blocked by`) bằng key thật; không tự điền key giả. Tác động đến delivery/release cần được xác nhận riêng. |
| Kết luận trước import | Chưa đủ điều kiện refinement do policy dependency còn Open; giữ Draft/TBD. Có thể sửa story/AC sau khi Product xác nhận gap “xem availability trước” hay “validate lúc submit”. |

### Mapping mẫu — chỉ là candidate

| Cột staging | Field đích cần xác nhận trong project/sandbox | QA sau import |
|---|---|---|
| Work item ID | ID đối chiếu của importer nếu được hỗ trợ; nếu không thì giữ trong ghi chú mapping cá nhân, không giả làm Jira key | Tìm đúng một item; ghi issue key Jira thực do hệ thống cấp |
| Work type | Issue type được project cho phép | Mở item và xác nhận type là Story |
| Summary | Summary | So khớp chính tả, tiếng Việt và duy nhất một item |
| Description | Description | Kiểm tra user story, AC1–3, sources và open decision không mất/cắt |
| Labels | Labels | Xác nhận label hợp lệ và xuất hiện trên issue |
| Parent | Parent/parent reference được importer hỗ trợ | Mở hierarchy để xác nhận Epic đúng; không coi parent là dependency |

Không import trực tiếp lên project tổ chức hoặc dùng project có permission/issue type chưa rõ. Khi có sandbox được cấp, chạy thử một bản sao nhỏ; ghi importer version/config, mapping đã chọn, kết quả quan sát và issue key thực. CSV staging hợp lệ chỉ chứng minh bản chuẩn bị có cấu trúc, không chứng minh Jira đã nhận đúng dữ liệu.

## Quy tắc kết luận

- Chỉ đánh dấu `Đạt` khi đã quan sát được item trong sandbox; CSV hợp lệ không chứng minh import thành công.
- Nếu không có sandbox, ghi `Chưa thử — sandbox/quyền chưa có`; hoàn thành phần review và mapping vẫn là tiến bộ, nhưng chưa tính là evidence thao tác Jira.
- Không bịa issue key, assignee, estimate, sprint, approval hoặc kết quả import.
- Story này phụ thuộc quyết định capacity đang mở. Không đổi Draft/TBD thành policy đã duyệt.

## Evidence và tự đánh giá

| Ngày | Artifact tự tạo | Phần đã tự làm | Blocker/feedback | Mức hiện tại |
|---|---|---|---|---|
|  |  |  |  | Chưa đánh giá |

Mức 1 cần bản review/mapping do bạn tự điền. Mức 2 cần batch khác do bạn tự chuẩn bị, kiểm tra trên sandbox được cấp và giải thích field mapping, hierarchy, dependency cùng giới hạn. File mẫu hoặc câu trả lời do trợ lý soạn không tính là evidence cá nhân.
