<div align="center">
  <img src="./images/9router.png" alt="9Router Dashboard" width="800"/>
  
  # 9Router - Bộ Định Tuyến AI Miễn Phí
  
  **Không bao giờ ngừng code. Tự động chuyển đổi giữa các mô hình AI MIỄN PHÍ & giá rẻ với khả năng dự phòng thông minh.**
  
  **Nhà cung cấp AI miễn phí cho OpenClaw.**
  
  <p align="center">
    <img src="./public/providers/openclaw.png" alt="OpenClaw" width="80"/>
  </p>
  
  [![npm](https://img.shields.io/npm/v/9router.svg)](https://www.npmjs.com/package/9router)
  [![Downloads](https://img.shields.io/npm/dm/9router.svg)](https://www.npmjs.com/package/9router)
  [![License](https://img.shields.io/npm/l/9router.svg)](https://github.com/decolua/9router/blob/main/LICENSE)
  
  [🚀 Bắt Đầu Nhanh](#-bắt-đầu-nhanh) • [💡 Tính Năng](#-tính-năng-chính) • [📖 Cài Đặt](#-hướng-dẫn-cài-đặt) • [🌐 Website](https://9router.com)
  
  [English](README.md) | **Tiếng Việt**
</div>

---

## 🤔 Tại Sao Nên Dùng 9Router?

**Ngừng lãng phí tiền và gặp giới hạn:**

- ❌ Hạn ngạch gói đăng ký hết hạn mà chưa dùng hết mỗi tháng
- ❌ Giới hạn tốc độ làm gián đoạn khi đang code
- ❌ API đắt đỏ ($20-50/tháng mỗi nhà cung cấp)
- ❌ Phải chuyển đổi thủ công giữa các nhà cung cấp

**9Router giải quyết vấn đề này:**

- ✅ **Tối đa hóa gói đăng ký** - Theo dõi hạn ngạch, sử dụng hết trước khi reset
- ✅ **Tự động dự phòng** - Đăng ký → Giá rẻ → Miễn phí, không downtime
- ✅ **Đa tài khoản** - Round-robin giữa các tài khoản mỗi nhà cung cấp
- ✅ **Đa năng** - Hoạt động với Claude Code, Codex, Gemini CLI, Cursor, Cline, mọi công cụ CLI

---

## 🔄 Cách Hoạt Động

```
┌─────────────┐
│  Công cụ    │  (Claude Code, Codex, Gemini CLI, OpenClaw, Cursor, Cline...)
│  CLI của    │
│  bạn        │
└──────┬──────┘
       │ http://localhost:20128/v1
       ↓
┌─────────────────────────────────────────┐
│       9Router (Bộ định tuyến thông minh)│
│  • Chuyển đổi định dạng (OpenAI ↔ Claude)│
│  • Theo dõi hạn ngạch                   │
│  • Tự động làm mới token                │
└──────┬──────────────────────────────────┘
       │
       ├─→ [Tầng 1: GÓI ĐĂNG KÝ] Claude Code, Codex, Gemini CLI
       │   ↓ hết hạn ngạch
       ├─→ [Tầng 2: GIÁ RẺ] GLM ($0.6/1M), MiniMax ($0.2/1M)
       │   ↓ hết ngân sách
       └─→ [Tầng 3: MIỄN PHÍ] iFlow, Qwen, Kiro (không giới hạn)

Kết quả: Không bao giờ ngừng code, chi phí tối thiểu
```

---

## ⚡ Bắt Đầu Nhanh

**1. Cài đặt toàn cục:**

```bash
npm install -g 9router
9router
```

🎉 Dashboard mở tại `http://localhost:20128`

**2. Kết nối nhà cung cấp MIỄN PHÍ (không cần đăng ký):**

Dashboard → Providers → Kết nối **Claude Code** hoặc **Antigravity** → Đăng nhập OAuth → Xong!

**3. Sử dụng trong công cụ CLI:**

```
Cài đặt Claude Code/Codex/Gemini CLI/OpenClaw/Cursor/Cline:
  Endpoint: http://localhost:20128/v1
  API Key: [sao chép từ dashboard]
  Model: if/kimi-k2-thinking
```

**Vậy là xong!** Bắt đầu code với các mô hình AI MIỄN PHÍ.

**Cách khác: chạy từ mã nguồn (repository này):**

Repository này là gói riêng tư (`9router-app`), nên chạy từ mã nguồn/Docker là cách phát triển local được mong đợi.

```bash
cp .env.example .env
npm install
PORT=20128 NEXT_PUBLIC_BASE_URL=http://localhost:20128 npm run dev
```

Chế độ production:

```bash
npm run build
PORT=20128 HOSTNAME=0.0.0.0 NEXT_PUBLIC_BASE_URL=http://localhost:20128 npm run start
```

URL mặc định:
- Dashboard: `http://localhost:20128/dashboard`
- API tương thích OpenAI: `http://localhost:20128/v1`

---

## 💡 Tính Năng Chính

| Tính năng | Chức năng | Tại sao quan trọng |
|-----------|-----------|-------------------|
| 🎯 **Dự phòng 3 tầng thông minh** | Tự động định tuyến: Đăng ký → Giá rẻ → Miễn phí | Không bao giờ ngừng code, không downtime |
| 📊 **Theo dõi hạn ngạch real-time** | Đếm token trực tiếp + đếm ngược reset | Tối đa hóa giá trị đăng ký |
| 🔄 **Chuyển đổi định dạng** | OpenAI ↔ Claude ↔ Gemini liền mạch | Hoạt động với mọi công cụ CLI |
| 👥 **Hỗ trợ đa tài khoản** | Nhiều tài khoản mỗi nhà cung cấp | Cân bằng tải + dự phòng |
| 🔄 **Tự động làm mới token** | Token OAuth tự động làm mới | Không cần đăng nhập lại thủ công |
| 🎨 **Combo tùy chỉnh** | Tạo combo mô hình không giới hạn | Điều chỉnh dự phòng theo nhu cầu |
| 📝 **Ghi log request** | Chế độ debug với log request/response đầy đủ | Dễ dàng khắc phục sự cố |
| 💾 **Đồng bộ Cloud** | Đồng bộ cấu hình qua các thiết bị | Cùng cấu hình ở mọi nơi |
| 📊 **Phân tích sử dụng** | Theo dõi token, chi phí, xu hướng theo thời gian | Tối ưu chi tiêu |
| 🌐 **Deploy mọi nơi** | Localhost, VPS, Docker, Cloudflare Workers | Tùy chọn triển khai linh hoạt |

---

## 💰 Giá Cả Tóm Tắt

| Tầng | Nhà cung cấp | Chi phí | Reset hạn ngạch | Phù hợp với |
|------|--------------|---------|-----------------|-------------|
| **💳 GÓI ĐĂNG KÝ** | Claude Code (Pro) | $20/tháng | 5 giờ + hàng tuần | Đã đăng ký |
| | Codex (Plus/Pro) | $20-200/tháng | 5 giờ + hàng tuần | Người dùng OpenAI |
| | Gemini CLI | **MIỄN PHÍ** | 180K/tháng + 1K/ngày | Mọi người! |
| | GitHub Copilot | $10-19/tháng | Hàng tháng | Người dùng GitHub |
| **💰 GIÁ RẺ** | GLM-4.7 | $0.6/1M | Hàng ngày 10 giờ sáng | Dự phòng ngân sách |
| | MiniMax M2.1 | $0.2/1M | Rolling 5 giờ | Tùy chọn rẻ nhất |
| | Kimi K2 | $9/tháng cố định | 10M token/tháng | Chi phí dự đoán được |
| **🆓 MIỄN PHÍ** | iFlow | $0 | Không giới hạn | 8 mô hình miễn phí |
| | Qwen | $0 | Không giới hạn | 3 mô hình miễn phí |
| | Kiro | $0 | Không giới hạn | Claude miễn phí |

**💡 Mẹo:** Bắt đầu với combo Gemini CLI (180K miễn phí/tháng) + iFlow (miễn phí không giới hạn) = Chi phí $0!

---

## 🎯 Các Trường Hợp Sử Dụng

### Trường hợp 1: "Tôi có gói đăng ký Claude Pro"

**Vấn đề:** Hạn ngạch hết hạn chưa dùng hết, giới hạn tốc độ khi code nhiều

**Giải pháp:**
```
Combo: "maximize-claude"
  1. cc/claude-opus-4-6        (sử dụng đăng ký đầy đủ)
  2. glm/glm-4.7               (dự phòng giá rẻ khi hết hạn ngạch)
  3. if/kimi-k2-thinking       (dự phòng khẩn cấp miễn phí)

Chi phí hàng tháng: $20 (đăng ký) + ~$5 (dự phòng) = $25 tổng
so với $20 + gặp giới hạn = bực bội
```

### Trường hợp 2: "Tôi muốn chi phí bằng 0"

**Vấn đề:** Không đủ tiền đăng ký, cần AI coding đáng tin cậy

**Giải pháp:**
```
Combo: "free-forever"
  1. gc/gemini-3-flash         (180K miễn phí/tháng)
  2. if/kimi-k2-thinking       (miễn phí không giới hạn)
  3. qw/qwen3-coder-plus       (miễn phí không giới hạn)

Chi phí hàng tháng: $0
Chất lượng: Mô hình production-ready
```

### Trường hợp 3: "Tôi cần code 24/7, không gián đoạn"

**Vấn đề:** Deadline, không thể chịu được downtime

**Giải pháp:**
```
Combo: "always-on"
  1. cc/claude-opus-4-6        (chất lượng tốt nhất)
  2. cx/gpt-5.2-codex          (đăng ký thứ hai)
  3. glm/glm-4.7               (giá rẻ, reset hàng ngày)
  4. minimax/MiniMax-M2.1      (rẻ nhất, reset 5 giờ)
  5. if/kimi-k2-thinking       (miễn phí không giới hạn)

Kết quả: 5 tầng dự phòng = không downtime
Chi phí hàng tháng: $20-200 (đăng ký) + $10-20 (dự phòng)
```

### Trường hợp 4: "Tôi muốn AI MIỄN PHÍ trong OpenClaw"

**Vấn đề:** Cần AI assistant trong ứng dụng nhắn tin (WhatsApp, Telegram, Slack...), hoàn toàn miễn phí

**Giải pháp:**
```
Combo: "openclaw-free"
  1. if/glm-4.7                (miễn phí không giới hạn)
  2. if/minimax-m2.1           (miễn phí không giới hạn)
  3. if/kimi-k2-thinking       (miễn phí không giới hạn)

Chi phí hàng tháng: $0
Truy cập qua: WhatsApp, Telegram, Slack, Discord, iMessage, Signal...
```

---

## 📖 Hướng Dẫn Cài Đặt

### 🔐 Nhà Cung Cấp Gói Đăng Ký (Tối Đa Hóa Giá Trị)

#### Claude Code (Pro/Max)

```bash
Dashboard → Providers → Kết nối Claude Code
→ Đăng nhập OAuth → Tự động làm mới token
→ Theo dõi hạn ngạch 5 giờ + hàng tuần

Mô hình:
  cc/claude-opus-4-6
  cc/claude-sonnet-4-5-20250929
  cc/claude-haiku-4-5-20251001
```

**Mẹo:** Dùng Opus cho tác vụ phức tạp, Sonnet cho tốc độ. 9Router theo dõi hạn ngạch mỗi mô hình!

#### Gemini CLI (MIỄN PHÍ 180K/tháng!)

```bash
Dashboard → Providers → Kết nối Gemini CLI
→ Google OAuth
→ 180K completions/tháng + 1K/ngày

Mô hình:
  gc/gemini-3-flash-preview
  gc/gemini-2.5-pro
```

**Giá trị tốt nhất:** Hạn ngạch miễn phí khổng lồ! Dùng cái này trước các tầng trả phí.

### 💰 Nhà Cung Cấp Giá Rẻ (Dự Phòng)

#### GLM-4.7 (Reset hàng ngày, $0.6/1M)

1. Đăng ký: [Zhipu AI](https://open.bigmodel.cn/)
2. Lấy API key từ Coding Plan
3. Dashboard → Thêm API Key:
   - Provider: `glm`
   - API Key: `your-key`

**Sử dụng:** `glm/glm-4.7`

**Mẹo:** Coding Plan cung cấp 3× hạn ngạch với 1/7 chi phí! Reset hàng ngày 10:00 AM.

### 🆓 Nhà Cung Cấp MIỄN PHÍ (Dự Phòng Khẩn Cấp)

#### iFlow (8 mô hình MIỄN PHÍ)

```bash
Dashboard → Kết nối iFlow
→ Đăng nhập OAuth iFlow
→ Sử dụng không giới hạn

Mô hình:
  if/kimi-k2-thinking
  if/qwen3-coder-plus
  if/glm-4.7
  if/minimax-m2
  if/deepseek-r1
```

### 🎨 Tạo Combo

#### Ví dụ 1: Tối Đa Hóa Đăng Ký → Dự Phòng Giá Rẻ

```
Dashboard → Combos → Tạo mới

Tên: premium-coding
Mô hình:
  1. cc/claude-opus-4-6 (Đăng ký chính)
  2. glm/glm-4.7 (Dự phòng giá rẻ, $0.6/1M)
  3. minimax/MiniMax-M2.1 (Dự phòng rẻ nhất, $0.20/1M)

Sử dụng trong CLI: premium-coding

Ví dụ chi phí hàng tháng (100M token):
  80M qua Claude (đăng ký): $0 thêm
  15M qua GLM: $9
  5M qua MiniMax: $1
  Tổng: $10 + gói đăng ký của bạn
```

#### Ví dụ 2: Chỉ Miễn Phí (Chi Phí Bằng 0)

```
Tên: free-combo
Mô hình:
  1. gc/gemini-3-flash-preview (180K miễn phí/tháng)
  2. if/kimi-k2-thinking (không giới hạn)
  3. qw/qwen3-coder-plus (không giới hạn)

Chi phí: $0 mãi mãi!
```

---

## 🔧 Tích Hợp CLI

### Cursor IDE

```
Settings → Models → Advanced:
  OpenAI API Base URL: http://localhost:20128/v1
  OpenAI API Key: [từ 9router dashboard]
  Model: cc/claude-opus-4-6
```

Hoặc dùng combo: `premium-coding`

### OpenClaw

**Tùy chọn 1 — Dashboard (khuyên dùng):**

```
Dashboard → CLI Tools → OpenClaw → Chọn Model → Apply
```

**Tùy chọn 2 — Thủ công:** Chỉnh sửa `~/.openclaw/openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "9router/if/glm-4.7"
      }
    }
  },
  "models": {
    "providers": {
      "9router": {
        "baseUrl": "http://127.0.0.1:20128/v1",
        "apiKey": "sk_9router",
        "api": "openai-completions",
        "models": [
          {
            "id": "if/glm-4.7",
            "name": "glm-4.7"
          }
        ]
      }
    }
  }
}
```

> **Lưu ý:** OpenClaw chỉ hoạt động với 9Router local. Dùng `127.0.0.1` thay vì `localhost` để tránh vấn đề phân giải IPv6.

---

## 🚀 Triển Khai

### Triển Khai VPS

```bash
# Clone và cài đặt
git clone https://github.com/decolua/9router.git
cd 9router
npm install
npm run build

# Cấu hình
export JWT_SECRET="your-secure-secret-change-this"
export INITIAL_PASSWORD="your-password"
export DATA_DIR="/var/lib/9router"
export PORT="20128"
export HOSTNAME="0.0.0.0"
export NODE_ENV="production"
export NEXT_PUBLIC_BASE_URL="http://localhost:20128"
export NEXT_PUBLIC_CLOUD_URL="https://9router.com"
export API_KEY_SECRET="endpoint-proxy-api-key-secret"
export MACHINE_ID_SALT="endpoint-proxy-salt"

# Khởi động
npm run start

# Hoặc dùng PM2
npm install -g pm2
pm2 start npm --name 9router -- start
pm2 save
pm2 startup
```

### Docker

```bash
# Build image (từ thư mục gốc repository)
docker build -t 9router .

# Chạy container
docker run -d \
  --name 9router \
  -p 20128:20128 \
  --env-file ./.env \
  -v 9router-data:/app/data \
  -v 9router-usage:/root/.9router \
  9router
```

Lệnh hữu ích:

```bash
docker logs -f 9router
docker restart 9router
docker stop 9router && docker rm 9router
```

---

## 🐛 Khắc Phục Sự Cố

**"Language model did not provide messages"**
- Hạn ngạch nhà cung cấp đã hết → Kiểm tra trình theo dõi hạn ngạch dashboard
- Giải pháp: Dùng combo dự phòng hoặc chuyển sang tầng giá rẻ

**Giới hạn tốc độ**
- Hạn ngạch đăng ký hết → Dự phòng sang GLM/MiniMax
- Thêm combo: `cc/claude-opus-4-6 → glm/glm-4.7 → if/kimi-k2-thinking`

**Token OAuth hết hạn**
- Tự động làm mới bởi 9Router
- Nếu vẫn gặp vấn đề: Dashboard → Provider → Kết nối lại

**Chi phí cao**
- Kiểm tra thống kê sử dụng trong Dashboard
- Chuyển mô hình chính sang GLM/MiniMax
- Dùng tầng miễn phí (Gemini CLI, iFlow) cho tác vụ không quan trọng

**Dashboard mở sai port**
- Đặt `PORT=20128` và `NEXT_PUBLIC_BASE_URL=http://localhost:20128`

---

## 🛠️ Stack Công Nghệ

- **Runtime**: Node.js 20+
- **Framework**: Next.js 16
- **UI**: React 19 + Tailwind CSS 4
- **Database**: LowDB (dựa trên file JSON)
- **Streaming**: Server-Sent Events (SSE)
- **Auth**: OAuth 2.0 (PKCE) + JWT + API Keys

---

## 📧 Hỗ Trợ

- **Website**: [9router.com](https://9router.com)
- **GitHub**: [github.com/decolua/9router](https://github.com/decolua/9router)
- **Issues**: [github.com/decolua/9router/issues](https://github.com/decolua/9router/issues)

---

## 📄 Giấy Phép

Giấy phép MIT - xem [LICENSE](LICENSE) để biết chi tiết.

---

<div align="center">
  <sub>Được xây dựng với ❤️ cho các developer code 24/7</sub>
</div>
