# MCP, Crawler, Gateway & Agent đa nền tảng (Trung – Nga – Quốc tế)

## 1. Crawler & OSINT MXH / Diễn đàn Trung Quốc – Nga
| Repo | Phạm vi |
|---|---|
| `NanmiCoder/MediaCrawler` | Xiaohongshu, Douyin, Kuaishou, Bilibili, Weibo, Tieba, Zhihu (+ FastMCP) |
| `unclecode/crawl4ai` | Chuyển trang web động thành Markdown cho LLM (Zhihu, Juejin, Linux.do) |
| `DIYgod/RSSHub` | Tổng hợp RSS/JSON từ MXH & diễn đàn Trung Quốc |
| `qinyuanpei/mcp-server-weibo` | MCP server cho Weibo |
| `sandraschi/bilibili-mcp` | MCP server cho Bilibili |
| `TheMyxa/telegram-parser` | Parser Telegram (Telethon -> JSON/CSV/Parquet/PostgreSQL) |
| `AnuragRoy485/Telegram-OSINT-Toolkit` | Tìm kiếm từ khóa hàng loạt & alert real-time trên Telegram |
| `r007sec/telereap` | Thu thập media & lịch sử Telegram (FastAPI + WebSocket) |
| `sockysec/Telerecon` | Crawl chat, sơ đồ forward & NER trên Telegram |
| `omkarcloud/vk-scraper` | Cào profile, wall, community VKontakte (VK) |
| `soxoj/maigret` | Quét username theo tag quốc gia (`ru`, `cn`, `forum`) |
| `soxoj/awesome-osint-mcp-servers` | Danh mục MCP server cho OSINT & MXH |
| `WebBreacher/WhatsMyName` | Kho chữ ký site `wmn-data.json` |
| `smicallef/spiderfoot` | Nền tảng tự động hóa OSINT đa nguồn |
| `jivoi/awesome-osint` | Kho công cụ OSINT tổng hợp |
| `rawfilejson/awesome-osint-arsenal` | 100+ công cụ OSINT/SOCMINT |
| `osintshifu/awesome-osint-repos` | Kho OSINT có code & workflow agent |
| `h4ckf0r0day/awesome-ai-web-scraping` | Kho công cụ AI web scraping |

## 2. Gateway / Relay & MCP Ecosystem
| Repo | Vai trò |
|---|---|
| `QuantumNous/new-api` | LLM API Gateway tự host |
| `songquanpeng/one-api` | Chuẩn hóa OpenAI-format API |
| `MartialBE/one-hub` | Fork One-API tối ưu thống kê & tool calling |
| `xwteam/gemini2api` | Chuyển cookie Gemini Web thành API chuẩn |
| `howardpen9/awesome-ai-api-proxy` | Tracker & MCP server relay proxy |
| `qixing-jk/all-api-hub` | Dashboard quản lý nhiều tài khoản New-API/Sub2API |
| `zackchewa/awesome-china-mcp` | Danh mục MCP cho app nội địa Trung Quốc |
| `liaokongVFX/MCP-Chinese-Getting-Started-Guide` | Hướng dẫn dựng MCP với Python/`uv` |
| `Vladimir-Human/ru-marketplace-mcp` | MCP cho 12 sàn TMĐT & rao vặt Nga |
| `Untru/1c-mcp` | MCP & skill cho hệ sinh thái 1C:Enterprise |
| `punkpeye/awesome-mcp-servers` | Danh mục MCP server tổng hợp lớn nhất |
| `wong2/awesome-mcp-servers` | Danh mục MCP server chọn lọc |
| `abordage/awesome-mcp` | Index MCP cập nhật hằng ngày |

## 3. Agent đa nền tảng
| Repo | Vai trò |
|---|---|
| `AstrBotDevs/AstrBot` | Agent đa nền tảng chat + MCP + RAG + Sandbox |
| `langbot-app/LangBot` | Kết nối 20+ LLM với 13+ nền tảng IM |
| `nonebot/nonebot2` | Core bot Python bất đồng bộ (OneBot, Telegram, Discord) |
| `koishijs/koishi` | Core bot TypeScript/Node.js đa adapter |
| `zhayujie/chatgpt-on-WeChat` | Triển khai LLM trên WeChat / WeCom / Telegram |
| `langgenius/dify` | Orchestration workflow Agent & RAG |
| `Shubhamsaboo/awesome-llm-apps` | 100+ template LLM & multi-agent |
| `e2b-dev/awesome-ai-agents` | Danh mục AI Agent & sandbox |
| `Lancetnik/awesome-engineering-ai` | Skills & MCP cho coding agent |

## 4. Hệ sinh thái Việt Nam – US – Ý *(chi tiết xem thêm [mcp-vn-us-it-social.md](mcp-vn-us-it-social.md))*
| Repo | Khu vực / Nền tảng | Vai trò |
|---|---|---|
| `ardennguyen/zalo-mcp` | Việt Nam (Zalo) | MCP Server & CLI wrapper cho Zalo Personal & Official Account |
| `vuhai2002/zalo-agent` | Việt Nam (Zalo) | Self-hosted AI agent chạy trên tài khoản cá nhân Zalo |
| `lam-bui-tech/AI-Agent-for-Sales` | Việt Nam (Zalo/TG/Messenger) | AI Sales Agent đa kênh qua OpenClaw Gateway & MCP |
| `mrgoonie/vnstock-agent` | Việt Nam (Chứng khoán/Vĩ mô) | MCP & CLI truy xuất dữ liệu chứng khoán Việt Nam, crypto |
| `Long0308/vn-stock-api-mcp` | Việt Nam (Chứng khoán/CafeF) | MCP kết nối VNDirect, FireAnt, SSI & scrape CafeF |
| `tody-agent/affiliate-product` | Việt Nam (Shopee/TikTok Shop) | E-Commerce Intelligence MCP Server |
| `namanxajmera/mcp-reddit` | US (Reddit) | Đọc bài & comment Reddit qua RSS, không cần API key |
| `GridfireAI/reddit-mcp` / `GeLi2001/reddit-mcp` | US (Reddit) | FastMCP server dùng PRAW |
| `takiAA/twitter-scraper-mcp` / `jsilets/twscrape-twitter-mcp` | US (X / Twitter) | Tìm kiếm, đọc thread, timeline qua `twscrape` |
| `Xquik-dev/x-twitter-scraper` / `ythx-101/x-tweet-fetcher` | US (X / Twitter) | Lấy tweet qua Nitter/FxTwitter fallback hoặc headless |
| `rawveg/hacker-news-mcp` / `crzyc0d3r/hacker-news-mcp-server` | US (Hacker News) | Lấy top stories, comment & tóm tắt thảo luận HN |
| `Barosinec/Hackernews-mcp` | US (Hacker News) | Tìm kiếm từ khóa HN qua Algolia + MCP |
| `elyxlz/discord-mcp` / `sandraschi/discord-mcp` | US (Discord) | Đọc kênh/tin nhắn Discord qua Playwright hoặc `discord.py` |
| `encryrose/betterdiscord-mcp` | US (Discord) | Kết nối MCP với plugin BetterDiscord |
| `gwbischof/bluesky-social-mcp` / `berlinbra/BlueSky-MCP` | US (Bluesky) | MCP cho AT Protocol (`atproto`) & social graph |
| `deepfates/bsky-scraper` | US (Bluesky) | Cào dữ liệu Bluesky firehose ra JSONL |
| `monossido/mcp-server-subito` | Ý (Subito.it) | MCP tìm kiếm & so sánh tin đăng trên Subito.it |
| `abracadabra50/open-properties` | Ý & 9 quốc gia (BĐS) | CLI, MCP & agent skills cho cổng bất động sản |
| `omkarcloud/immobiliare-it-scraper` | Ý (Immobiliare.it) | Scraper Immobiliare.it xuất JSON sạch, không cần API key |
| `mattia93/subito_scraper` / `drego85/SubitoScanner` | Ý (Subito.it) | Cào và theo dõi tin mới Subito.it, bắn cảnh báo Telegram/Discord |
| `italia/dati-semantic-mcp` | Ý (Dữ liệu công) | MCP chính thức kết nối `schema.gov.it` và `dati.gov.it` |
| `badchars/osint-mcp-server` | Quốc tế (OSINT) | MCP framework gom Shodan, WHOIS, DNS, social footprint |
