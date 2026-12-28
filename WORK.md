# Restaurant Project - Work Log

## Project Overview
> This file tracks ideas, suggestions, steps performed, and day-to-day activities for the Restaurant project.

---

## Restaurant Details

| Field | Info |
|---|---|
| **Name** | Pandem Kodi Restaurant |
| **Location** | Door 31-16-4/A, NTS 447, Labbipet, Vijayawada |
| **Cuisine** | Andhra, South Indian, North Indian, Biryani, Chinese |
| **Phone** | +917386672772 |
| **Opens At** | 12:30 PM |
| **Delivery Rating** | 4.2 ⭐ (122 ratings) — Zomato |
| **Dining Rating** | 1 ⭐ (1 rating) — Zomato *(very low, needs attention)* |
| **Platforms** | Listed on Swiggy & Zomato |

> **Note:** Dining rating is critically low (1 star). The app should help improve the dine-in experience and collect better customer feedback.

---

## Ideas & Suggestions

### Idea 1 — Restaurant App (Inspired by Swiggy, Zomato, Ownly, etc.)
- Build a **single restaurant-specific app** — not a multi-restaurant platform like Swiggy/Zomato.
- Inspired by the UX and features of Swiggy, Zomato, Ownly etc., but built for **one restaurant only**.
- The restaurant gets their own branded app for customers.

#### App Type
- **Phase 1:** Food Delivery only
- **Phase 2 (Future):** Table Booking will be added later

#### Target Users
- **Phase 1:** Customer-facing app
- **Phase 2 (Future):** Separate app for Restaurant Owners to manage menu, pricing, etc.

#### Key Features (all needed)
- Menu browsing
- Cart
- Order tracking
- Reviews & Ratings
- Offers & Discounts
- **Loyalty / Rewards Program** — Calendar-based approach *(exact design to be decided later)*

#### Reputation & Reviews
- Encourage genuine customers to leave reviews after every order/visit
- Owner can respond to customer reviews
- Verified reviews only (prevent fake ones)
- Separate ratings for Dine-in vs Delivery

#### Menu Transparency
- Clear menu with photos of every dish
- Accurate pricing (no surprises)
- Mark dishes as Veg / Non-Veg / Spice level
- Highlight specialties — Andhra, Biryani, etc.
- Show item availability (mark as sold out if unavailable)

#### Customer Engagement
- Push notifications — offers, new dishes, festival specials
- Birthday / Anniversary special offers for customers

#### User Experience
- Search & Filter — by category, veg/non-veg, spice level
- Real-time order tracking with live map *(to be decided later)*

#### Ordering
- Schedule orders in advance (order now, deliver later)
- Reorder — quickly reorder past favorites
- Special instructions on each item (e.g. less spice, no onion)
- Estimated preparation + delivery time shown clearly

#### Dine-in Experience
- Table booking in advance (no waiting)
- Pre-order food while booking table
- Digital menu via QR code scan at table

#### Delivery
- User chooses delivery method — Self pickup / Restaurant delivery / Third-party *(key differentiator)*
- Real-time tracking *(to be decided later)*

#### Payments
- *(to be taken care of later)*

#### User Profile
- Saved addresses (home, work, other)
- Order history
- Saved / favourite dishes

#### Trust & Safety
- Show hygiene / quality certifications if any
- Display restaurant timings clearly
- Easy cancellation & refund process

#### Tech Stack
| Layer | Technology | Reason |
|---|---|---|
| **Web Frontend** | React.js + Tailwind CSS | Popular, fast, great UI, easy branding |
| **Mobile** | React Native | Single codebase for Android + iOS |
| **Backend** | Node.js + Express | Fast, lightweight, perfect for food ordering APIs |
| **Database** | PostgreSQL | Reliable, free, handles orders/menus/users well |
| **Authentication** | Firebase Auth | Easy OTP/phone login — important for Indian users |
| **Notifications** | Firebase Cloud Messaging (FCM) | Free push notifications for mobile + web |
| **Payments** | Razorpay | Best for India — UPI, cards, wallets, COD |
| **Web Hosting** | Vercel | Frontend hosting (free tier) |
| **Backend Hosting** | Railway / Render | Backend hosting (free tier) |

> **Note:** SAP CAP not used here — React + Node.js gives faster, modern, app-like experience similar to Swiggy/Zomato. SAP CAP is better suited for enterprise apps.

#### Language
- **English only**

#### Delivery
- Delivery radius: **20 KM** from restaurant
- Delivery options (user chooses):
  - **Self Pickup** — customer picks up from restaurant
  - **Customer Pays** — customer arranges own delivery
  - **Danzo** — third-party delivery service
  - **Restaurant's own Delivery service**

#### App Name
- **Pandem Kodi Restaurant**

#### Working Hours & Order Control
- Owner sets the opening & closing time from the Owner App (Phase 2)
- App will **only accept orders & table bookings during the set working hours**
- Outside working hours — orders and table booking will be **disabled / not allowed**
- Advance booking allowed for the **next 7 days**, but only within the daily working hours
  - e.g. If open 12:30 PM – 10:00 PM, customer can book for any of next 7 days but only between 12:30 PM – 10:00 PM

#### Payments
- *(to be decided later)*

#### Phase 2 — Owner App Scope
- *(to be decided later)*
- **Logo:** Rooster/cock head inside a golden circular badge with laurel wreath — dark background
- **Brand Colors:**
  - Red — primary color (used in text)
  - Black / Dark — background
  - Gold / Yellow — logo badge & borders
  - Green — accent (used in signage)
- **Tagline:** *"Really Telugu Traditional"* / *"Where Every Bite Is Worth The Risk"*

#### Platform
- **Web & Mobile** (both)

#### Key Differentiator from Swiggy / Zomato
- In Swiggy/Zomato, the delivery is handled by their own delivery partners — user has no choice.
- In our app, **the user will have the option to choose the delivery method** for their parcel/order.
  - e.g. Self pickup, Restaurant's own delivery, Third-party delivery — user decides.
- This gives more flexibility and control to the customer.

---

## Research — Existing Apps (Swiggy & Zomato)

### How Swiggy Works (User Flow)
1. User lands on homepage → enters delivery location
2. Searches for restaurant or dish
3. Selects restaurant → views menu by category
4. Adds items to cart → reviews cart
5. Enters delivery address → selects payment
6. Places order → real-time tracking (map + status steps)
7. Order delivered → asked to rate & review

### How Zomato Works (User Flow)
1. User lands on homepage → location auto-detected
2. Browses restaurants or searches by dish/cuisine
3. Selects restaurant → sees: Overview, Order Online, Reviews, Photos, Book a Table tabs
4. Menu on left sidebar (categories) + items with price + ADD button on right
5. Cart builds up on right side → checkout
6. Enter address → payment → order placed
7. Track order → rate & review after delivery

### Key UI Patterns to Follow
- Left sidebar menu categories + right side items (like Zomato)
- Sticky cart summary always visible
- Clear ADD / quantity buttons on each item
- Search within menu
- Order status steps (Confirmed → Preparing → Out for Delivery → Delivered)

### Actual Menu of Pandem Kodi Restaurant (from Zomato)

| Category | Items Count |
|---|---|
| Soups | 7 |
| Regular Starters | 19 |
| Telugu Starters | 6 |
| North Indian | 16 |
| Rice Combos | 8 |
| Telugu Traditional | 8 |
| Rayalaseema Fry Biryanis | 5 |
| Konaseema Fry Biryanis | 4 |
| Pandemkodi Spl. Biryanis | 11 |
| Telangana Bagaras | 1 |
| Beverages | 3 |
| Roti | 6 |
| **Total** | **~94 items** |

> These exact categories and items will be used in our app menu.

---

## Pre-Development Research — Key Considerations

### 1. Legal & Compliance (India)

#### FSSAI License
- Restaurant already operates — confirm their FSSAI license is **active**
- Display FSSAI license number in the app footer (builds trust)
- The app itself does NOT need a separate FSSAI license — restaurant's existing one covers it

#### GST
- Restaurant food: **5% GST** (standard rate — no ITC)
- Restaurant must be **GST-registered** (required if annual turnover > ₹20 lakhs in Andhra Pradesh)
- Since this is a direct restaurant app (not Swiggy/Zomato), **the restaurant collects & remits GST themselves**
- App must show **GST breakup on every order invoice/receipt**

#### Privacy Policy & Terms of Service
- **Mandatory** under India's IT Act 2000 + SPDI Rules 2011 — app collects user name, phone, address
- **Consumer Protection (E-Commerce) Rules 2020**: must display business name, address, contact, return/refund policy in app
- **Grievance Officer**: Must appoint one and display their name + email in the app — legally required in India

---

### 2. Technical Architecture — Best Practices

#### Frontend (React.js)
- Use **React Query (TanStack Query)** for data fetching & caching — standard for food ordering apps
- API versioning: `/api/v1/orders`, `/api/v1/menu`
- Store JWT in **httpOnly cookies** — NOT localStorage (vulnerable to XSS attacks)
- Use short-lived access tokens (15 min) + long-lived refresh tokens (7 days)

#### Backend (Node.js + Express)
- Use **connection pooling** (pg-pool) for PostgreSQL — critical for concurrent orders
- Use `helmet.js` for security headers (one line, prevents XSS/CSRF)
- Use `express-rate-limit` to prevent abuse (e.g. 5 orders/min per IP)
- Use HTTPS everywhere — **Let's Encrypt (free SSL)**

#### Real-time Order Status
- **Socket.io (WebSockets)** — best choice for order status updates
  - Customer sees live status updates
  - Owner dashboard gets new order alerts
  - Handles reconnection automatically
- Alternative (simpler): **Server-Sent Events (SSE)** — one-way, lighter than WebSockets

#### Database Schema (Core Tables)
```
categories  (id, name, display_order, is_active)
menu_items  (id, category_id, name, description, price, image_url, is_veg, is_available, spice_level)
orders      (id, user_id, status, total_amount, delivery_method, created_at)
order_items (id, order_id, menu_item_id, quantity, price)
users       (id, phone, name, email, created_at)
addresses   (id, user_id, label, full_address, lat, lng)
```

---

### 3. Payments — Razorpay

#### Supported Methods ✅
- UPI (GPay, PhonePe, Paytm, BHIM)
- Cards (Visa, Mastercard, RuPay, Amex)
- Net Banking, Wallets, EMI
- **COD**: Razorpay does NOT handle COD — handled operationally by restaurant and marked in system

#### Pricing
- Setup fee: ₹0
- Annual fee: ₹0
- Transaction fee: **2% per transaction** + 18% GST on that fee
- Refund fee: ₹0

#### KYC Documents Required (collect before go-live)
- Business PAN card
- GST registration certificate
- Bank account details (cancelled cheque or bank statement)
- Owner Aadhaar/PAN
- Shop & Establishment Act certificate
- Business address proof

---

### 4. Firebase

#### Firebase Auth — Phone OTP
- Phone OTP works in India ✅
- Phone OTP requires **Blaze (pay-as-you-go) plan** — costs ~**₹0.07–0.09 per SMS OTP**
- For ~100 new users/month ≈ ₹7–9 cost — very affordable
- Everything else stays effectively free

#### Firebase Cloud Messaging (FCM)
- Completely **free, no limits** — even on free Spark plan
- Use for: order status notifications to customers + new order alerts to owner

---

### 5. Google Maps API

#### Cost
- **$200 free credit/month** (≈ ₹16,700) — small restaurant app will NOT exceed this
- Effectively **free** for this scale

#### Important: Legacy API Deprecation
- Old Distance Matrix API is being **deprecated October 2026**
- Use **Routes API** instead for delivery distance checks

#### Cost-saving Alternatives
- **20KM radius check**: Use **Haversine formula** on server (pure math, zero API cost)
- **Delivery map display**: Use **Leaflet.js + OpenStreetMap** (completely free, open-source) instead of Google Maps

---

### 6. Delivery Integration

| Service | Status | Notes |
|---|---|---|
| **Dunzo** | ❌ Shut down | Pivoted to B2B/Blinkit in 2024 — do NOT use |
| **Swiggy Genie** | ❌ No API | No public API for third-party integration |
| **Porter Business** | ✅ Available | Has Business API — per-delivery pricing based on distance |
| **Danzo (local)** | Confirm | If local Vijayawada service, integrate via phone/WhatsApp initially |

#### Recommendation
- **Phase 1**: Manual delivery (restaurant's own staff) + self-pickup only
- **Phase 2**: Integrate Porter Business API once app is stable

---

### 7. Performance & Security

#### Menu Images
- Store on **Cloudinary** (free tier: 25GB) — auto-serves WebP, handles resizing
- Lazy load all menu images
- Keep each image under **200KB**

#### Security Checklist
- [ ] HTTPS everywhere (Let's Encrypt — free)
- [ ] `helmet.js` for security headers
- [ ] `express-rate-limit` on API routes
- [ ] JWT in httpOnly cookies (not localStorage)
- [ ] Verify **Razorpay webhook signatures** server-side before marking order as paid
- [ ] Never store card data — Razorpay's hosted checkout handles PCI compliance

---

### Pre-Development Action Items (Must Do Before Launch)

| Item | Action |
|---|---|
| FSSAI License | Confirm restaurant's license is active; display number in app footer |
| GST Registration | Restaurant must be GST-registered; show GST breakup in invoices |
| Privacy Policy | Draft and add to app before launch |
| Grievance Officer | Appoint one, display name + email in app (legally required) |
| Razorpay KYC | Register at razorpay.com and complete all KYC documents |
| Firebase Blaze Plan | Upgrade to Blaze plan for Phone OTP (still near-free) |
| Google Maps | Use Routes API (not deprecated Distance Matrix API) |
| Delivery Partner | Start with manual delivery; integrate Porter API in Phase 2 |
| SSL Certificate | Set up HTTPS before launch (Let's Encrypt — free) |

---

### Open Questions (Still to Decide)

| Question | Status |
|---|---|
| ~~User login method~~ | ✅ **Mobile Number (OTP) — primary key in backend. Email is optional (profile only, not used for login). No Google Sign-in.** |
| ~~COD (Cash on Delivery)~~ | ✅ **Not applicable — online payment only for all orders** |
| ~~Minimum order value~~ | ✅ **₹200 minimum order value** |
| ~~Order cancellation policy~~ | ✅ **4-minute cancellation window from order placed (countdown timer shown to user). Within 4 min = full refund. After 4 min = no cancellation, no refund.** |
| ~~App icon & splash screen~~ | ✅ **Use the rooster logo as-is — golden circular badge with rooster, dark background** |
| Loyalty/Rewards design | Parked — decide later |
| Real-time tracking with live map | Parked — decide later |
| Onboarding / First Time Open flow | Parked — design after app is built, see how it looks first |
| Phase 2 Owner App scope | Decide before Phase 2 |

---

## App Flow — Customer Journey

### Screen 1: Splash & Login
```
Splash Screen (Rooster logo + tagline)
    ↓
Enter Mobile Number → OTP sent → Enter OTP → Verified
    ↓
Enter Name + optional Email
    ↓
Allow Location Permission
    ↓
Home Screen
```
> **Note:** Onboarding/first-time open design is parked — will design after app is built.

---

### Screen 2: Home Screen
```
Header: Logo + Restaurant Name + Working Hours
    ↓
Banner: Current Offers / Specials
    ↓
Quick Categories (Biryani, Starters, North Indian...)
    ↓
Popular Dishes
    ↓
Full Menu (Browse All)
```
- Restaurant **closed** → banner shows "Opens at 12:30 PM", ordering disabled
- Restaurant **open** → full ordering enabled

---

### Screen 3: Menu
```
Menu Screen
├── Left: Categories (Soups, Starters, Biryani...)
└── Right: Items with photo, name, price, Veg/Non-Veg badge, Spice level
        ↓
    Tap item → Item Detail (photo, description, special instructions field)
        ↓
    ADD to Cart → quantity +/−
```
- Search bar to find dish by name
- Filter by Veg / Non-Veg / Spice level
- Sold out items shown as greyed out

---

### Screen 4: Cart
```
Sticky Cart bar always visible at bottom (X items • ₹XXX)
    ↓
Tap Cart → Cart Screen
    ↓
Review items, quantities, special instructions
    ↓
Minimum order check (must be ₹200+, else checkout blocked)
    ↓
Choose Delivery Method:
    ├── Self Pickup (come to restaurant)
    ├── Restaurant Delivery
    └── Third-party (Danzo / local service)
        ↓
    If delivery → Enter / Select delivery address
    (20KM radius check — if outside, show error and block)
        ↓
    Schedule: Order Now OR Pick Date/Time (next 7 days, within working hours only)
        ↓
    Proceed to Payment
```

---

### Screen 5: Payment
```
Order Summary (items + GST breakup + delivery charge + total)
    ↓
Pay via Razorpay:
    ├── UPI (GPay, PhonePe, Paytm, BHIM)
    ├── Card (Visa, Mastercard, RuPay)
    └── Net Banking / Wallet
        ↓
    Payment Success → Order Placed
```
- No COD — online payment only
- GST breakup shown clearly on summary

---

### Screen 6: Order Tracking
```
Order Placed Confirmation Screen
    ↓
4-minute cancellation countdown timer (prominent, visible)
    ↓
Order Status Steps:
    ✅ Order Confirmed
    🍳 Preparing Your Food
    🛵 Out for Delivery  (or "Ready for Pickup" if self pickup)
    ✅ Delivered
    ↓
Push notification sent at each status change
```
- After 4 minutes → cancel button disappears
- Cancel within 4 min → full refund via Razorpay

---

### Screen 7: Post-Delivery (Review)
```
"How was your order?" prompt
    ↓
Rate 1–5 stars
    ↓
Write review (optional)
    ↓
Loyalty/Rewards stamp added (design TBD)
```

---

### Screen 8: User Profile
```
Profile Screen:
├── Name, Mobile, Email (optional)
├── Saved Addresses (Home / Work / Other)
├── Order History → tap any past order → Reorder in one tap
├── Favourite Dishes
├── Loyalty/Rewards (design TBD)
└── Logout
```

---

### Restaurant Side — Petpooja Integration
```
Customer places order on our app
    ↓
Our backend pushes order to Petpooja POS
    ↓
Restaurant staff sees new order on same screen as Swiggy/Zomato orders
    ↓
Staff accepts order → starts preparing → updates status
    ↓
Customer gets push notification at each status change (via FCM)
```

---

### Edge Cases
| Scenario | Behaviour |
|---|---|
| Restaurant is closed | Ordering disabled, shows next opening time |
| Address outside 20KM | Error shown, cannot proceed to checkout |
| Order total below ₹200 | Checkout blocked, minimum amount shown |
| Cancel within 4 min | Full refund initiated via Razorpay |
| Cancel after 4 min | Cancel button gone, no refund |
| Scheduled order outside working hours | Time slot blocked, cannot select |

---

## Activity Log

### 2026-12-29
- Project work log initialized
- Requirements gathered: app type, target users, features, tech stack, delivery, branding
- Researched Swiggy & Zomato user flows and UI patterns
- Scraped actual menu from Zomato — 94 items across 12 categories
- Found restaurant branding: rooster logo, Red/Black/Gold colors, taglines
- Completed pre-development research: legal, tech, payments, Firebase, Maps, delivery, security
- Finalised all key decisions: login method, COD, minimum order, cancellation policy, app icon
- Documented complete app flow — all 8 screens + Petpooja integration + edge cases

---
