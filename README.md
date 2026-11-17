<div align="center">

#  Becute Dreams

**Stickers, softly reimagined.**

A luxury e-commerce boutique for premium designer stickers and creative accessories, built with React, TypeScript, Supabase and Cloudinary.

[**Live Demo**](https://becute-dreams-luxe.vercel.app) · [Report a Bug](https://github.com/janudawithanage/becute-dreams-luxe/issues) · [Backend Setup Guide](./BACKEND_SETUP_GUIDE_UPDATED.md)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Images-3448C5?logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

<!-- Add a screenshot: save it to docs/ and uncomment the line below -->
<!-- ![Becute Dreams homepage](./docs/screenshot-home.png) -->

</div>

---

##  About

Becute Dreams is a full-stack e-commerce web app for a boutique sticker brand. It pairs a calm, premium storefront (soft animations, elegant typography, responsive layouts) with a real backend: Supabase for authentication and the database, and Cloudinary for product image storage and delivery.

##  Features

### Storefront
- Animated homepage with hero section
- Product catalog with category browsing and filtering
- Product detail pages with image galleries
- Responsive design for mobile, tablet and desktop
- Smooth page and component animations with Framer Motion
- Optimized images served through Cloudinary's CDN (auto format and quality)

### Customer accounts
- Sign up, sign in, sign out and password reset with Supabase Auth
- Shopping cart synced to the database, so it follows the user across devices
- Checkout that creates real orders with shipping details
- Order history

### Admin panel (role-based)
- Dashboard with total orders, revenue, products and pending orders
- Create, edit and delete products with direct image uploads to Cloudinary
- Manage order status (`pending` → `processing` → `shipped` → `delivered` / `cancelled`)
- Customer list
- Server-side image deletion through a Supabase Edge Function, so the Cloudinary API secret never reaches the browser

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | React 19 + TypeScript |
| Build tool | Vite 8 |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4, `tw-animate-css` |
| UI components | shadcn/ui (Radix UI), Lucide icons, Embla Carousel, Vaul, Sonner toasts |
| Animation | Framer Motion |
| State | Zustand |
| Forms & validation | React Hook Form + Zod |
| Charts | Recharts |
| Backend | Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions) |
| Media | Cloudinary (unsigned uploads + CDN delivery) |
| Tooling | ESLint 9, Prettier, Playwright |
| Hosting | Vercel |

## 🏗️ Architecture

```mermaid
flowchart LR
  U[Browser<br/>React + Vite SPA] -->|Auth and data queries| S[(Supabase<br/>Postgres + RLS)]
  U -->|Unsigned image uploads| C[Cloudinary CDN]
  U -->|Delete image request| F[Supabase Edge Function<br/>delete-cloudinary-image]
  F -->|Signed API call| C
```

- The **frontend** talks to Supabase directly using the public anon key. Row Level Security policies control what each user can read and write.
- **Image uploads** go straight from the admin panel to Cloudinary through an *unsigned upload preset*, and the returned URLs are stored in the `products` table.
- **Image deletion** needs the Cloudinary API secret, so it runs in a Supabase Edge Function instead of the browser.

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or higher
- npm (or Bun)
- A free [Supabase](https://supabase.com) project
- A free [Cloudinary](https://cloudinary.com) account
- [Supabase CLI](https://supabase.com/docs/guides/cli) (only needed to deploy the Edge Function)

### 1. Clone and install

```bash
git clone https://github.com/janudawithanage/becute-dreams-luxe.git
cd becute-dreams-luxe
npm install
```

### 2. Configure environment variables

Create a `.env.local` file in the project root:

```env
# Supabase
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

# Cloudinary
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=becute-products
```

> ⚠️ `.env.local` must never be committed. The Cloudinary **API secret** does not belong here. It lives only in the Edge Function's secrets (see below).

### 3. Run the dev server

```bash
npm run dev
```

The app runs at **http://localhost:5173**.

## 🗄️ Backend Setup

The full walkthrough is in [`BACKEND_SETUP_GUIDE_UPDATED.md`](./BACKEND_SETUP_GUIDE_UPDATED.md). Here is a summary.

### Database tables

| Table | Purpose |
| --- | --- |
| `profiles` | User profile linked to Supabase Auth, including a `role` (`customer` or `admin`) |
| `categories` | Product categories (name, slug, description, image) |
| `products` | Products (price, compare-at price, image, gallery, tags, `featured`, `in_stock`) |
| `cart_items` | Each user's cart, one row per product |
| `orders` | Orders with customer info, shipping address, totals and status |
| `order_items` | A snapshot of each ordered product (name, image, price, quantity) |

Row Level Security is enabled on all tables.

### Cloudinary upload preset

In Cloudinary, go to **Settings → Upload → Upload presets** and create a preset with these settings:

- **Name:** `becute-products`
- **Signing mode:** Unsigned
- **Folder:** `becute-dreams-luxe/products`
- **Allowed formats:** `jpg, png, webp, avif`

### Create your first admin

Sign up through the app, then run this in the Supabase SQL editor:

```sql
UPDATE profiles SET role = 'admin' WHERE email = 'you@example.com';
```

Sign out and sign back in to get access to the admin routes.

### Deploy the Edge Function

```bash
supabase login
supabase link --project-ref your-project-ref

# Use the secret names that supabase/functions/delete-cloudinary-image reads
supabase secrets set CLOUDINARY_CLOUD_NAME=... CLOUDINARY_API_KEY=... CLOUDINARY_API_SECRET=...

supabase functions deploy delete-cloudinary-image
```

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check with `tsc`, then build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run format` | Format the codebase with Prettier |

## 📁 Project Structure

```
becute-dreams-luxe/
├── docs/features/                  # Feature documentation
├── public/                         # Static files served as-is
├── src/
│   ├── assets/                     # Images and static assets
│   ├── pages/                      # Route-level pages (Home, Shop, About, Checkout…)
│   ├── features/
│   │   ├── auth/                   # Auth store and Supabase session handling
│   │   ├── products/               # Product service and store
│   │   ├── cart/                   # Database-synced cart
│   │   ├── orders/                 # Order creation and history
│   │   └── admin/                  # Dashboard, product and order management
│   ├── lib/
│   │   ├── supabase.ts             # Supabase client
│   │   └── cloudinary.ts           # Upload and optimized-URL helpers
│   ├── shared/
│   │   ├── components/layout/      # Navbar, Footer
│   │   ├── components/ui/          # shadcn/ui components
│   │   ├── hooks/                  # Custom React hooks
│   │   └── utils/                  # Helper functions
│   ├── App.tsx                     # Route definitions
│   └── main.tsx                    # Entry point
├── supabase/functions/
│   └── delete-cloudinary-image/    # Edge Function for server-side image deletion
├── vercel.json                     # Vercel configuration
└── vite.config.ts
```

## 🧭 Routes

| Route | Page | Access |
| --- | --- | --- |
| `/` | Homepage | Public |
| `/shop` | Product catalog | Public |
| `/collections` | Category browsing | Public |
| `/product/:slug` | Product details | Public |
| `/about` | About / Atelier | Public |
| `/contact` | Contact | Public |
| `/sign-in`, `/sign-up`, `/forgot-password` | Authentication | Public |
| `/checkout` | Checkout | Signed-in users |
| `/admin/*` | Admin panel | Admins only |

## ☁️ Deployment

The app is deployed on **Vercel**.

1. Import the repository into Vercel. It detects Vite automatically: the build command is `npm run build` and the output directory is `dist`.
2. Add the four `VITE_*` environment variables in **Project Settings → Environment Variables**.
3. In Supabase, go to **Authentication → URL Configuration** and add your Vercel URL as the Site URL and as a redirect URL, so sign-up and password-reset emails link back to the live site.
4. Deploy. Every push to `main` triggers a new deployment.

## 🔐 Security Notes

- The Supabase **anon key** is meant to be public. Your data is protected by Row Level Security, so keep RLS enabled on every table.
- The Cloudinary **API secret** is used only inside the Edge Function.
- Admin routes are protected on the client, and admin-only writes are also enforced by RLS policies in the database.

## 🗺️ Roadmap

- [ ] Payment gateway integration
- [ ] Order confirmation and shipping emails
- [ ] Product reviews and ratings
- [ ] Wishlist
- [ ] Inventory tracking with low-stock alerts
- [ ] End-to-end tests with Playwright

## 🤝 Contributing

Suggestions and bug reports are welcome. Please [open an issue](https://github.com/janudawithanage/becute-dreams-luxe/issues) first so we can discuss the change.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch and open a pull request

## 📄 License

This project is shared for portfolio and showcase purposes. All rights reserved unless a `LICENSE` file states otherwise.

---

<div align="center">

Made with 💗 by [@janudawithanage](https://github.com/janudawithanage)

</div>