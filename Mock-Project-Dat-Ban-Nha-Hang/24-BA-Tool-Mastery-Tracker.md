# 24 — BA Tool Mastery Tracker

## Mục đích

Đây là tracker để đi từ “đã có artifact mẫu” tới “tự làm và giải thích được”. File/project do trợ lý tạo **không chứng minh người học đã thành thạo**. Cột năng lực người học bắt đầu ở `Chưa đánh giá` cho tới khi bạn tự thao tác và có evidence.

Thành thạo công cụ không có nghĩa phải biết mọi sản phẩm thương mại. Hãy học theo nhóm năng lực có thể chuyển giao: backlog/knowledge base, process modeling, prototyping/workshops, API/data, analytics, testing/governance. Mỗi tool có giao diện khác nhau nhưng cùng mục tiêu BA.

## Thang năng lực

| Cấp | Mô tả | Bằng chứng tối thiểu |
|---|---|---|
| 0 — Chưa thử | Chưa tự thao tác | Chưa có evidence |
| 1 — Làm theo hướng dẫn | Hoàn thành bài lab theo từng bước | Artifact đầu tiên và ghi lại blocker |
| 2 — Tự làm | Tạo/sửa artifact từ brief mới, không dựa hoàn toàn vào mẫu | Artifact mở được, có version, nội dung đúng và giải thích lựa chọn |
| 3 — Có thể dẫn dắt | Chọn tool phù hợp, hỗ trợ stakeholder/team, xử lý lỗi và trade-off | Walkthrough, review feedback, traceability và phương án thay thế |

Mỗi assessment điền: `ngày | artifact/link | task tự làm | reviewer/feedback | điều cần luyện`. Không chấm bản assistant làm là level của người học.

## Công cụ và bài thực hành trong dự án

| Công cụ / nhóm | Evidence đang có trong workspace | Bài tự làm tiếp theo | Tiêu chí để lên level 2 |
|---|---|---|---|
| Markdown / tài liệu BA | Charter, elicitation, URD/SRS, functional spec, backlog, NFR, governance, portfolio, [Need → Requirement → AC → Test Oracle](./46-Need-Requirement-AC-Test-Oracle.md) và [phỏng vấn stakeholder về CR](./48-Stakeholder-Interview-Change-Request-Practice.md) | Tự hỏi sponsor theo role-play, ghi reported/evidence/assumption/options/decision/unknown, tóm tắt và xin xác nhận; nối kết quả tới requirement/AC/test oracle | Câu hỏi trung lập; source/owner/authority rõ; không nhầm proposal với approval; trace từ need tới verification |
| diagrams.net / draw.io | BPMN As-Is/To-Be, [stakeholder map](./08-Stakeholder-Map.drawio), [incident stakeholder/evidence map](./Double-Booking-Incident-Stakeholder-Evidence-Map.drawio), story map, fishbone, system context, [Use Case Diagram](./39-Reservation-Use-Case.drawio) và các bản annotation do trợ lý tạo | Với incident map, lưu bản copy; tự chọn stakeholder cần hỏi trước, thêm câu hỏi/evidence cần thu và đánh dấu quyền quyết định `Unknown` nếu chưa xác minh. Chỉ chuyển sang BPMN trong [lab Context → BPMN](./37-Context-to-BPMN-Bridge-Lab.md) khi đã có các bước được nguồn hỗ trợ; không nối flow chưa biết | Tự dựng boundary/process/use case; actor và mục tiêu đúng; flow/association không bị nhầm; unknowns có owner/evidence; file mở được và có version; phân biệt sample do trợ lý chuẩn bị với artifact cá nhân |
| Visual Paradigm | Có hướng dẫn chọn công cụ UML, chưa có bằng chứng người học đã tự thao tác Visual Paradigm | Làm [lab chuyển công cụ](./44-Lab-Chuyen-Cong-Cu-Visual-Paradigm-Miro-FigJam.md): dựng cùng Use Case Diagram như draw.io; ghi blocker nếu chưa có license/access | Artifact tự tạo mở được; UML semantics nhất quán; giải thích khác biệt thao tác/export; không tự nhận đã dùng nếu chỉ xem hướng dẫn |
| Figma Design | Ba màn form/PENDING/staff queue và deck Slides là mẫu do trợ lý tạo; lần kiểm tra hiện tại xác thực tài khoản `Cody empire` với team `Cody empire's team` và `ssb`. Quyền với team `Bình Võ Duy's team` và deck cũ chưa xác nhận lại. | Tự dựng clickable prototype trong file/team đang truy cập được sau khi quyền được xác minh; nếu chưa, dùng draw.io/Markdown để hoàn thành state/exception trước | Người review hoàn thành task mà không hiểu PENDING là confirmed; feedback và version được ghi |
| FigJam | Board dự án cũ vẫn có link nhưng lần mở hiện tại trả access denied cho tài khoản đang kết nối; chưa có artifact FigJam tự làm được xác nhận. | Khi board truy cập được, tự tạo/copy khu workshop và ghi evidence/owner/options/decision; hiện dùng draw.io hoặc Markdown để luyện cùng mục tiêu | Artifact tự làm mở được; source, trade-off, owner và gate được giải thích; scaffold do trợ lý tạo không tính là evidence |
| Jira | Có CSV backlog và checkpoint offline. Tool Atlassian xuất hiện nhưng lần gọi read-only gần nhất trả `USER_NOT_LOGGED_IN`; chưa xác nhận project hoặc sandbox truy cập được. | Dùng CSV/Markdown staging; chỉ nhập khi Atlassian login và đúng sandbox được xác nhận | Issue có owner/status/AC/source links; board phản ánh flow thật; history truy được; người học giải thích được field mapping |
| GitHub Issues | Repo portfolio `DYBInh2k5/BA_Guide` đã xác thực; Issue #1 CR-01 và [Issue #2 CR-02](https://github.com/DYBInh2k5/BA_Guide/issues/2) là fixture do trợ lý tạo. Issue #2 hiện `Open` và nội dung ghi `Under discovery`. [Lab 64](./64-GitHub-Issues-BA-Change-Control-Lab.md) và [bài 66](./66-Backlog-to-Acceptance-Traceability-Workshop.md) hỗ trợ luyện change control/backlog. | Tự viết analysis comment theo Lab 64 hoặc bản copy riêng: source/evidence, options, impact, AC/test trace và status decision; không đóng issue khi chưa có disposition/owner | Phân biệt issue tracker với approved baseline; source, open questions, links, owner/decision path và trạng thái trung thực |
| Confluence | Có governance guidance và canonical-page lab; Atlassian read-only calls hiện trả `USER_NOT_LOGGED_IN`, nên chưa xác nhận space/page thực tế. | Luyện trên Markdown; sau khi login, xác minh space phù hợp trước khi tạo canonical page/decision log | Version/owner/approval rõ; phân biệt Draft với Approved; không copy backlog/AC thành nhiều nguồn mâu thuẫn |
| Postman | Repo có collection v2.1, Postman v3 YAML, local environment và mock API. Không tìm thấy Postman connector; Postman Desktop không xuất hiện trong app inventory lần này, nên cần kiểm tra CLI/desktop ngay trước buổi lab. | Theo Lab 15, xác minh công cụ local và baseUrl, rồi tự chạy health/validation request trong mock; không dùng dữ liệu khách thật | Giải thích method/path/header/body/status/error; giữ actual, assertion và UAT verdict riêng; lưu execution evidence cá nhân |
| SQL / relational data | `Reservation-Practice.sql`, data model, `Reservation-Capacity-Analysis-Lab.sql` và [Lab 62 — Node.js SQLite](./62-SQL-Lab-Node-SQLite.md) | Chạy fixture bằng `node ./Mock-Project-Dat-Ban-Nha-Hang/run-reservation-sql.mjs`; phân biệt trạng thái hiện tại ở `reservation` với event trong `reservation_status_history`; so sánh occupancy theo policy PENDING | Query cá nhân chạy được; chọn đúng nguồn, grain và thời điểm; giải thích shortfall, policy assumption và giới hạn fixture; không dùng PII |
| Excel | Có workbook benefit, RTM, decision table, evidence lab và workbook CR-02. Excel có trong app inventory nhưng không chạy khi kiểm tra; không có Codex document session. Workbook CR-02 EV-07 đã được đọc: source/period/sample chưa thu, owner/reviewer trống. | Làm bản copy EV-07; lọc Status, đánh dấu role candidate là chưa xác nhận và giữ trạng thái Not collected tới khi có source thật | Công thức/nhãn đúng; actual/verdict tách; caveat rõ; không biến ô đã điền thành evidence đã thu |

| Excel analytics | [Workbook Practice/Answer Key](./outputs/notification-failure-rate-practice-20261123/Email-Delivery-Metric-Practice.xlsx) và [bài 56](./56-Email-Delivery-Metric-Excel-Practice.md) | Nhóm event theo Message ID, xác định trạng thái cuối, tính numerator/denominator và tách retry/unknown | Người học tự điền worksheet, đối chiếu công thức và giải thích giới hạn của tỷ lệ |
| Power BI / self-service analytics | [Lab Power BI trong bài 61](./61-Metric-to-Decision-Brief-Lab.md) dùng CSV 12 inquiry case synthetic | Tự import CSV, sửa data types, tạo DAX measures, matrix/slicer; không vẽ category chart khi chưa coding/review | Report cá nhân đối soát 12 cases, 10 linked, 83.3% coverage; ghi rõ dữ liệu giả lập và không suy rộng |
| API / JSON / HTTP | Sequence, mock server, Postman collection và [lab timeout/retry/đối soát](./47-API-Timeout-Retry-Reconciliation-Lab.md) | Phân tích timeout ambiguity, chạy cùng body hai lần trên mock local, lưu actual và đối chiếu giới hạn implementation | Không kết luận timeout là thất bại; phân biệt retry với submit mới; test oracle, key policy, build và evidence được ghi rõ |
| AI assistants | Prompt pattern và human review checklist trong `30-AI-BA-va-Ban-do-Frameworks.md` | Dùng AI phân loại fact/assumption/open question từ brief giả lập, truy vết source và sửa hallucination | Không đưa dữ liệu nhạy cảm; mọi claim truy được nguồn; người học giải thích được phần mình chấp nhận/sửa |
| Excel KPI / benefit realization | [Bài 57 — Attendance Rate](./57-Attendance-Rate-Excel-Practice.md) và [workbook](./outputs/attendance-rate-practice-20261123/Attendance-Rate-Practice.xlsx) | Tự phân loại booking cohort; tính attended/no-show, attendance rate và outcome coverage; nêu caveat | Workbook tự làm và metric spec có grain, cohort, numerator, denominator, unknown handling, nguồn và owner |
| SQL analytics | [Bài 58 — Attendance Rate](./58-Attendance-Rate-SQL-Practice.md) và [`Attendance-Rate-Analysis-Lab.sql`](./Attendance-Rate-Analysis-Lab.sql) | Chạy SQLite, tự viết cohort filter, tính rate/coverage và truy vấn unknown theo channel | Query cá nhân chạy được; kết quả đối soát Excel; giải thích filter và giới hạn fixture |
| Portfolio / presentation | Case study giả lập, [storyboard 5 phút và nội dung deck 6 slide](./33-Portfolio-Presentation-Storyboard.md), deck Figma Slides [BA Portfolio — Reservation Case Study Template](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd). Đã điền slide 4–6, thêm speaker notes, kiểm tra screenshot cả 6 slide và tăng tương phản footer/số trang ở slide bìa. Các ô evidence vẫn để trống; deck là template do trợ lý tạo, không phải evidence cá nhân. | Cá nhân hóa bằng artifact do bạn tự làm: ghi version, phần việc, actual, verdict, giới hạn và nguồn; sau đó luyện walkthrough 5 phút | Câu chuyện trung thực; giải thích trade-off/giới hạn; artifact cá nhân mở được, reviewer truy được evidence |

### Trạng thái tích hợp và môi trường (kiểm tra 02-12-2026)

| Công cụ | Bằng chứng hiện tại | Cách luyện có thể làm |
|---|---|---|
| Figma / FigJam | Recheck 04-12-2026: Figma API đã đọc/sửa được board [BA Practice Project — Restaurant Reservation](https://www.figma.com/board/7LYVkZAA5GmONDQwuynpQ7) trong team `Bình Võ Duy's team`; khu 07 timeout/retry, khu 08 benefit realization và khu 09 CR-01 triage đã được render kiểm tra. Khu 09 chứa prompt, sample stickies và vùng evidence/options/decision cho người học. Board cũ trong team khác vẫn không mở được để sửa. Scaffold do trợ lý tạo, không phải evidence người học. | Tự điền bản sao khu 09: evidence/owner, options/trade-off, decision/gate; ghi bản, ngày và phần cá nhân. Nối source → need → requirement → AC → test → metric/decision. |
| Jira / Confluence (Atlassian) | Kiểm tra 02-12-2026: site `reputyze-team-vx3aseym.atlassian.net` trả quyền read-write cho Jira và Confluence. Trong Jira, ba project cho phép tạo issue là `KAN` (Group 2_PTDAPM, Epic/Subtask/Feature/Task), `MDP` (My discovery project, chỉ Idea) và `SAM1` ((Example) Timeline Tracking Initiatives, Epic/Subtask/Feature/Task); không project nào là BA sandbox. Không tạo issue vào các project đó. Thử tạo trang draft riêng tư trong personal space ngày 25-11 trước đây bị `permission_denied`; chưa xác minh lại quyền tạo page ở space khác và hiện chưa có Jira issue học tập. | Xin admin cấp Jira sandbox và chỉ định Confluence space phù hợp; dùng [CSV ACK staging](./Jira-ACK-Backlog-Staging.csv) offline trong lúc chờ. Khi sandbox sẵn, import bản copy, xác minh field mapping, hierarchy, issue links và permissions trước khi dùng backlog. |
| ClickUp | Tool hiện diện nhưng truy vấn user trả về `no authorized workspaces`; chưa đọc hoặc ghi được workspace. | Kết nối/cấp quyền workspace rồi xác minh bằng thao tác chỉ đọc; không tạo project/task khi chưa xác định đúng workspace/list. |
| Postman | `postman --version` hiện trả `1.93.0`; Node.js trả `v22.20.0`. Postman Desktop không xuất hiện trong CUA app inventory của phiên hiện tại, nên UI/Local Files chưa xác nhận. Các lần mock CLI trước do trợ lý chạy, không phải evidence người học. Repo có `postman-v3/` 13 request. | Dùng [Lab 15](./15-Postman-Practice-Lab.md), [Lab 47](./47-API-Timeout-Retry-Reconciliation-Lab.md) và [execution log workbook](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/Postman-SQL-Execution-Log.xlsx); xác nhận server/environment/baseUrl, tự chạy request local, ghi status/body/reference và giới hạn. |
| Miro / bảng workshop | Chưa xác nhận Miro connector. Có thể thao tác FigJam ở team đã chọn; board scaffold do trợ lý tạo không tính là bằng chứng người học thực hành. | Làm [lab workshop chuyển giao Miro/FigJam](./44-Lab-Chuyen-Cong-Cu-Visual-Paradigm-Miro-FigJam.md) trên board FigJam mới; ghi rõ source/evidence, câu hỏi, owner/action và quyết định. |
| SQL / database | SQL script SQLite và fixture giả lập có trong workspace; [Lab 62](./62-SQL-Lab-Node-SQLite.md) chạy bằng Node.js trong bộ nhớ; chưa có execution log do người học tạo. | Chạy query từ Lab 62 và ghi vào [execution log workbook](./outputs/01a1f81d-850b-76e2-a64c-0953c973c53f/Postman-SQL-Execution-Log.xlsx): database/file, query, result, đơn vị đếm và giới hạn; không đối soát với API mock in-memory. |
| Excel | Workbook benefit, RTM, decision table, evidence lab và hai workbook practice mới có sẵn; workbook Postman/SQL là execution log trống, workbook capacity là sensitivity model có input giả lập. Chưa có bằng chứng người học tự thao tác. | Tự nhập execution log sau khi chạy Postman/SQL; đổi input capacity trong workbook sensitivity, giải thích conditional outcome và policy gap. |

Kết nối plugin và năng lực người học là hai trạng thái khác nhau: tool sẵn có không chứng minh đã thực hành; file mẫu do trợ lý tạo không được tính là evidence cấp độ của người học. Trạng thái công cụ có thể thay đổi, nên kiểm tra lại trước lab thực tế.

### Recheck kết nối mới hơn — 03-12-2026

- **Figma:** profile xác thực là Bình Võ Duy; user chọn team `Bình Võ Duy's team` (Full seat/admin). Board FigJam scaffold và deck Slides template mới đã được tạo. Deck Slides mới [BA Portfolio — Reservation Case Study Template](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd) gồm 6 slide theo ghi nhận tạo file; chưa thể hoàn tất kiểm tra layout do Figma MCP báo giới hạn lượt gọi Starter. Khi khả dụng, kiểm tra tiếp rồi để người học tự làm artifact cá nhân.
- **GitHub:** profile `DYBInh2k5` xác thực; repo `DYBInh2k5/BA_Guide` là nơi lưu portfolio học tập. Ngày 04-12-2026 đã tạo [Issue #1 — BA LAB CR-01 SMS](https://github.com/DYBInh2k5/BA_Guide/issues/1) để luyện ghi nhận change request, impact, evidence gaps và decision status. Đây là fixture do trợ lý tạo; chưa phải evidence cá nhân, và không thay thế Jira sandbox.
- **Jira/Confluence:** site `reputyze-team-vx3aseym.atlassian.net` cho quyền sản phẩm read-write, nhưng truy vấn project `BA` có quyền tạo trả 0; personal space đọc được, tạo page draft riêng tư trả `permission_denied`. Chưa có issue/page học tập. Không ghi vào project tổ chức; dùng CSV/Markdown trong repo tới khi có sandbox và quyền phù hợp.

### Figma Slides recheck — 04-12-2026

- Profile xác thực là Bình Võ Duy, Full seat/admin trong `Bình Võ Duy's team`. Figma MCP cho phép đọc và sửa deck Slides trong lần kiểm tra này.
- Deck [BA Portfolio — Reservation Case Study Template](https://www.figma.com/slides/stRLPCYlJosQrHDzOmNfKd) hiện có đủ nội dung ở cả 6 slide. Slide 4–6 được bổ sung theo storyboard và có speaker notes; ô evidence cá nhân được để trống.
- Đã xem screenshot cả 6 slide. Chỉnh footer và số trang ở slide 1 để tăng tương phản. Slide mới dùng style hiện có trong deck; `search_design_system` không hỗ trợ file Slides.
- Deck vẫn là template do trợ lý chuẩn bị; người học chưa tự hoàn thành artifact và chưa có evidence cá nhân được review.
- **Miro:** không thấy plugin Miro trong kết quả tìm kiếm kết nối; dùng FigJam hoặc draw.io để luyện cùng nhóm kỹ năng.

### Recheck plugin — 04-12-2026

- **Atlassian:** Plugin Management trả `installed: false` (available/enabled in catalog); Jira/Confluence tools không xuất hiện trong phiên Codex hiện tại. Các lần kiểm tra site/quyền ngày 02–03-12 ở trên chỉ là lịch sử, không chứng minh kết nối còn hoạt động hôm nay. Theo hướng học offline đã chọn, chưa import backlog hoặc tạo Jira/Confluence artifact; tiếp tục dùng CSV/Markdown cho tới khi người học yêu cầu kết nối lại và có sandbox/space phù hợp.

### Kiểm tra trạng thái công cụ — 26-12-2026

- **GitHub:** kết nối đọc được repo và Issue #2. Issue còn Open/Under discovery. Bài 66 và liên kết README đã được ghi trên nhánh mặc định và đọc lại để xác minh.
- **Figma:** tài khoản hiện trả về `Cody empire` cùng hai team `Cody empire's team` và `ssb`. Lần mở board FigJam dự án cũ trả access denied. Không tạo board mới trong team khác với lựa chọn trước đây.
- **Jira/Confluence:** namespace công cụ đã xuất hiện, nhưng cả truy vấn tài khoản và tài nguyên đều trả `USER_NOT_LOGGED_IN`. Không có issue/page nào được tạo trong Atlassian.
- **Excel:** app inventory thấy Excel nhưng app chưa chạy; không có Codex document session. Workbook EV-07 được đọc ở chế độ chỉ đọc, không sửa.
- **Postman:** không có Postman connector trong phiên; Postman không xuất hiện trong app inventory. Chưa xác nhận CLI hiện tại trong lần kiểm tra này.
- **Evidence cá nhân:** chưa có artifact tự làm do người học gửi để review; scorecard vẫn `Chưa đánh giá`. Mẫu do trợ lý tạo không được tính là kỹ năng người học.

## Lộ trình lab theo thứ tự phụ thuộc

### Lab A — Process → requirements

Mở As-Is/To-Be, chọn một pain point, cập nhật quy tắc, viết story+AC, truy tới test trong RTM. Bắt đầu trên draw.io và Markdown; đưa vào Jira khi có project học tập được cấp quyền.

### Lab B — Design → API

Dựa trên một story, bổ sung state/exception trong Figma; xác định request/response/error; đọc collection Postman và liên hệ mỗi response với AC. Không gửi dữ liệu khách thật.

### Lab C — Data → metric

Chạy SQL bằng dataset giả lập; kiểm tra duplicate, state transition và timestamp; đối chiếu metric trong Excel với định nghĩa ở bài 16. Ghi lý do số liệu khác nhau.

### Lab D — Change → governance

Mô phỏng CR-01: làm impact map, cập nhật RTM, ghi decision log; giữ nguyên baseline nếu chưa duyệt. Dùng Jira link/change status và Confluence page trong project/space học tập được cấp quyền.

### Lab E — UAT → portfolio

Thực hiện [lab UAT-11, defect triage và sign-off](./42-UAT-Evidence-Defect-Triage-and-Signoff.md): ghi actual response trong Postman, tách API verdict khỏi UI verdict, phân loại defect/change/open decision và lập readiness summary. Nối UAT acceptance sang release readiness ở bài 21 và benefit review ở bài 16; không suy ra outcome từ sign-off. Sau đó tạo walkthrough portfolio 5 phút, ghi rõ mock/test thật ở phạm vi nào.

## Lộ trình học 8 tuần

Gợi ý nhịp học: **3 buổi/tuần, mỗi buổi 45–60 phút**. Buổi 1 học khái niệm và đọc ví dụ; buổi 2 tự thao tác công cụ; buổi 3 giải thích lựa chọn, ghi evidence, nhận review. Điều chỉnh lịch theo thời gian của bạn; không chuyển một tuần thành “đạt” chỉ vì đã đọc tài liệu.

| Tuần | Chủ đề | Tài liệu chính | Bài tự làm / đầu ra checkpoint |
|---|---|---|---|
| 1 | Tư duy BA/hệ thống, SDLC, outcome, stakeholder, lập kế hoạch, root cause | `01`, `02`, `06`, `07`, `08`, `23`, `25`, `32`, `35` | Role-play, problem statement, system boundary, evidence vs assumption, stakeholder/decision map và approach brief có trade-off/gate |
| 2 | Elicitation, process modeling và decision tables | `04`, `09`, `10`, `26`, `27`, `29`, `37`, `38` + BPMN + sitemap/function tree + decision table Excel | Vẽ flow có exception; điều phối workshop BRULE-02; hoàn thành Gap Analysis worksheet và trace một To-Be change tới AC/test |
| 3 | Requirements lifecycle, URD/SRS, backlog và traceability | `03`, `11`, `13`, `22`, `34` + RTM Excel | Tạo URD need → system requirement → story/AC → use case/test; sửa requirement từ feedback và cập nhật trace |
| 4 | Data, API, solution design và prototype | `12`, `13`, `14`, `29` + Figma/draw.io | Cập nhật data/API flow và prototype error state; ghi open questions |
| 5 | Kiểm chứng, NFR và dữ liệu vận hành | `05`, `15`, `21`, `16`, `27` + Postman/SQL/Excel evidence lab | Đọc API response, viết NFR scenario, tính KPI và giải thích test evidence |
| 6 | Strategy, business case, change và risk | `17`, `19`, `22`, `23`, `28`, `45` | Phân tích CR-01, BRULE-02 và lab framework cho CR-SMS; lập decision brief có evidence gap, recommendation, role/authority và impact map |
| 7 | Agile discovery/delivery và phối hợp công cụ | `20`, `23`, `24`, `30` + AI/Jira/Confluence nếu đã kết nối | Story map, cắt MVP, dùng AI draft rồi review traceability; cập nhật owner, dependency, decision |
| 8 | Capstone và portfolio | `16`, `18`, `24`, `43` + toàn bộ artifact đã tự chỉnh | Hoàn thành [capstone BA end-to-end](./43-Capstone-BA-End-to-End-Practice.md), walkthrough 5 phút, RTM sạch, lessons learned, scorecard chỉ chấm khi có evidence |

### Gate để chuyển tuần

- Có artifact tự làm được lưu ở workspace hoặc tool, không chỉ đọc bản mẫu.
- Có thể giải thích source, assumption, decision, trade-off và ai phải xác nhận.
- Trace ít nhất một outcome → requirement → design/data → test/evidence.
- Ghi blocker/open question và bước tiếp theo; không tự đánh dấu Verified nếu chưa chạy/được review.

Nếu một tuần chưa đạt gate, tiếp tục luyện đúng kỹ năng đó; lộ trình không phải kỳ thi tốc độ.
## Scorecard cho người học

Để trống cho đến khi tự thực hành:

| Tool group | Cấp hiện tại 0–3 | Evidence | Reviewer | Lần ôn tiếp |
|---|---:|---|---|---|
| Documentation/traceability | Chưa đánh giá |  |  |  |
| Process modeling | Chưa đánh giá |  |  |  |
| Figma/FigJam | Chưa đánh giá |  |  |  |
| Jira/Confluence | Chưa đánh giá |  |  |  |
| Postman/API | Chưa đánh giá |  |  |  |
| SQL/Excel/analytics | Chưa đánh giá |  |  |  |
| UAT/quality/governance | Chưa đánh giá |  |  |  |
| AI-assisted BA | Chưa đánh giá |  |  |  |
| Portfolio/communication | Chưa đánh giá |  |  |  |

## Bài đầu tiên để bắt đầu ngay

Chọn một requirement trong RTM có `Gap` hoặc `Partial`. Tự mở file tương ứng bằng tool được nêu, chỉnh artifact, cập nhật source/version và viết 3 dòng: **đã làm gì, quyết định nào cần xác nhận, evidence nào chứng minh kết quả**. Sau khi bạn gửi artifact/ảnh hoặc phần bạn đã làm, mình sẽ review như BA lead và cập nhật scorecard dựa trên evidence thực.

### Lộ trình thực hành 3 buổi đầu

| Buổi | Tool và thời lượng gợi ý | Thao tác của người học | Evidence để review |
|---|---|---|---|
| 1 — Stakeholder/evidence discovery (30 phút) | draw.io | Mở một bản copy của `Double-Booking-Incident-Stakeholder-Evidence-Map.drawio`; chọn stakeholder phỏng vấn đầu tiên, thêm câu hỏi và artifact cần xin; để authority `Unknown` nếu chưa có nguồn xác nhận. Chưa vẽ process flow vì incident chưa được phân loại. | File `.drawio` tự sửa + ảnh export + 2 câu giải thích nguồn nào là reported và điều gì còn open |
| 2 — API request (30–45 phút) | Node mock + Postman | Theo [Postman Lab](./15-Postman-Practice-Lab.md); import collection; gọi health, một request hợp lệ, một validation error; đọc status/body và liên kết từng response với AC. Không dùng dữ liệu khách thật. | Request/response đã khử dữ liệu nhạy cảm + ghi build/seed/expected vs actual |
| 3 — Evidence analysis (30–45 phút) | Excel | Mở `outputs/evidence-analysis-lab/Pending-Decision-Evidence-Lab.xlsx`; lọc `PENDING`, tự đếm record và so với summary; tạo một PivotTable theo channel/status và viết một caveat về sample hoặc missing evidence. | Workbook bản copy + pivot + 3 dòng: nguồn, kết quả, giới hạn |

Ba buổi dùng cùng một case study, nhưng mỗi tool trả lời câu hỏi khác nhau: draw.io diễn tả process hypothesis; Postman kiểm tra API mock; Excel kiểm tra fixture. Chưa có artifact/evidence do người học tự tạo thì giữ trạng thái scorecard `Chưa đánh giá`.














