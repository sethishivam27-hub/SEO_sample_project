# SEO_sample_project

Starter full-stack e-commerce repository for **No Overnight Millions** (*An Honest Playbook for Growing an E-Commerce Store With SEO, AI, and $20 a Month*).

## Structure

- `frontend/` — Next.js storefront starter (`Aura Store` dummy brand, ready to customize with your `brand/brand-kit.md`)
- `backend/` — Node.js + Express + MongoDB API starter

## Quick Start

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env
# Fill in your MongoDB URI, JWT secrets, SMTP, Cloudinary, and Stripe keys
npm run start-dev
```

### 2. Frontend
```bash
cd frontend
npm install
cp .env.example .env.local
# Set NEXT_PUBLIC_API_BASE_URL (default: http://localhost:7000)
# Set NEXT_PUBLIC_GOOGLE_CLIENT_ID and NEXT_PUBLIC_STRIPE_KEY if using OAuth/Stripe
npm run dev
```

> **Security note:** Never commit `.env` or `.env.local` files containing real keys or database credentials.
