# 53 — Thực hành ưu tiên backlog bằng Excel

## Mục tiêu

Tự phân tích một đề xuất backlog trong release cụ thể, ghi rõ lý do, dependency, evidence còn thiếu và người có thẩm quyền. Kết quả là bản nháp để review, không phải quyết định release.

## Bài tập

Mở workbook [Backlog Priority Practice](./outputs/priority-practice-20261123/Backlog-Priority-Practice.xlsx) bằng Excel và lưu một bản sao cá nhân trước khi điền. Case giả lập là MVP đặt bàn trực tuyến; mục `C-02` đề xuất hiển thị khung giờ có thể nhận yêu cầu. Quy tắc sức chứa, đơn vị capacity và việc `PENDING` có giữ chỗ hay không đang mở.

Điền các ô vàng. Chọn một nhãn MoSCoW cho release đang xét, nhưng nếu chưa thể kết luận thì ghi rõ điều kiện/thiếu quyết định trong phần lý do. Trả lời câu hỏi thay đổi tình huống nếu policy xác nhận `PENDING` giữ capacity. Ô tự kiểm chỉ xác nhận đã điền đủ trường; nó không chấm chất lượng BA.

## Cách lập luận

- MoSCoW mô tả phạm vi của một release. `Must` cần gắn với mục tiêu đã xác nhận hoặc một điều kiện bắt buộc; tiếng nói lớn hay chức danh cao không tự làm một yêu cầu thành Must.
- Tách dependency thật khỏi thứ tự quen làm. Nếu chưa rõ một quy tắc nghiệp vụ thì có thể cần discovery/decision trước khi story đủ sẵn sàng để build hoặc test.
- BA làm rõ evidence, trade-off và tác động. Product Owner hoặc decision authority được xác định trong governance mới chốt scope/priority.
- MoSCoW không tự ánh xạ thành trường Jira Priority. Chỉ nhập backlog vào workspace sau khi xác nhận đúng project, loại issue, field mapping và quyền.

## Worked example — CR-02 auto-confirm

**Release đang xét:** MVP nhận request online, nhân viên xem và quyết định. Đây là phạm vi mô phỏng; authority vẫn cần xác nhận. CR-02 không tự vào backlog MVP chỉ vì sponsor đề xuất.

| Work item | Trạng thái hiện tại | Dependency | Đề xuất của BA để thảo luận | Ai chốt |
|---|---|---|---|---|
| [CR-02 feature: auto-confirm](https://github.com/DYBInh2k5/BA_Guide/issues/2) | Under discovery; chưa có business rule và evidence vận hành | [DEC-01](./DEC-01-Capacity-Policy-Draft.md)/BRULE-02; source capacity đa kênh; authority; quy tắc đồng thời | Chưa gán MoSCoW cho release. Giữ ngoài baseline cho tới khi scope/policy được quyết định; “chưa xếp” không đồng nghĩa `Won’t` | Product/release owner và business authority theo governance |
| [DR-CAP-01: xin snapshot/event history và xác nhận coverage](./65-Capacity-Data-Request-and-Quality-Checklist.md) | Draft; chưa được data owner chấp nhận | Data owner, scope/date range, privacy/access review | Đưa discovery task ra quyết định ưu tiên sớm vì nó có thể mở khóa DEC-01. Ghi deadline/effort sau khi owner xác nhận; không tự gắn `Must` | Product/decision owner chọn thứ tự; Data owner xác nhận khả năng cung cấp |
| DEC-01: trạng thái nào giữ capacity | Open/TBD | Business/Operations evidence và người có authority | Là decision/dependency, không phải story implementation. Đặt ngày review hoặc trigger; chưa chốt thì acceptance policy-dependent vẫn `Blocked` | Business authority được governance chỉ định |
| [AC-CONC-01 / T-CONC-03](./31-Concurrency-Idempotency-va-Test-Design.md) | Draft test basis; chưa chạy | Approved capacity policy, source, engineering approach, QA environment | Cho phép refinement/design song song nếu nhóm thấy hữu ích; chưa tuyên bố test executable/pass trước khi oracle và harness rõ | Product/Operations chốt oracle; QA/Engineering chốt cách chạy và evidence |

**Vì sao không ghi CR-02 là `Won’t have this time` ngay?** `Won’t` là quyết định loại khỏi release, cần người có quyền chốt và ghi rationale/review trigger. Hiện case chỉ thiếu thông tin và chưa có disposition; trạng thái trung thực là `Under discovery`.

**Dependency khác với thứ tự ưu tiên:** DR-CAP-01 có thể là việc nên làm sớm vì nó mở đường tới DEC-01. Nhưng MoSCoW của một feature và priority của discovery task là hai quyết định có thể khác nhau. Đừng cộng chúng thành một điểm số duy nhất trong Excel.

## Evidence học tập

Giữ bản gốc nguyên trạng; lưu bản copy đã tự điền, kèm một đoạn giải thích ngắn về điều bạn chưa thể kết luận và evidence nào có thể làm đổi priority. Gửi bản copy hoặc dán câu trả lời vào hội thoại để được review. Workbook mẫu do trợ lý chuẩn bị không phải bằng chứng người học đã thực hành; tracker năng lực chỉ cập nhật sau khi xem bài làm cá nhân.

## Liên kết

- [Bài 50 — khung phân tích ưu tiên](./50-Backlog-Prioritization-Decision-Lab.md)
- [Bài 51 — chuẩn bị CSV cho Jira](./51-Jira-CSV-Backlog-Staging-Lab.md)
- [Bài 52 — Confluence và decision log](./52-Confluence-Decision-Log-and-Canonical-Page.md)
- [CSV backlog staging](./Jira-Backlog-Import-Staging.csv)

## Hướng dẫn sau khi tự làm

Sau khi hoàn thành bản copy cá nhân, dùng [Bài 54 — hướng dẫn phân tích ưu tiên backlog bằng Excel](./54-Huong-Dan-Uu-Tien-Backlog-Excel.md) để đối chiếu cách lập luận theo điều kiện. Ví dụ trong bài 54 không thay thế quyết định release của người có thẩm quyền.
