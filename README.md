# 𝑀adeleines by Eve — Order System

A bilingual (中文/English) online order form for handmade French madeleines, with admin order management. Built with Next.js, Supabase, and Resend.

---

## Tech Stack

- **Next.js 16** (App Router) + TypeScript
- **Tailwind CSS 4**
- **Supabase** — PostgreSQL database
- **Resend** — transactional emails

---

## Local Setup

### 1. Clone and install

```bash
git clone <your-repo-url>
cd madeleine-orders
npm install
```

### 2. Set up Supabase

1. Create a free project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** and run the contents of `supabase/schema.sql`
3. Go to **Project Settings → API** and copy:
   - Project URL → `NEXT_PUBLIC_SUPABASE_URL`
   - `anon` public key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `service_role` secret key → `SUPABASE_SERVICE_ROLE_KEY`

### 3. Set up Resend

1. Create a free account at [resend.com](https://resend.com)
2. Go to **API Keys** and create a new key
3. Copy it → `RESEND_API_KEY`
4. Open `app/api/orders/route.ts` and replace `your_email@gmail.com` with your real email address

> **Note:** On Resend's free plan, you can only send to verified email addresses. To send to any address, verify a domain under **Domains**.

### 4. Configure environment variables

```bash
cp .env.example .env.local
```

Fill in `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...
RESEND_API_KEY=re_...
ADMIN_PASSWORD=madeleine2024
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### 5. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Deploy to Vercel

### Option A — Vercel CLI

```bash
npm i -g vercel
vercel
```

### Option B — Vercel Dashboard

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo
3. Under **Environment Variables**, add all keys from `.env.example` with their real values
4. Set `NEXT_PUBLIC_SITE_URL` to your Vercel deployment URL (e.g. `https://madeleine-orders.vercel.app`)
5. Click **Deploy**

> After deploying, update `NEXT_PUBLIC_SITE_URL` in Vercel's environment settings to match the final URL, then redeploy.

---

## Admin Panel

Visit `/admin` on your deployed site (or `http://localhost:3000/admin` locally).

**Password:** set via `ADMIN_PASSWORD` env var (default: `madeleine2024`)

### Features

| Feature | Description |
|---------|-------------|
| View all orders | Sorted by pickup date ascending |
| Status badges | Pending (yellow), Confirmed (blue), Paid (green), Cancelled (red) |
| Confirm order | Sets status to `confirmed` |
| Mark as paid | Sets status to `paid` |
| Cancel order | Sets status to `cancelled` |
| Payment email template | Paste a Stripe link → click **Copy Template** to copy a ready-to-send email |

### Payment email template (generated per order)

```
Hi [Name], your Madeleine order is confirmed!
[Flavours] x[Boxes] boxes = AUD $[Total]
Pickup: [Date] at Sunnybank Hills, Brisbane
Please complete payment here: [Stripe link]
Thank you! — Eve
```

---

## Project Structure

```
madeleine-orders/
├── app/
│   ├── page.tsx               # Order form (bilingual)
│   ├── admin/page.tsx         # Admin order management
│   ├── api/
│   │   ├── orders/route.ts    # POST: create order + send emails
│   │   ├── orders/[id]/route.ts  # PATCH: update order status
│   │   └── admin/orders/route.ts # GET: fetch all orders
│   ├── layout.tsx
│   └── globals.css
├── lib/
│   └── supabase.ts            # Supabase client (anon + service role)
├── supabase/
│   └── schema.sql             # Run this in Supabase SQL Editor
├── .env.example               # Copy to .env.local and fill in values
└── package.json
```

---

## Order Flow

1. Customer fills out the form at `/`
2. On submit → `POST /api/orders` → saved to Supabase
3. Two emails sent via Resend:
   - **Owner** receives order summary
   - **Customer** receives confirmation
4. Owner visits `/admin` to manage orders and generate payment links
