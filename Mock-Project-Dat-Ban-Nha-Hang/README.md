# Dự án mẫu BA: Đặt bàn nhà hàng trực tuyến

## Mục tiêu học tập

Thực hành vòng đời BA từ khám phá vấn đề đến đặc tả, mô hình hóa, backlog và UAT. Đây là case study giả lập; mọi số liệu bên dưới là giả định để học.

## Học theo lộ trình
Bắt đầu tại [Lộ trình BA từ nền tảng đến portfolio](./00-BA-Learning-Roadmap.md), sau đó cập nhật [BA Tool Mastery Tracker](./24-BA-Tool-Mastery-Tracker.md).

## Giả thuyết bối cảnh để luyện tập
Scenario giả định nhà hàng nhận đặt bàn qua điện thoại và mạng xã hội, có thể ghi chép thủ công. Trùng bàn, bỏ lỡ yêu cầu và thiếu dữ liệu là giả thuyết cần kiểm chứng; chưa có nhà hàng, stakeholder hay dữ liệu vận hành thật.

## Phương án sản phẩm giả định
- Option để đánh giá: cho khách xem khung giờ còn chỗ và gửi yêu cầu đặt bàn trực tuyến.
- Giúp nhân viên xác nhận, quản lý và cập nhật trạng thái đặt bàn.
- Nếu option được chọn: đo tỷ lệ yêu cầu được xử lý và tỷ lệ khách đến đúng hẹn.

## Bộ hồ sơ
1. `01-Project-Charter.md` — mục tiêu, phạm vi, giả định, chỉ số.
2. `02-Stakeholders-Elicitation.md` — stakeholder, kế hoạch khảo sát, câu hỏi phỏng vấn.
3. `03-Requirements-Backlog.md` — yêu cầu, user stories, tiêu chí chấp nhận, ưu tiên.
4. `04-Process-and-Data.md` — quy trình, mô hình dữ liệu, luồng đặt bàn.
5. `05-API-and-UAT.md` — API mẫu và test UAT.
6. `06-Bai-tap-Kham-pha-van-de.md` — worksheet phỏng vấn stakeholder.
7. `07-Minh-hoa-Phong-van-va-Phan-tich.md` — hội thoại giả lập, problem statement, chỉ số và As-Is flow.
8. `08-Stakeholder-Map-RACI.md` — stakeholder register, power-interest, RACI và engagement plan.
9. `09-BPMN-Modeling-Lesson.md` — BPMN 2.0, quy trình As-Is và bài thực hành draw.io.
10. `09-Reservation-As-Is.drawio` — sơ đồ quy trình As-Is nháp để mở và chỉnh sửa trong draw.io.
11. `Postman-Collection.json` — collection mẫu để import vào Postman.
12. `10-Gap-Analysis-va-To-Be.md` — phân tích khoảng cách, đề xuất To-Be và truy vết pain point → yêu cầu → nghiệm thu.
13. `10-Reservation-To-Be.drawio` — sơ đồ To-Be mẫu để mở và chỉnh sửa trong diagrams.net.
14. `11-Backlog-Refinement-va-Jira.md` — ưu tiên backlog, tiêu chí Ready và bài tập chuyển story sang Jira.
15. `12-Data-Modeling-SQL-API.md` và `Reservation-Practice.sql` — mô hình dữ liệu, SQL và bài thực hành Postman.
16. `13-Use-Case-Data-Flow-UAT.md` — đặc tả use case, data flow, ma trận truy vết và quy trình nghiệm thu UAT.
17. `14-Sequence-Diagram-va-Figma-Flow.md` — sequence diagrams, user flow và link prototype Figma.
18. `practice-api/server.js` và `15-Postman-Practice-Lab.md` — mock API local và hướng dẫn luyện Postman.
19. `16-Solution-Evaluation-va-Benefit-Realization.md` và `outputs/ba-learning/BA-Benefit-Realization-Tracker.xlsx` — đo lợi ích sau triển khai, dashboard Excel với dữ liệu giả lập.
20. `17-Change-Control-va-Risk-Management.md` — phân tích CR-01, tác động thay đổi, decision log và risk register.
21. `18-Portfolio-Case-Study.md` — câu chuyện dự án, map artifact, lời giới thiệu phỏng vấn và checklist portfolio trung thực.
22. `19-Strategic-Analysis-va-Business-Case.md` — options analysis, feasibility, benefits map, kinh tế dự án và recommendation có điều kiện.
23. `20-Agile-Discovery-Delivery-va-Story-Mapping.md` và `20-Reservation-Story-Map.drawio` — story map, slicing, refinement, Scrum collaboration, quality gates và tool lab.
24. `21-NFR-Quality-Attributes-va-Operational-Readiness.md` — quality scenarios, NFR catalog, traceability, verification và readiness trước pilot/release.
25. `22-Traceability-va-Impact-Analysis.md` và `outputs/ba-rtm-empty-state-update-20261121/Requirements-Traceability-and-Impact-Analysis.xlsx` — trace hai chiều, dashboard gap/status và impact analysis mẫu cho CR-01; [workbook thực hành CR-02](./outputs/cr02-impact-practice-20261123/CR02-Impact-Analysis-Practice.xlsx) có sheet Worked Example và sheet bài tập còn trống; bổ sung AC-US02-04/UAT-11 ở trạng thái draft.
26. `23-BA-Planning-va-Governance.md` — BA approach/work plan, decision rights, information management, collaboration và cải tiến cách làm BA.
27. `24-BA-Tool-Mastery-Tracker.md` — scorecard năng lực người học, bài lab theo tool và điều kiện đánh giá bằng evidence.
28. `25-Root-Cause-Analysis-va-Problem-Validation.md` và `25-Reservation-Fishbone.drawio` — fishbone, 5 Whys, evidence plan và thử nghiệm giả thuyết nguyên nhân.
29. `26-Business-Rules-va-Decision-Tables.md` và `outputs/decision-table-lab/Business-Rules-Decision-Table-Lab.xlsx` — rule catalog, decision table tiếp nhận booking, capacity/state gaps và trace tới UAT.
30. `27-Decision-Facilitation-va-Workshop.md` — workshop 45 phút, lựa chọn BRULE-02, decision/action log và tool lab liên công cụ.
31. `outputs/evidence-analysis-lab/Pending-Decision-Evidence-Lab.xlsx` — fixture 20 reservation requests giả lập để luyện lọc, công thức thời gian xử lý và nhận diện missing evidence.
32. `Reservation-Capacity-Analysis-Lab.sql` — lab SQLite so sánh rủi ro capacity giữa hai giả định xử lý PENDING.
33. `28-Decision-Brief-BRULE-02.md` — decision brief mô phỏng, evidence gap, options, khuyến nghị có điều kiện và impact map.
34. `29-Functional-Decomposition-Sitemap-Function-List.md` — phân rã chức năng, sitemap, function list và trace tới Use Case/AC/UAT.
35. `30-AI-BA-va-Ban-do-Frameworks.md` — AI human review lab và bản đồ BABOK/PMBOK/ISTQB/Scrum nối với các chủ đề trong ảnh gốc.
36. `31-Concurrency-Idempotency-va-Test-Design.md` — phân tích tranh chỗ đồng thời, retry sau timeout, acceptance criteria và test evidence.
37. `32-Stakeholder-Interview-Roleplay.md` — role-play elicitation, khung ghi chép, evidence plan và rubric tự đánh giá.
38. `32-Discovery-Interview-Workshop.drawio` — canvas chỉnh sửa được cho problem/evidence/assumption/open question/action.
39. `33-Portfolio-Presentation-Storyboard.md` — storyboard portfolio 5 phút, lời nói, Q&A và cách trình bày evidence; [deck Figma Slides template 6 slide](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd) do trợ lý tạo và đã kiểm tra trực quan ngày 04-12-2026; evidence cá nhân còn để trống.
40. `34-URD-SRS-va-Functional-Specification.md` — ranh giới URD/SRS/functional spec, ví dụ đặc tả và trace sang process/API/data/UAT; tên gọi tùy quy ước tổ chức.
41. `35-Systems-Thinking-SDLC-va-Approach-Selection.md` — system boundary, lifecycle, loại dự án IT, predictive/adaptive/hybrid và bài chọn approach theo evidence.
42. `35-Reservation-System-Context.drawio` và `35-Reservation-System-Context.svg` — sơ đồ ngữ cảnh hệ thống draft có thể chỉnh sửa và bản xem nhanh.
43. `36-System-Context-Drawio-Lab.md` — bài lab tự dựng sơ đồ trong diagrams.net, kiểm tra flow, open question và rubric portfolio.
44. `37-Context-to-BPMN-Bridge-Lab.md` — chuyển ranh giới system context thành BPMN As-Is có chú thích nguồn và khoảng trống elicitation.
45. `38-Gap-Analysis-Practice-Worksheet.md` — worksheet tự phân tích evidence/hypothesis/options, viết To-Be và trace tới AC/test.
46. `39-Reservation-Use-Case.drawio` — UML Use Case Diagram draft với system boundary, actor và mục tiêu; policy/permission còn mở.
47. [FigJam BA Practice Project — Restaurant Reservation](https://www.figma.com/board/7LYVkZAA5GmONDQwuynpQ7) — board sáu chặng lifecycle, khu 07 requirement slicing cho timeout/retry booking trùng, khu 08 benefit realization, khu 09 CR-01 triage và khu 10 CR-02 impact/options/decision gate. Khu 10 là scaffold học tập, chưa phải evidence người học.
48. `40-Gap-Analysis-Coached-Example.md` — worked example có evidence labels, hypothesis có thể bác bỏ, options trade-off, To-Be giả thuyết, trace tới test và lab FigJam.
49. `postman-v3/` — Postman Collection v3 YAML, 13 request, local environment `BA Local` và hướng dẫn chạy request bằng Postman CLI; `Postman-Collection.json` vẫn là nguồn interchange v2.1. Health check và request 11/12 đã được trợ lý chạy bằng CLI; các lần chạy này không phải evidence người học tự thực hành. Request 11 có 3 assertions pass; request 12 có 3 assertions pass nhưng exit code 1 do HTTP 404.
50. `41-BPMN-to-Requirements-Lab.md` — nối evidence/quy trình As-Is với need, requirement, AC, test evidence và traceability; có tool lab FigJam/draw.io/Jira-or-spreadsheet.
51. `42-UAT-Evidence-Defect-Triage-and-Signoff.md` — bài lab UAT-11 với execution log, worked example giả lập, defect/change triage và ba gate UAT → release readiness → benefit review.
52. `43-Capstone-BA-End-to-End-Practice.md` — capstone tự làm từ discovery tới decision, requirements, tool practice, change impact và portfolio pitch.
53. `44-Lab-Chuyen-Cong-Cu-Visual-Paradigm-Miro-FigJam.md` — dựng cùng mô hình UML trên draw.io/Visual Paradigm và chạy workshop evidence-to-decision trên Miro/FigJam.
54. `45-Frameworks-BA-PMBOK-Scrum-ISTQB-Lab.md` — áp dụng BABOK, PMBOK, Scrum và ISTQB vào cùng CR SMS; map quyết định, role, test basis và trace.
55. `outputs/cr-sms-framework-practice-20261123/CR-SMS-Options-Impact-Traceability.xlsx` — workbook Excel thực hành decision matrix, sensitivity, change impact và trace Need→Test; có sheet ví dụ minh họa và sheet thực hành để trống.
56. `46-Need-Requirement-AC-Test-Oracle.md` — phân biệt need, requirement, design decision, AC, test case và oracle bằng CR-SMS; có worked example, bài phân loại và vertical slice.
57. `47-API-Timeout-Retry-Reconciliation-Lab.md` — mô hình hóa timeout ambiguity, retry/idempotency policy, evidence để phân biệt human resend với automatic retry (H-03), bài chạy mock Postman và giới hạn evidence.
58. `48-Stakeholder-Interview-Change-Request-Practice.md` — worked role-play sponsor đề xuất SMS, cách hỏi need/evidence/outcome/authority và rubric phỏng vấn.
   - Sơ đồ companion: [48-Roleplay-Capacity-Partial-As-Is.drawio](./48-Roleplay-Capacity-Partial-As-Is.drawio) — BPMN partial, gắn nhãn nguồn mô phỏng và policy còn mở.
59. [Bài 57 — Attendance Rate bằng Excel](./57-Attendance-Rate-Excel-Practice.md) và [workbook thực hành](./outputs/attendance-rate-practice-20261123/Attendance-Rate-Practice.xlsx) — cohort, denominator, unknown outcome, outcome coverage và caveat KPI.
60. [Bài 58 — Attendance Rate bằng SQL](./58-Attendance-Rate-SQL-Practice.md) và `Attendance-Rate-Analysis-Lab.sql` — chuyển metric Excel thành CTE/query SQLite, đối soát unknown và phân đoạn theo kênh.
61. [Workbook execution log Postman/SQL](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/Postman-SQL-Execution-Log.xlsx) — template nhập actual/evidence do người học tự chạy; oracle nháp, in-memory mock và SQLite fixture được phân biệt.
62. [Workbook sensitivity cho DEC-01](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/Capacity-Policy-Sensitivity.xlsx) — thay đổi giả định capacity/occupancy để so sánh kịch bản; không chọn policy thay authority.
66. [Canvas workshop BRULE-02 cho draw.io](./27-BRULE-02-Decision-Workshop-Canvas.drawio) — template Evidence / Assumptions / Options / Decisions và action log; bản gốc do trợ lý chuẩn bị, chưa phải evidence cá nhân.
63. [59 — Metric specification: acknowledgement latency](./59-Acknowledgement-Latency-Metric-Spec.md) — nối need “khách biết request đã được nhận” với event, cohort, coverage, instrumentation, privacy và giới hạn suy luận; toàn bộ case là mô phỏng.
64. [Jira ACK backlog staging](./Jira-ACK-Backlog-Staging.csv) — mini backlog 1 Epic + 1 Story draft + 1 discovery Task để luyện CSV/hierarchy; chưa import vào Jira.
65. [ACK UAT execution log template](./ACK-UAT-Execution-Log-Template.csv) — bốn hàng TC-ACK-01..04 để người học tự ghi expected/actual/oracle/evidence; trạng thái khởi đầu Not run.
66. [60 — Acknowledgement latency bằng SQL](./60-Acknowledgement-Latency-SQL-Practice.md) và [fixture/query SQLite](./Acknowledgement-Latency-Analysis-Lab.sql) — luyện latency, median/p90, timestamp completeness, valid coverage và phân biệt missing/invalid; dữ liệu synthetic.
67. [61 — Từ metric tới decision brief](./61-Metric-to-Decision-Brief-Lab.md) — cân nhắc lựa chọn SMS/status/email/discovery bằng evidence, trade-off, governance và pilot readiness; bổ sung phiếu yêu cầu dữ liệu DR-STATUS-01, grain/tử số/mẫu số, coverage và quyền truy cập.
68. [Status inquiry coding practice CSV](./Status-Inquiry-Coding-Practice.csv) — 12 case role-play synthetic để tự phân loại H1/H2/H3/Unknown, luyện PivotTable và linkage coverage; không phải customer research.
69. [Workbook thực hành coding cuộc gọi](./outputs/status-inquiry-coding-lab-20261126/Status-Inquiry-Coding-Practice.xlsx) — Summary có formula counts/coverage và Coding practice có dropdown/editable fields; bảng tổng hợp theo channel là formula-based, không phải native PivotTable. Tất cả records là giả lập.
70. [Lab Power BI trong bài 61](./61-Metric-to-Decision-Brief-Lab.md) — nhập CSV inquiry giả lập, kiểm tra grain/coverage, tạo DAX measures và matrix/slicer; không coi sample 12 case là dữ liệu khách thật.
71. [Bản workbook CR-02 có dòng EV-07 cho DR-CAP-01](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/CR02-Impact-Analysis-DR-CAP-01.xlsx) và phần thực hành ở [bài 65](./65-Capacity-Data-Request-and-Quality-Checklist.md) — nối request về channel/source/history với impacts I-02/I-05; owner, reviewer và evidence thật còn để trống.
72. [Workbook DEC-01 Decision Analysis Practice](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/DEC-01-Decision-Analysis-Practice.xlsx) — giữ sensitivity fixture và thêm sheet readiness/option analysis có vùng người học tự điền; không chấm điểm hay chọn policy thay authority.
73. [37-Roleplay-32-Partial-As-Is.drawio](./37-Roleplay-32-Partial-As-Is.drawio) — BPMN partial riêng cho role-play DISC-01/03, có source, message/sequence flow và open handoff; tách biệt gateway của scenario bài 07.
71. [Lab GitHub Issues cho BA](./64-GitHub-Issues-BA-Change-Control-Lab.md) — tự phân tích Issue #1 CR-01, phân biệt Issue/PR/decision, ghi evidence và giữ trạng thái Open khi chưa có disposition được duyệt.

## Lộ trình học trong case study

| Chặng | Năng lực BA | Thực hành/công cụ | Đầu ra |
|---|---|---|---|
| 1 | Tư duy BA, stakeholder, SDLC, BABOK | Phân biệt vấn đề, nhu cầu, giải pháp; phỏng vấn mô phỏng | Problem statement, stakeholder map |
| 2 | Elicitation và phân tích quy trình | Miro hoặc FigJam cho workshop; draw.io cho BPMN | As-Is/To-Be, quy tắc nghiệp vụ, pain points |
| 3 | Quản lý và đặc tả yêu cầu | Jira/Confluence hoặc tài liệu Markdown | BRD/FRD, user stories, acceptance criteria, traceability |
| 4 | Mô hình hóa hệ thống | Visual Paradigm/draw.io | Use case, activity, sequence, ERD, data dictionary |
| 5 | Phân tích trải nghiệm và giao diện | Figma | User flow, wireframe, prototype và phản hồi stakeholder |
| 6 | API và dữ liệu | Postman, SQL, Excel; Power BI khi có dữ liệu phù hợp | API request/response, truy vấn kiểm tra, chỉ số sản phẩm |
| 7 | Delivery và chất lượng | Jira, Scrum, UAT, change control | Backlog, sprint-ready stories, test cases, sign-off, change impact |
| 8 | Portfolio và ứng tuyển | Case study, thuyết trình, phỏng vấn mô phỏng | Bộ hồ sơ dự án và câu chuyện STAR |

## Nguyên tắc học
- Không coi nội dung giả lập trong hồ sơ là sự thật đã được stakeholder xác nhận.
- Mỗi quyết định phải truy được về mục tiêu, stakeholder hoặc bằng chứng.
- Học công cụ theo nhiệm vụ BA: đầu vào là gì, thao tác nào cần làm, đầu ra dùng cho ai.
- Recheck 04-12-2026: Plugin Management báo Atlassian `installed: false` và không có Jira/Confluence tools trong phiên Codex hiện tại; các ghi nhận site/quyền ở ngày trước là lịch sử, không xác nhận kết nối hiện thời. Backlog vẫn ở CSV staging/offline. Trong lần kiểm tra 25-11-2026, Postman Desktop không xuất hiện trong app inventory nên UI/Local Files chưa xác nhận; `postman --version` trả `1.93.0`, Node.js trả `v22.20.0`. Các lần CLI chạy mock trước do trợ lý thực hiện, không phải evidence kỹ năng người học. Health/UAT-05 chỉ phản ánh mock; policy UAT vẫn Blocked vì DEC-01 Open.
- Board FigJam dự án mẫu: [BA Practice Project — Restaurant Reservation](https://www.figma.com/board/7LYVkZAA5GmONDQwuynpQ7), tạo trong team `Bình Võ Duy's team`; khu 07 requirement slicing, khu 08 benefit realization, khu 09 CR-01 và khu 10 CR-02 impact map. Board là tài liệu học do trợ lý soạn, không phải evidence kỹ năng người học.

## Tiến độ
Lộ trình gợi ý: [8 tuần học và thực hành tool](./24-BA-Tool-Mastery-Tracker.md#lộ-trình-học-8-tuần). Năng lực vẫn ở trạng thái chưa đánh giá cho tới khi có artifact tự thực hành.
- [x] Tạo case study và bộ hồ sơ nền.
- [ ] Chặng 1: khám phá vấn đề và xác nhận stakeholder.
- [ ] Chặng 2: mô tả quy trình hiện tại và quy trình mong muốn.
- [ ] Chặng 3: rà soát, ưu tiên và truy vết yêu cầu.
- [ ] Chặng 4–7: mô hình, prototype, API/data, delivery/UAT, change control và risk management.
- [ ] Chặng 8: portfolio và phỏng vấn.

Bài tiếp theo sau BPMN: [từ quy trình đến yêu cầu có thể kiểm chứng](./41-BPMN-to-Requirements-Lab.md). Các tài liệu khác: [worksheet Gap Analysis → To-Be → kiểm chứng](./38-Gap-Analysis-Practice-Worksheet.md), [worked example có hướng dẫn](./40-Gap-Analysis-Coached-Example.md), [lab system context với diagrams.net](./36-System-Context-Drawio-Lab.md), [lab nối context sang BPMN](./37-Context-to-BPMN-Bridge-Lab.md), [worksheet khám phá vấn đề](./06-Bai-tap-Kham-pha-van-de.md), [ví dụ phỏng vấn](./07-Minh-hoa-Phong-van-va-Phan-tich.md), [role-play phỏng vấn stakeholder](./32-Stakeholder-Interview-Roleplay.md), [stakeholder map/RACI](./08-Stakeholder-Map-RACI.md), [bài BPMN](./09-BPMN-Modeling-Lesson.md), [bài Gap Analysis/To-Be](./10-Gap-Analysis-va-To-Be.md), [bài backlog/Jira](./11-Backlog-Refinement-va-Jira.md), [bài dữ liệu/API](./12-Data-Modeling-SQL-API.md), [bài Use Case/UAT](./13-Use-Case-Data-Flow-UAT.md), [bài sequence/Figma](./14-Sequence-Diagram-va-Figma-Flow.md), [bài Postman API lab](./15-Postman-Practice-Lab.md), [bài đánh giá giải pháp và workbook Excel](./16-Solution-Evaluation-va-Benefit-Realization.md), [bài change control và risk management](./17-Change-Control-va-Risk-Management.md), [case study portfolio](./18-Portfolio-Case-Study.md), [bài Strategic Analysis và Business Case](./19-Strategic-Analysis-va-Business-Case.md), [bài Agile Discovery/Delivery](./20-Agile-Discovery-Delivery-va-Story-Mapping.md), [bài NFR/Operational Readiness](./21-NFR-Quality-Attributes-va-Operational-Readiness.md), [bài Traceability/Impact Analysis](./22-Traceability-va-Impact-Analysis.md), [bài BA Planning/Governance](./23-BA-Planning-va-Governance.md), [tool mastery tracker](./24-BA-Tool-Mastery-Tracker.md), [bài root cause/problem validation](./25-Root-Cause-Analysis-va-Problem-Validation.md), [bài business rules/decision tables](./26-Business-Rules-va-Decision-Tables.md), [bài workshop ra quyết định](./27-Decision-Facilitation-va-Workshop.md), [bài concurrency/retry/test design](./31-Concurrency-Idempotency-va-Test-Design.md), [bài URD/SRS và functional spec](./34-URD-SRS-va-Functional-Specification.md), [bài tư duy hệ thống/SDLC/chọn approach](./35-Systems-Thinking-SDLC-va-Approach-Selection.md), [sơ đồ system context editable](./35-Reservation-System-Context.drawio).




































## Bài tiếp theo

- [49 — Backlog refinement và chẻ User Story](./49-Backlog-Refinement-va-Story-Splitting-Lab.md): chẻ epic, viết AC, làm rõ dependency và kiểm tra độ sẵn sàng.
- [50 — Ưu tiên backlog bằng quyết định có căn cứ](./50-Backlog-Prioritization-Decision-Lab.md): dùng MoSCoW, evidence, dependency và decision log để thảo luận phạm vi release.
- [51 — Chuẩn bị backlog để nhập vào Jira](./51-Jira-CSV-Backlog-Staging-Lab.md): kiểm tra CSV staging, map field và xác minh parent/dependency sau import.
- [63 — Jira CSV import: bài thực hành cá nhân](./63-Jira-Import-Hands-On-Checkpoint.md): tự review Story, lập mapping, ghi QA và phân biệt evidence CSV với evidence Jira; có worked example cho Story ID 3, gồm AC gap, parent-vs-dependency và mapping candidate.
- [CSV backlog staging](./Jira-Backlog-Import-Staging.csv): 1 Epic + 5 Story + 3 discovery Task giả lập (capacity decision, evidence DR-CAP-01 và incident CHAT-DB-01); 9 work item, chưa được nhập vào Jira.
- [52 — Confluence: trang chuẩn và decision log](./52-Confluence-Decision-Log-and-Canonical-Page.md): giữ một nguồn chuẩn, trace quyết định tới Jira và test, ghi rõ draft/approved.
- [DEC-01 — PENDING occupancy policy](./DEC-01-Capacity-Policy-Draft.md): trang Confluence-ready, còn Open; chưa phải policy được duyệt hay nội dung đã tạo trong Confluence.
- [53 — Thực hành ưu tiên backlog bằng Excel](./53-Backlog-Priority-Excel-Practice.md): tự lập luận priority cho C-02, ghi dependency/evidence/authority và thử cập nhật khi policy thay đổi.
- [Workbook thực hành C-02](./outputs/priority-practice-20261123/Backlog-Priority-Practice.xlsx): bản mẫu còn trống để người học tự điền.
- [GitHub Issue #2 — CR-02 auto-confirm](https://github.com/DYBInh2k5/BA_Guide/issues/2): bài lab change control nối decision brief BRULE-02, SQL fixture và traceability; giữ Under discovery cho tới khi có evidence và authority.
- [65 — Phiếu yêu cầu dữ liệu capacity](./65-Capacity-Data-Request-and-Quality-Checklist.md): xác định scope, data dictionary ứng viên, quality checks, metric và điều kiện evidence trước khi đề xuất policy.
- [66 — Từ change request đến backlog và kiểm thử có truy vết](./66-Backlog-to-Acceptance-Traceability-Workshop.md): chẻ CR-02 thành discovery/decision/story/AC, ghi dependency, readiness và trace tới UAT mà không biến policy Open thành baseline.

### Thực hành analytics bằng Excel

- [Bài 56 — định nghĩa tỷ lệ gửi email thất bại](./56-Email-Delivery-Metric-Excel-Practice.md)
- [Workbook Practice và Answer Key](./outputs/notification-failure-rate-practice-20261123/Email-Delivery-Metric-Practice.xlsx)

Workbook dùng event log giả lập để luyện numerator/denominator, dedup theo Message ID, retry, unknown outcome và giới hạn suy luận. Bản mẫu do trợ lý chuẩn bị không được tính là bằng chứng kỹ năng của người học.

### Thực hành SQL trên máy

- [Bài 62 — chạy SQL với Node.js](./62-SQL-Lab-Node-SQLite.md): dùng Node.js 22.5+ và database trong bộ nhớ, không cần cài SQLite riêng.
- [Truy vấn khởi đầu](./Reservation-SQL-Query.sql) và [runner SELECT-only](./run-reservation-sql.mjs).

Đây là lab do trợ lý chuẩn bị; chỉ ghi nhận năng lực sau khi người học tự chạy, sửa truy vấn và giải thích kết quả.
