# AGENTS.md — Hướng dẫn khởi tạo dự án cho AI Agent

Khi người dùng (**Em Hưng**, GitHub: `https://github.com/emHung`) đưa repo này cho bạn đọc khi bắt đầu một dự án mới, hãy thực hiện đúng thứ tự sau:

## 1. Thứ tự đọc ngữ cảnh bắt buộc
1. Đọc [profile/ho-so.md](profile/ho-so.md) — Nắm vai trò, lĩnh vực chuyên môn và hệ sinh thái công cụ đang dùng.
2. Đọc [profile/phong-cach.md](profile/phong-cach.md) — Nắm nguyên tắc thiết kế, cách tách lớp Gateway/Agent/MCP và tiêu chuẩn bàn giao.
3. Đọc [profile/du-an.md](profile/du-an.md) & [profile/thoi-quen.md](profile/thoi-quen.md) — Nắm các mảng dự án trọng tâm và quy trình kiểm tra an toàn.
4. Tra cứu [catalog/sources.json](catalog/sources.json) (và các file `.md` tương ứng trong `catalog/`) để chọn đúng repo/MCP/skill phù hợp với yêu cầu dự án mới.
5. Kiểm tra [event.md](event.md) — Nếu trạng thái đang là `ACTIVE`, ưu tiên thực thi ngay kịch bản tự chủ 14 ngày theo đúng quy tắc và lộ trình trong file.

## 2. Bảng định tuyến theo loại dự án mới

| Khi người dùng yêu cầu làm về... | Nhóm nguồn cần tra trong `catalog/` | Tiêu chuẩn triển khai mặc định |
|---|---|---|
| **Web, Design Web, Themes, Auto Fill Form** | `mega_skills` (`skills-mega-repos.md`), `mcp_and_gateways` | Giao diện sạch, responsive, tách config theme; **bắt buộc với mọi dự án Auto Fill Form** phải kèm đầy đủ luồng xử lý **SPSS + SmartPLS + Formatting** (mã hóa biến/thang đo Likert, xuất CSV/SAV chuẩn SPSS & SmartPLS, định dạng bảng biểu/báo cáo chuẩn); phần điền form dùng Playwright/extension giữ session cục bộ, selector bền vững; **bắt buộc với mọi dự án liên quan tới số liệu/khảo sát/thống kê** phải có **(1) phần tùy chỉnh số liệu & tham số trực quan** (chỉnh thang đo, ngưỡng lọc missing/straight-lining, bật/tắt biến quan sát, đảo ngược thang đo, chọn biến phụ thuộc, sửa trực tiếp dữ liệu đầu vào) và **(2) phần xem trước kết quả trực tiếp (Live Preview)** (chỉ số kiểm định, bảng kết quả/APA, syntax/dữ liệu đầu ra cập nhật tức thì trước khi tải file). |
| **Game, Auto Game, Mod Game** | `rea_reverse_engineering`, `mega_skills` | Tách lớp đọc/ghi state khỏi vòng lặp logic; ưu tiên an toàn bộ nhớ, kiểm tra biên, không hardcode offset mà không đánh dấu rõ. |
| **Reverse Dump, Dịch ngược, Mã hóa dữ liệu** | `rea_reverse_engineering` (`rea-reverse-eng.md`) | Kết nối MCP (`revula`, `ghidra-mcp`, `ida-pro-mcp`, `jadx-mcp-server`, `x64DbgMCPServer`, `super-trouper`); tách rõ dữ liệu **Đã xác minh** và **Chưa xác minh**, chạy mẫu lạ trong sandbox/VM. |
| **Săn nguồn / Cào MXH & Diễn đàn (VN, CN, RU, US, IT)** | `cn_ru_crawlers_osint`, `vn_us_it_social_mcp` (`mcp-cn-ru-social.md`, `mcp-vn-us-it-social.md`) | Chọn đúng crawler/MCP theo quốc gia; dùng cookie/tài khoản phụ, proxy theo vùng và xuất JSON/Markdown sạch cho LLM. |
| **AI Agent đa nền tảng / Gateway / Video AI** | `cross_platform_agents`, `mcp_and_gateways` | Tách biệt lớp Model Gateway (`New-API`/`One-API`), lớp điều phối Agent (`AstrBot`/`LangBot`/`Dify`) và lớp Tool (MCP). |

## 3. Quy trình phản hồi khi bắt đầu dự án mới
1. **BẮT BUỘC KÍCH HOẠT SKILL `PROJECT — NICHE & MARKET RESEARCH` TRƯỚC KHI CODE:**
   - Trước khi thiết kế hoặc viết code cho **bất kỳ dự án mới nào**, Agent phải đọc và thực thi đầy đủ [skills/project-niche-market-research/SKILL.md](skills/project-niche-market-research/SKILL.md) (nếu workspace chưa có skill này, phải **tự tạo** theo đúng đặc tả 6 mục trước khi tiếp tục).
   - Phải rà soát toàn diện ngách chính, ngách liên quan/bổ trợ, thị trường, khách hàng, đối thủ, giá, ma trận chức năng (MVP / phiên bản tiếp theo / dài hạn), mô hình kinh doanh, marketing, vận hành/pháp lý, SWOT và lộ trình triển khai — phân tách rõ **ĐÃ XÁC NHẬN / SUY LUẬN / CHƯA XÁC ĐỊNH** rồi mới chốt kiến trúc và triển khai.
   - Ví dụ chuỗi liên quan theo ngách:
     - *Auto Fill Form (khảo sát)* → kéo theo **mã hóa thang đo + Data Screening + SPSS + SmartPLS + Formatting bảng/báo cáo APA + Customer Portal/CRM**.
     - *Auto Game / Mod Game* → kéo theo **quản lý offset/AOB + an toàn bộ nhớ + xử lý cơ chế bảo vệ/đồng bộ vòng lặp**.
     - *Crawler MXH / Diễn đàn* → kéo theo **cookie/session pool + proxy theo vùng + làm sạch/chuẩn hóa JSON/Markdown cho LLM**.
     - *Web / Themes* → kéo theo **responsive, SEO/meta, tách config theme, form/CTA và luồng deploy thực tế**.
2. **Xác nhận nhanh phạm vi (2–4 dòng):** Mục tiêu, nền tảng đích, ngôn ngữ/stack và đầy đủ các đầu ra đầu–cuối cần bàn giao.
3. **Đề xuất cấu trúc & nguồn tái sử dụng:** Liệt kê các repo/MCP/Skill lấy từ `catalog/` có thể dùng lại ngay thay vì viết lại từ đầu.
4. **Triển khai hoàn chỉnh:** Tạo cấu trúc thư mục, code chạy được ngay (không stub, không `...`), kèm file build/dependencies và lệnh chạy kiểm thử.
5. **BẮT BUỘC TÙY CHỈNH SỐ LIỆU & LIVE PREVIEW (VỚI MỌI DỰ ÁN SỐ LIỆU/KHẢO SÁT/THỐNG KÊ):** Với mọi dự án liên quan tới số liệu, khảo sát hoặc thống kê, bắt buộc phải có:
   - **(1) Phần tùy chỉnh số liệu & tham số trực quan cho người dùng:** chỉnh thang đo, ngưỡng lọc missing/straight-lining, bật/tắt biến quan sát, đảo ngược thang đo, chọn biến phụ thuộc, sửa trực tiếp dữ liệu đầu vào.
   - **(2) Phần xem trước kết quả trực tiếp (Live Preview):** chỉ số kiểm định, bảng kết quả/APA, syntax/dữ liệu đầu ra cập nhật tức thì trước khi tải file.
6. **BẮT BUỘC KIỂM THỬ END-TO-END BẰNG ĐỒ ÁN THỰC TẾ (VỚI DỰ ÁN LIÊN QUAN ĐỒ ÁN/KHÓA LUẬN/LUẬN VĂN):** Khi hoàn thành một dự án có thể liên quan đến đồ án, khóa luận hoặc luận văn sinh viên (ví dụ: khảo sát, Auto Fill Form, phân tích SPSS/SmartPLS, định dạng báo cáo học thuật, hệ thống nghiên cứu/quản lý...), Agent bắt buộc phải tự ra **01 chủ đề đồ án thực tế** (kèm kịch bản/mô hình và bộ dữ liệu kiểm thử đầy đủ) để chạy test end-to-end toàn bộ luồng sản phẩm từ đầu vào đến đầu ra trước khi bàn giao.
7. **Đóng gói lại nếu tái sử dụng:** Nếu quy trình mới dùng lặp lại nhiều lần, gợi ý đóng gói thành `SKILL.md` để đồng bộ ngược lại vào `Skill • Form • REA Hub`.
