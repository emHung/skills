# MCP, Crawler & Agent đa nền tảng (Việt Nam – US – Ý)

## 1. Hệ sinh thái Việt Nam (Zalo, Chứng khoán, TMĐT)
| Repo | Phạm vi |
|---|---|
| `ardennguyen/zalo-mcp` | MCP Server & CLI wrapper cho Zalo Personal và Official Account |
| `vuhai2002/zalo-agent` | Self-hosted AI agent chạy trên tài khoản cá nhân Zalo (TypeScript + SQLite + external MCP) |
| `lam-bui-tech/AI-Agent-for-Sales` | AI Sales Agent đa kênh (Zalo, Telegram, Messenger) qua OpenClaw Gateway & MCP |
| `mrgoonie/vnstock-agent` | MCP & CLI truy xuất dữ liệu chứng khoán Việt Nam, tài chính, vĩ mô, crypto |
| `Long0308/vn-stock-api-mcp` | MCP kết nối dữ liệu VNDirect, FireAnt, SSI & scrape tin tức CafeF (Firecrawl) |
| `tody-agent/affiliate-product` | E-Commerce Intelligence MCP Server phân tích Shopee, TikTok Shop |

## 2. Hệ sinh thái US / Quốc tế (Reddit, X/Twitter, Hacker News, Discord, Bluesky)
| Repo | Nền tảng | Điểm nổi bật |
|---|---|---|
| `namanxajmera/mcp-reddit` | Reddit | Đọc bài viết & comment qua RSS công khai, không cần API key |
| `GridfireAI/reddit-mcp` / `GeLi2001/reddit-mcp` | Reddit | FastMCP server dùng PRAW |
| `takiAA/twitter-scraper-mcp` | X / Twitter | Dùng `twscrape` tìm kiếm, đọc timeline, profile không cần API trả phí |
| `jsilets/twscrape-twitter-mcp` | X / Twitter | Đọc thread, reply, quote và search metrics qua `twscrape` |
| `Xquik-dev/x-twitter-scraper` / `ythx-101/x-tweet-fetcher` | X / Twitter | Lấy tweet qua Nitter/FxTwitter fallback hoặc headless |
| `rawveg/hacker-news-mcp` | Hacker News | Lấy top stories, comment, user profile qua Firebase HN API |
| `crzyc0d3r/hacker-news-mcp-server` | Hacker News | FastMCP bất đồng bộ đọc & tóm tắt thảo luận trang nhất |
| `Barosinec/Hackernews-mcp` | Hacker News | Tìm kiếm từ khóa qua Algolia + MCP |
| `elyxlz/discord-mcp` | Discord | Dùng Playwright đọc kênh/tin nhắn bằng phiên đăng nhập user |
| `sandraschi/discord-mcp` | Discord | FastMCP với `discord.py` cho RAG & quản lý server |
| `encryrose/betterdiscord-mcp` | Discord | Kết nối MCP với plugin BetterDiscord đọc dữ liệu phía client |
| `gwbischof/bluesky-social-mcp` | Bluesky | MCP cho AT Protocol (`atproto`) |
| `deepfates/bsky-scraper` | Bluesky | Cào dữ liệu Bluesky firehose ra JSONL |
| `berlinbra/BlueSky-MCP` | Bluesky | Lấy profile & social graph qua `httpx` |

## 3. Hệ sinh thái Ý (Italy: Subito, Immobiliare, Dữ liệu công & OSINT)
| Repo | Phạm vi |
|---|---|
| `monossido/mcp-server-subito` | MCP server tìm kiếm & so sánh tin đăng trên Subito.it (Node.js/NPX) |
| `abracadabra50/open-properties` | CLI, MCP & agent skills cho cổng BĐS 9 quốc gia (bao gồm Ý) |
| `omkarcloud/immobiliare-it-scraper` | Scraper Immobiliare.it xuất JSON sạch, không cần API key |
| `mattia93/subito_scraper` | Script Python cào kết quả tìm kiếm Subito.it |
| `drego85/SubitoScanner` | Theo dõi tin mới trên Subito.it và bắn cảnh báo Telegram/Discord |
| `italia/dati-semantic-mcp` | MCP chính thức kết nối danh mục dữ liệu mở của Ý (`schema.gov.it`, `dati.gov.it`) |
| `badchars/osint-mcp-server` | MCP framework gom các công cụ OSINT (Shodan, WHOIS, DNS, social footprint) |
