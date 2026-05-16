# 🏠 NairobiRent — MVP Rental Listings

A mobile-first rental listings website for Nairobi, built with Next.js 14, Tailwind CSS, and localStorage.

---

## 🚀 Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
nairobi-rentals/
├── app/
│   ├── layout.js              # Root layout (fonts, metadata)
│   ├── globals.css            # Tailwind + custom styles
│   ├── page.js                # 🏠 Homepage with listings grid
│   ├── add-listing/
│   │   └── page.js            # ➕ Add listing form
│   └── listing/
│       └── [id]/
│           └── page.js        # 📄 Listing detail page
├── components/
│   ├── Navbar.js              # Top nav + admin toggle
│   └── ListingCard.js         # Listing card component
├── lib/
│   └── listings.js            # localStorage helpers
└── public/                    # Static assets
```

---

## ✨ Features

### Homepage (`/`)
- Grid of all listings (featured first)
- Filter by area, price range
- Search by title / keyword
- Stats bar (available, pending, total)
- Toggle: show/hide taken listings

### Add Listing (`/add-listing`)
- Title, location, price, description, contact
- Upload up to 6 photos (base64 in localStorage)
- Submits with `status: "pending"`

### Listing Detail (`/listing/[id]`)
- Full image gallery with thumbnail strip
- WhatsApp + Call buttons
- Status badge (available / pending / taken)

### Admin Mode
- Toggle via ⚙️ Admin button in navbar
- Approve listings (pending → available)
- Mark as taken
- Feature / unfeature
- Delete listings

---

## 💾 Data Structure

```js
{
  id: "uuid",
  title: "Modern 2BR Apartment",
  location: "Westlands",
  price: 65000,
  description: "...",
  contact: "0712345678",
  images: ["data:image/jpeg;base64,..."],
  status: "pending" | "available" | "taken",
  isFeatured: false,
  createdAt: "2024-01-01T00:00:00.000Z"
}
```

---

## 🔮 Next Steps (Production)

When you're ready to scale:

1. **Backend**: Supabase (PostgreSQL + Auth + Storage for images)
2. **Admin Auth**: Supabase Auth with protected routes
3. **Image Storage**: Supabase Storage (replace base64)
4. **Payments**: M-Pesa STK Push via Daraja API (featured listing fee)
5. **Anti-scam**: Phone verification, report system
6. **SEO**: Next.js metadata per listing

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Next.js 14 (App Router) | React framework |
| Tailwind CSS | Utility-first styling |
| localStorage | Data persistence (MVP) |
| Plus Jakarta Sans | Typography (Google Fonts) |

---

Built for Nairobi 🇰🇪 — *NairobiRent MVP*
