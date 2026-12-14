# Backend setup

Reference notes for standing up the Supabase + Cloudinary backend this app
runs on. Distilled from the original build guide; kept here as operational
documentation for the live project.

> The production instance is already configured. This document is for setting
> up a fresh environment (a new Supabase project, a staging copy, or a local
> clone).

---

## 1. Supabase project

Create a project at [supabase.com](https://supabase.com), then take the
**Project URL** and the **anon / publishable key** from
**Project Settings → API** into `.env.local`:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-publishable-key
```

The anon key is meant to be public. Access control is enforced by **Row Level
Security**, which must stay enabled on every table.

### Tables

The app reads and writes the following tables (see
`src/lib/database.types.ts` for the generated column types):

| Table                 | Purpose                                                                          |
| --------------------- | -------------------------------------------------------------------------------- |
| `profiles`            | One row per auth user, including `role` (`customer` or `admin`)                  |
| `categories`          | Product categories (name, slug, description, image)                              |
| `collections`         | Curated groupings shown under `/collections`                                     |
| `product_collections` | Join table between products and collections                                      |
| `products`            | Catalogue: price, compare-at price, image, gallery, tags, `featured`, `in_stock` |
| `cart_items`          | Per-user cart, one row per product                                               |
| `orders`              | Customer details, shipping address, totals, status                               |
| `order_items`         | Snapshot of each ordered product at time of purchase                             |
| `reviews`             | Customer reviews, with a `display_on_home` flag                                  |
| `gallery_images`      | Home-page gallery, with `display_order` and `is_active`                          |
| `store_settings`      | Store-wide settings editable from the admin panel                                |

### Roles

`profiles.role` drives admin access. Both the client-side route guard and the
RLS policies check it, so an account without `role = 'admin'` cannot reach or
write admin data.

To promote the first admin, sign up through the app, then run in the Supabase
SQL editor:

```sql
UPDATE profiles SET role = 'admin' WHERE email = 'you@example.com';
```

Sign out and back in so the new role is picked up by the session.

---

## 2. Cloudinary

Create a free account at [cloudinary.com](https://cloudinary.com). The cloud
name, API key and API secret are on the dashboard under
**Settings → Product Environment Credentials**.

### Unsigned upload preset

Image uploads go straight from the admin panel to Cloudinary, so they use an
**unsigned** preset rather than the API secret.

**Settings → Upload → Upload presets → Add upload preset:**

| Setting         | Value                         |
| --------------- | ----------------------------- |
| Preset name     | `becute-products`             |
| Signing mode    | **Unsigned**                  |
| Folder          | `becute-dreams-luxe/products` |
| Allowed formats | `jpg, png, webp, avif`        |

Then add to `.env.local`:

```env
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=becute-products
```

The Cloudinary **API secret never goes in `.env.local`** and never goes into
Vercel's environment variables — it is only used by the Edge Function below.

---

## 3. Edge Function — `delete-cloudinary-image`

Deleting an image requires a signed Cloudinary call, which means the API
secret. That runs server-side in a Supabase Edge Function
(`supabase/functions/delete-cloudinary-image/index.ts`), invoked by
`src/lib/cloudinary.ts`.

```bash
supabase login
supabase link --project-ref your-project-ref

supabase secrets set \
  CLOUDINARY_CLOUD_NAME=your-cloud-name \
  CLOUDINARY_API_KEY=your-api-key \
  CLOUDINARY_API_SECRET=your-api-secret

supabase functions deploy delete-cloudinary-image
```

---

## 4. Deployment (Vercel)

The app is a Vite SPA. `vercel.json` rewrites all paths to `/index.html` so
client-side routing works on deep links and refreshes.

1. Import the repository into Vercel — it detects Vite (build `npm run build`,
   output `dist`).
2. Add the four `VITE_*` variables under
   **Project Settings → Environment Variables**. Nothing else belongs there.
3. In Supabase, under **Authentication → URL Configuration**, set the Site URL
   and add the deployment URL as a redirect URL, so sign-up and
   password-reset emails link back to the live site.
4. Push to `main` to deploy.

---

## Troubleshooting

| Symptom                                  | Likely cause                                                                              |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| "Missing Supabase environment variables" | `.env.local` absent or not reloaded — restart the dev server after editing it             |
| "Missing Cloudinary configuration"       | `VITE_CLOUDINARY_CLOUD_NAME` / `VITE_CLOUDINARY_UPLOAD_PRESET` unset                      |
| Products list is empty                   | No rows, or an RLS policy blocking anonymous `select` on `products`                       |
| Cart not saving                          | User is signed out, or RLS on `cart_items` is not scoped to `auth.uid()`                  |
| Order creation fails                     | RLS `insert` policy missing on `orders` or `order_items`                                  |
| Admin routes redirect away               | `profiles.role` is not `admin`, or the session predates the change — sign out and back in |
| Image upload fails                       | Preset name mismatch, or the preset is set to **Signed** instead of Unsigned              |
| Image deletion fails                     | Edge Function not deployed, or its secrets are not set                                    |
