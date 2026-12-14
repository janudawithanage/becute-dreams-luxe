# Becute Dreams Luxe

A full-stack e-commerce storefront and admin dashboard, built and delivered as a freelance project for a boutique sticker brand.

**Live site:** https://becute-dreams-luxe.vercel.app

---

## My role

Sole developer. I handled the project end to end:

- UI/UX design and the full front-end build
- Supabase schema design, Row Level Security policies and authentication
- Cloudinary media pipeline, including a Supabase Edge Function for signed deletes
- The role-protected admin dashboard the client uses to run the store
- Deployment to Vercel and handover to the client

---

## Features

### Storefront

- Animated homepage with hero, featured products, gallery and customer reviews
- Product catalogue with category and collection browsing
- Product detail pages with image galleries
- Cart that persists for guests and syncs to the database once signed in
- Checkout that writes real orders with shipping details
- Customer accounts: sign up, sign in, password reset, order history
- Responsive across mobile, tablet and desktop
- Images served through Cloudinary's CDN with automatic format and quality

### Admin dashboard (`/admin`, admin role only)

- Overview with revenue, order, product and customer totals, plus 6-month charts
- Products: create, edit, delete, with direct image upload to Cloudinary
- Categories and collections management
- Orders: view detail and move status through `pending` → `processing` → `shipped` → `delivered` / `cancelled`
- Customers list and customer detail
- Reviews moderation, including a toggle for showing a review on the home page
- Home-page gallery management with ordering and active/inactive state
- Store settings

---

## Tech stack

| Layer              | Technology                                                                                |
| ------------------ | ----------------------------------------------------------------------------------------- |
| Framework          | React 19, TypeScript 5                                                                    |
| Build tool         | Vite 8                                                                                    |
| Routing            | React Router 7 (`react-router-dom`)                                                       |
| Styling            | Tailwind CSS 4, `tw-animate-css`                                                          |
| UI components      | shadcn/ui on Radix UI, `lucide-react` icons, Embla Carousel, Vaul, `cmdk`, Sonner toasts  |
| Animation          | Framer Motion                                                                             |
| State              | Zustand                                                                                   |
| Forms & validation | React Hook Form, Zod, `@hookform/resolvers`                                               |
| Charts             | Recharts                                                                                  |
| Dates              | `date-fns`, `react-day-picker`                                                            |
| Backend            | Supabase — PostgreSQL, Auth, Row Level Security, Edge Functions (`@supabase/supabase-js`) |
| Media              | Cloudinary — unsigned uploads, CDN delivery, signed server-side deletes                   |
| Tooling            | ESLint 9, Prettier 3, Playwright                                                          |
| Hosting            | Vercel                                                                                    |

---

## Architecture

```
Browser (React + Vite SPA)
  │
  ├── auth + data queries ──────────▶ Supabase (Postgres + RLS + Auth)
  │
  ├── unsigned image uploads ───────▶ Cloudinary CDN
  │
  └── delete image request ─────────▶ Supabase Edge Function
                                        │  (holds the Cloudinary API secret)
                                        └── signed destroy call ──▶ Cloudinary
```

- **Database and auth.** The SPA talks to Supabase directly with the public anon key. Row Level Security decides what each user can read and write; `profiles.role` separates customers from admins, and admin writes are enforced in the database as well as guarded in the client router.
- **Image uploads.** Uploads go from the admin panel straight to Cloudinary through an unsigned upload preset, and the resulting URLs are stored alongside the product.
- **Image deletion.** Deleting requires a signed request, so it runs in the `delete-cloudinary-image` Supabase Edge Function. The Cloudinary API secret lives only in that function's secrets and never reaches the browser or the Vercel build.
- **Hosting.** Vercel builds the static bundle; `vercel.json` rewrites every path to `index.html` so client-side routes survive deep links and refreshes.

Full setup notes: [`docs/backend-setup.md`](./docs/backend-setup.md).

---

## Screenshots

|                                                                                   |                                                                                |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Homepage**<br>![Homepage](./docs/screenshots/home.png)                          | **Shop**<br>![Shop](./docs/screenshots/shop.png)                               |
| **Product detail**<br>![Product detail](./docs/screenshots/product.png)           | **Checkout**<br>![Checkout](./docs/screenshots/checkout.png)                   |
| **Admin dashboard**<br>![Admin dashboard](./docs/screenshots/admin-dashboard.png) | **Admin products**<br>![Admin products](./docs/screenshots/admin-products.png) |

_The admin dashboard shot is in the repo; the remaining ones are still to be added — see [`docs/screenshots/README.md`](./docs/screenshots/README.md) for what each should show._

---

## Running locally

**Prerequisites:** Node.js 20+, a Supabase project, a Cloudinary account, and the [Supabase CLI](https://supabase.com/docs/guides/cli) if you need to deploy the Edge Function.

```bash
# 1. Install dependencies
npm install

# 2. Create your env file
cp .env.example .env.local
```

Fill in `.env.local`:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-publishable-key
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=becute-products
```

```bash
# 3. Start the dev server
npm run dev
```

The app runs at http://localhost:5173.

Setting up the database, the Cloudinary upload preset, the first admin user and the Edge Function is covered in [`docs/backend-setup.md`](./docs/backend-setup.md).

### Scripts

| Command           | Description                                  |
| ----------------- | -------------------------------------------- |
| `npm run dev`     | Vite dev server                              |
| `npm run build`   | Type-check with `tsc`, then build to `dist/` |
| `npm run preview` | Serve the production build locally           |
| `npm run lint`    | ESLint                                       |
| `npm run format`  | Prettier                                     |

---

## Project structure

```
becute-dreams-luxe/
├── docs/
│   ├── backend-setup.md            # Supabase, Cloudinary and deployment setup
│   ├── features/                   # Feature notes
│   └── screenshots/                # README screenshots
├── public/                         # Static assets
├── src/
│   ├── core/                       # Config, constants, error handling
│   ├── features/
│   │   ├── auth/                   # Supabase session and auth store
│   │   ├── products/               # Product service and store
│   │   ├── categories/             # Category service
│   │   ├── collections/            # Collection service
│   │   ├── cart/                   # Guest + database-synced cart
│   │   ├── orders/                 # Order creation and history
│   │   ├── reviews/                # Customer reviews
│   │   ├── gallery/                # Home-page gallery
│   │   ├── settings/               # Store settings
│   │   └── admin/                  # Admin data layer
│   ├── lib/
│   │   ├── supabase.ts             # Supabase client
│   │   ├── database.types.ts       # Generated database types
│   │   └── cloudinary.ts           # Upload, optimised URLs, delete
│   ├── pages/                      # Route-level pages, incl. pages/admin
│   ├── shared/                     # Layout, shadcn/ui components, hooks, utils
│   ├── App.tsx                     # Route definitions
│   └── main.tsx                    # Entry point
├── supabase/functions/
│   └── delete-cloudinary-image/    # Edge Function for signed Cloudinary deletes
├── vercel.json
└── vite.config.ts
```

---

## Routes

| Route                                                                                                          | Access              |
| -------------------------------------------------------------------------------------------------------------- | ------------------- |
| `/`, `/shop`, `/collections`, `/collections/:slug`, `/product/:slug`, `/about`, `/contact`                     | Public              |
| `/sign-in`, `/sign-up`, `/forgot-password`                                                                     | Public              |
| `/account`, `/my-orders`, `/order/:orderId`, `/checkout`                                                       | Signed-in customers |
| `/admin` and its sub-routes (products, categories, collections, orders, customers, reviews, gallery, settings) | Admin role only     |

---

## Security notes

- The Supabase anon key is public by design; Row Level Security is what protects the data, and it stays enabled on every table.
- The Cloudinary API secret exists only in the Edge Function's secrets — not in `.env.local`, not in the client bundle, not in Vercel.
- Admin access is checked in the client router _and_ enforced by RLS policies in the database.
- Real environment values belong in `.env.local`, which is gitignored. `.env.example` documents the variable names only.

---

Shared with the client's permission for portfolio purposes. All rights reserved.
