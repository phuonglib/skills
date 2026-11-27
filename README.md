# Skills

Các skill cho tác tử AI (Claude Code, Codex, Antigravity), theo chuẩn mở Agent Skills: mỗi skill là một thư mục có tệp `SKILL.md`.

| Skill | Mô tả |
|---|---|
| [business-analytics](business-analytics/) | Phân tích kinh doanh trọn vòng SOAR (câu hỏi → dữ liệu → phân tích → báo cáo), theo giáo trình *Phân tích kinh doanh — Từ dữ liệu đến quyết định*. Kèm dashboard, kể chuyện dữ liệu, kiểm tra trung thực và demo trên dự án Sáu Phố. |

## Cài đặt

Tải repo về, rồi chạy bộ cài của skill (Windows PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -File .\business-analytics\install.ps1
```

Lệnh này cài skill cho cả Claude Code, Codex và Antigravity. Cách cài cho từng công cụ hoặc cho một dự án riêng có trong [business-analytics/README.md](business-analytics/README.md).
