# 🏛️ DMP Legal AI — Nền tảng Pháp lý AI Việt Nam

> Soạn thảo hợp đồng, kiểm tra rủi ro pháp lý và văn bản hành chính theo Nghị định 30/2020/NĐ-CP — powered by Claude, GPT-4o, Gemini.

![Stack](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue) ![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-38B2AC)

---

## ✨ Tính năng

| Tính năng | Mô tả |
|-----------|-------|
| 📝 Soạn hợp đồng AI | 9+ loại hợp đồng, theo Bộ luật Dân sự 2015 |
| 🔍 Kiểm tra rủi ro | Phân tích điều khoản, chấm điểm 0-100 |
| 📋 Văn bản hành chính | Đúng thể thức NĐ 30/2020/NĐ-CP |
| 🤖 Multi AI | Claude Opus/Sonnet, GPT-4o, Gemini 1.5 Pro |
| 🔐 Bảo mật API Key | AES-256-GCM encryption |
| ✏️ TipTap Editor | Soạn thảo rich text chuyên nghiệp |

---

## 🚀 Deploy lên Vercel (5 phút)

### 1. Tạo database (Neon - miễn phí)
```bash
# Đăng ký tại https://neon.tech
# Tạo project mới → copy DATABASE_URL
```

### 2. Chuẩn bị biến môi trường
```bash
# Tạo AUTH_SECRET (32+ chars)
openssl rand -base64 32

# Tạo ENCRYPTION_KEY (64 hex chars = 32 bytes)
openssl rand -hex 32
```

### 3. Deploy lên Vercel
```bash
# Option A: Vercel CLI
npm i -g vercel
vercel

# Option B: GitHub → vercel.com → Import repo
```

### 4. Cài đặt biến môi trường trên Vercel
```
DATABASE_URL=postgresql://...@neon.tech/dbname?sslmode=require
AUTH_SECRET=your-32-char-secret
ENCRYPTION_KEY=your-64-hex-chars
NEXTAUTH_URL=https://your-app.vercel.app
```

### 5. Push database schema
```bash
# Trên Vercel hoặc local với DATABASE_URL production
npx prisma db push
npx tsx prisma/seed.ts  # Tạo tài khoản mẫu
```

---

## 💻 Chạy Local

```bash
# 1. Clone và cài dependencies
git clone <repo>
cd dmp-legal
npm install

# 2. Tạo .env.local từ template
cp .env.example .env.local
# Điền các giá trị vào .env.local

# 3. Push schema & seed
npm run db:push
npm run db:seed

# 4. Chạy dev server
npm run dev
```

Truy cập: http://localhost:3000

**Tài khoản demo:**
- Admin: `admin@dmp-legal.vn` / `admin123456`
- Demo: `demo@dmp-legal.vn` / `demo123456`

---

## 📁 Cấu trúc dự án

```
src/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx         # Trang đăng nhập
│   │   └── register/page.tsx      # Trang đăng ký
│   ├── api/
│   │   ├── auth/
│   │   │   ├── [...nextauth]/     # NextAuth handler
│   │   │   └── register/          # Đăng ký tài khoản
│   │   ├── contracts/
│   │   │   ├── draft/             # POST: AI soạn hợp đồng
│   │   │   ├── review/            # POST: AI kiểm tra rủi ro
│   │   │   └── route.ts           # GET/POST: CRUD hợp đồng
│   │   ├── documents/
│   │   │   ├── draft/             # POST: AI soạn văn bản
│   │   │   └── route.ts           # GET/POST: CRUD văn bản
│   │   └── ai-keys/route.ts       # GET/POST/DELETE: API keys
│   ├── dashboard/
│   │   ├── page.tsx               # Tổng quan
│   │   ├── contracts/
│   │   │   ├── page.tsx           # Danh sách hợp đồng
│   │   │   ├── draft/page.tsx     # Soạn hợp đồng
│   │   │   └── review/page.tsx    # Kiểm tra rủi ro
│   │   ├── documents/page.tsx     # Văn bản hành chính
│   │   └── settings/page.tsx      # Cài đặt API keys
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Landing page
│   └── globals.css
├── components/
│   ├── editor/rich-editor.tsx     # TipTap editor
│   ├── layout/
│   │   ├── sidebar.tsx
│   │   └── topbar.tsx
│   └── ui/                        # shadcn/ui components
├── lib/
│   ├── ai/
│   │   ├── providers.ts           # Claude/OpenAI/Gemini dispatcher
│   │   └── prompts.ts             # Legal AI prompts
│   ├── auth.ts                    # NextAuth config
│   ├── encryption.ts              # AES-256-GCM
│   ├── prisma.ts                  # Prisma singleton
│   ├── utils.ts
│   └── validations.ts             # Zod schemas
├── middleware.ts                  # Route protection
prisma/
├── schema.prisma                  # Database schema
└── seed.ts                        # Seed data
```

---

## 🔑 Thêm API Key sau khi đăng nhập

1. Đăng nhập → **Cài đặt & API Keys**
2. Lấy API key từ:
   - Claude: https://console.anthropic.com/
   - OpenAI: https://platform.openai.com/api-keys
   - Gemini: https://aistudio.google.com/
3. Paste key → **Lưu**

API key được mã hóa AES-256-GCM trước khi lưu DB.

---

## 🛡️ Bảo mật

- **API Keys**: AES-256-GCM + random IV per key
- **Passwords**: bcrypt (cost factor 12)
- **Sessions**: JWT via NextAuth.js
- **Routes**: Middleware protection
- **Validation**: Zod schemas trên tất cả API routes

---

## 📊 Database Schema

```
User → Contract (1:N)
User → Document (1:N)
User → UserApiKey (1:N, unique per provider)
User → UsageLog (1:N)
```

---

## 🤖 AI Provider Fallback

1. Tìm API key của user trong DB (decrypted)
2. Fallback sang env variable nếu không có
3. Throw error với hướng dẫn nếu cả 2 đều trống

---

## 📜 Pháp lý

- Tuân thủ **Bộ luật Dân sự 2015**
- Văn bản hành chính theo **Nghị định 30/2020/NĐ-CP**
- AI chỉ hỗ trợ soạn thảo, không thay thế tư vấn pháp lý chuyên nghiệp

---

© 2025 DMP Legal AI
