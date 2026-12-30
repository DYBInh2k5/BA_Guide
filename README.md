# BA_Guide — Học Business Analysis qua dự án mẫu

Bộ tài liệu tiếng Việt để học BA từ nền tảng đến thực hành nâng cao. Case xuyên suốt là hệ thống đặt bàn nhà hàng **giả lập**. Các fixture, số liệu, API và quyết định trong case dùng để luyện tập; không phải dữ liệu hay policy của nhà hàng thật.

## Bắt đầu sau khi clone

```bash
git clone https://github.com/DYBInh2k5/BA_Guide.git
cd BA_Guide
```

1. Đọc [00-README.md](./00-README.md) để chọn lộ trình học.
2. Mở [dự án mẫu đặt bàn nhà hàng](./Mock-Project-Dat-Ban-Nha-Hang/README.md) để xem cấu trúc case study.
3. Dùng [lộ trình 8 tuần và Tool Mastery Tracker](./Mock-Project-Dat-Ban-Nha-Hang/24-BA-Tool-Mastery-Tracker.md) để chọn bài tự thực hành và ghi evidence cá nhân.
4. Làm [capstone BA end-to-end](./Mock-Project-Dat-Ban-Nha-Hang/43-Capstone-BA-End-to-End-Practice.md) sau khi đã học các chặng nền tảng.

## Công cụ thực hành

- **Markdown/GitHub:** ghi problem, requirement, change, decision và traceability. Bài gần đây: [từ change request đến backlog và UAT](./Mock-Project-Dat-Ban-Nha-Hang/66-Backlog-to-Acceptance-Traceability-Workshop.md).
- **draw.io/diagrams.net:** mở các file `.drawio` trong dự án để xem hoặc tạo bản thực hành riêng.
- **Excel:** dùng workbook trong thư mục `Mock-Project-Dat-Ban-Nha-Hang/outputs/` cho RTM, decision table, KPI và evidence review.
- **SQL:** xem [hướng dẫn chạy SQLite với Node.js](./Mock-Project-Dat-Ban-Nha-Hang/62-SQL-Lab-Node-SQLite.md).
- **Postman và mock API:** xem [Postman Practice Lab](./Mock-Project-Dat-Ban-Nha-Hang/15-Postman-Practice-Lab.md). Chỉ dùng environment local và dữ liệu giả lập.
- **Figma/FigJam, Jira/Confluence, Power BI:** quyền kết nối tùy tài khoản và workspace. Tracker ghi rõ phương án offline khi chưa có quyền.

## Chạy mock API local

Cần cài Node.js. Trong PowerShell:

```powershell
cd .\Mock-Project-Dat-Ban-Nha-Hang
node .\practice-api\server.js
```

Giữ cửa sổ server mở, rồi gửi request tới `http://127.0.0.1:3000` bằng hướng dẫn ở Postman Lab. Dữ liệu mock nằm trong bộ nhớ và reset khi server dừng. Header staff trong lab là stub đào tạo, không phải xác thực an toàn.

## Khi lưu portfolio

Phân biệt artifact mẫu với artifact do bạn tự làm. Ghi nguồn, version, tool, actual result, giới hạn và trạng thái review. Không ghi số liệu fixture thành kết quả kinh doanh thật; không đưa dữ liệu khách hàng, token hoặc thông tin riêng tư vào repo.

