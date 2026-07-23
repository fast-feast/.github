<div align="center">
  <br />
 
  <img src="https://res.cloudinary.com/gdlprfjm/image/upload/v1784800546/copy_of_fastfeast-favicon-512_thxgkx.png" alt="brand-logo" />
  <h1> Fast Feast</h1>
  <p><strong>Smart Canteen Food Ordering Platform — Skip the Queue, Not the Flavor</strong></p>
  <br />
  <p>
    <img src="https://img.shields.io/badge/React-19-149eca?logo=react" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Node.js-20-339933?logo=node.js" alt="Node.js 20" />
    <img src="https://img.shields.io/badge/Express-4.21-000000?logo=express" alt="Express 4.21" />
    <img src="https://img.shields.io/badge/MongoDB-8.9-47A248?logo=mongodb" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer" alt="Framer Motion" />
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" />
    <img src="https://img.shields.io/badge/coverage-90%25-brightgreen" alt="Coverage 90%" />
    <img src="https://img.shields.io/badge/deployed-Vercel-000000?logo=vercel" alt="Deployed on Vercel" />
  </p>
  <br />
  <p>
    <strong>🔗 Live App:</strong> <a href="https://frontend-fastfeast.vercel.app">frontend-fastfeast.vercel.app</a>
  </p>
  <br />
</div>

---

## 📋 Table of Contents

1. [Project Overview](#-overview)
2. [Repositories](#-repositories)
3. [Frontend — `fast-feast-frontend`](#-frontend)
   - [Features](#frontend-features)
   - [Tech Stack](#frontend-tech-stack)
   - [Screen Map](#screen-map)
   - [Component Inventory](#component-inventory)
   - [Design System](#-design-system)
   - [Architecture](#frontend-architecture)
   - [Project Structure](#frontend-project-structure)
   - [Getting Started](#frontend-getting-started)
   - [Backend Integration](#backend-integration)
4. [Backend — `fast-feast-backend`](#-backend)
   - [Features](#backend-features)
   - [Tech Stack](#backend-tech-stack)
   - [Architecture](#backend-architecture)
   - [API Reference](#api-reference)
   - [Authentication](#-authentication)
   - [Database Schema](#-database-schema)
   - [Project Structure](#backend-project-structure)
   - [Getting Started](#backend-getting-started)
   - [Testing](#-testing)
   - [Security](#-security)
5. [Developer Tooling & Workflow](#-developer-tooling--workflow)
6. [Quick Start](#-quick-start)
7. [License](#-license)

---

## 📋 Overview

**Fast Feast** is a full-stack campus canteen food ordering platform that lets students browse menus, pre-order from their favorite canteens, pay digitally, skip queues, and track orders in real-time. Built with a dark, glassmorphic UI and fluid micro-interactions, it delivers a native-app experience in the browser.

### 🎯 The Problem

Campus canteens are crowded during lunch and break hours. Students waste 15–20 minutes waiting in line, often missing their preferred dishes when they finally reach the counter.

### ✅ The Solution

Fast Feast digitizes the entire ordering workflow: browse canteens and menus → customize and add to cart → pay via UPI or wallet → receive a pick-up token → track order status live → collect without queuing.

---

## 📦 Repositories

This organization maintains **two separate repositories** that work together:


| Repository | Description | Primary Stack | Live URL |
|------------|-------------|---------------|----------|
| **fast-feast-frontend** | React SPA — the user-facing app | React 19, Vite 7, Tailwind CSS 3.4, Framer Motion 12 | [🔗 frontend-fastfeast.vercel.app](https://frontend-fastfeast.vercel.app) |
| **fast-feast-backend** | REST API — the server & data layer | Node.js 20, Express 4.21, MongoDB 8.9, Mongoose | — |

---

# 🎨 Frontend

<a id="frontend-features"></a>
## Features

### User Experience

| Feature | Description |
|---------|-------------|
| **Onboarding & Auth** | 3-step swipeable carousel, mobile OTP login via backend API, profile persistence with JWT |
| **Smart Home Feed** | Time-of-day greeting ("Good morning, John"), trending items carousel, fastest-to-prepare section, canteen discovery cards with rush indicators (low/medium/high) |
| **Canteen Discovery** | Scroll-snap horizontal carousel with banner images, star ratings, rush level dots, tags, and wait time |
| **Menu Browsing** | Category tabs with spring-animated underline, search with focus glow, veg/non-veg leaf indicators, stock status badges, add-to-cart with morph-to-stepper animation |
| **Smart Food Assistant** | In-app chatbot that understands natural language queries like "Best under ₹100", "Fast vegetarian", "What is trending?" — returns clickable food cards with one-tap add-to-cart |
| **Cart Management** | Quantity stepper with long-press continuous increment, spice level customization, special notes, swipe-to-delete, bill breakdown (subtotal + GST 5% + platform fee ₹5 — discount ₹20) |
| **Bill Breakdown** | Real-time calculation: item total → GST → platform fee → discount (on orders > ₹200) → final total. Suggested combos from "Frequently Bought Together" |
| **Checkout & Payment** | UPI, Wallet, Pay-at-Counter options with selection states, wallet balance display, confetti celebration on success |
| **Order Token & QR** | 3D CSS perspective cylinder animates token digits on reveal, QR code for counter scan, animated progress ring |
| **Live Order Tracking** | 3-step animated status timeline (Received → Preparing → Ready), typewriter text effect for status updates, queue position bar, live progress ring |
| **Order History** | Active/Past tabs, expandable accordion with full breakdown (items, GST, fees, discount), one-tap reorder |
| **Group Orders** | Shared cart with live participant avatars (overlapping circles), invite link sharing, combined bill, lock & pay flow |
| **Offers & Rewards** | Streak tracking with animated flame counter, daily deals carousel, mystery reward box with shake→burst→reveal animation, coupon codes with claim flow |
| **User Profile** | Avatar with initials, wallet balance card, stats grid (orders count, total saved, streak days), settings panel (notifications, payment methods, addresses, language, help, about) |

### Staff & Admin Dashboards

| Feature | Description |
|---------|-------------|
| **Canteen Dashboard** | Real-time order inflow stats (new / preparing / ready / today), live load meter, accept/reject/mark-ready actions, pause new orders toggle, group order indicators, filterable order list |
| **Admin Panel** | KPI cards (total users, orders, revenue, canteens), revenue bar chart (SVG/CSS), canteen management table with quick actions, activity feed, revenue trend indicators |

<a id="frontend-tech-stack"></a>
## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Framework** | React | 19.2 |
| **Language** | TypeScript | 5.9 |
| **Build Tool** | Vite | 7.2 |
| **Routing** | HashRouter with `AnimatePresence` transitions | react-router-dom 7.17 |
| **Styling** | Tailwind CSS | 3.4 |
| **Animations** | Framer Motion | 12.40 |
| **Icons** | Lucide React | 0.562 |
| **Charts** | Custom SVG/CSS (no heavy library) | — |
| **QR Codes** | qrcode.react | 4.2 |
| **Confetti** | canvas-confetti | 1.9 |
| **Counters** | react-countup | 6.5 |
| **HTTP** | Axios | 1.18 |
| **State** | React Context + useReducer | — |
| **UI Primitives** | shadcn/ui (40+ components) | Latest |
| **Form Validation** | React Hook Form + Zod | 7.70 / 4.3 |

<a id="screen-map"></a>
## Screen Map (15 Routes)

| Route | Screen | Auth Required |
|-------|--------|:---:|
| Splash | Logo + load check | ❌ |
| Onboarding | 3-step swipeable carousel | ❌ |
| Login | Mobile OTP authentication | ❌ |
| Home | Canteens, trending items, filters | ✅ |
| Canteen Detail | Menu by category with search | ✅ |
| Cart | Items, combos, bill breakdown | ✅ |
| Payment | UPI / Wallet / Pay-at-Counter | ✅ |
| Order Success | 3D spinning token + QR + confetti | ✅ |
| Order Tracking | Live status timeline + progress ring | ✅ |
| Orders | Active / Past order history | ✅ |
| Group Order | Shared cart with friends | ✅ |
| Offers | Deals, streak tracking, mystery box | ✅ |
| Profile | Wallet, stats, settings, logout | ✅ |
| Canteen Dashboard | Order management (staff view) | ✅ |
| Admin Panel | KPI dashboard + canteen management | ✅ |

<a id="component-inventory"></a>
## Key Frontend Components

| Component | Description |
|-----------|------------|
| **BottomNav** | 5-tab glassmorphic nav bar (Home, Orders, Offers, Group, Profile) with spring-scale active indicators and animated tab underline |
| **StickyCartBar** | Floating cart bar slides up/down based on cart state, shows item count + total + "View Cart" CTA |
| **GeminiAssistant** | In-app food recommendation chatbot with item cards and quick-add buttons. Supports natural language queries |
| **FloatingFoodParticles** | Ambient animated food emoji background particles using pure CSS keyframes |
| **Toast** | Imperative notification system (success/warning/error) with auto-dismiss and swipe-to-dismiss |
| **GlassCard** | Reusable glassmorphic card with backdrop-blur and hover border/shadow transitions |
| **QuantityStepper** | Long-press continuous increment stepper using setInterval for smooth interaction |
| **AnimatedProgressRing** | SVG stroke-dashoffset progress indicator animated with Framer Motion |
| **CanteenCard** | Banner card with gradient overlay, rush indicator dots, hover lift effect |
| **FoodItemCard** | Menu item with image, meta info, and add-to-cart / quantity stepper toggle |
| **SearchBar** | Search input with focus gradient glow and debounced onChange callback |
| **SkeletonLoader** | Shimmer gradient sweep animation for loading states |

---

<a id="design-system"></a>
## 🎨 Design System

### Theme Palette

| Token | Hex Value | Usage |
|-------|-----------|-------|
| `page` | `#0D060A` | Deep wine velvet base background |
| `card` | `#1A0D12` | Glassmorphic card surfaces |
| `card-elevated` | `#241014` | Elevated card surfaces |
| `card-highlight` | `#321A24` | Hover/active card states |
| `text-primary` | `#FFFFFF` | Primary text |
| `text-secondary` | `#C4A8B8` | Secondary text |
| `text-muted` | `#8A6A78` | Muted/sublabel text |
| `text-accent` | `#D94A5A` | Primary accent (food gradient) |
| `rush-low` | `#10B981` | Low rush indicator |
| `rush-medium` | `#F59E0B` | Medium rush indicator |
| `rush-high` | `#FF3B3B` | High rush indicator |

### Glassmorphism

All cards and surfaces use `backdrop-filter: blur()` with semi-transparent backgrounds layered over a dark textured base. The base background includes:
- Deep wine velvet gradient (182° from `#12080D` to `#080306`)
- Radial glows at top and bottom
- Micro texture grid (1px lines at 48px intervals with 0.3-0.6% opacity)

### Animation Inventory (20+ Animations)

| Animation | Technology | Complexity |
|-----------|-----------|:----------:|
| Page transitions (slide+fade push/pop) | Framer Motion `AnimatePresence` | Medium |
| Spring button press | `whileTap={{ scale: 0.97 }}` | Low |
| Onboarding card swipe | Framer Motion `drag="x"` | High |
| 3D Token Spinner | CSS `perspective` + `rotateX` keyframes | High |
| Confetti celebration | canvas-confetti | Low |
| Status timeline connector draw | Framer Motion SVG `pathLength` | Medium |
| Typewriter status text | Custom setInterval per character | Low |
| Animated progress ring | Framer Motion SVG circle | Low |
| Floating food particles | Pure CSS keyframes (no JS) | Low |
| Add-to-cart morph | Framer Motion `layout` | Medium |
| Swipe-to-delete | Framer Motion `drag="x"` | Medium |
| Parallax banner | `useScroll` + `useTransform` | Low |
| Mystery box shake→burst | Framer Motion sequence | Medium |
| Revenue bar chart grow | Framer Motion height stagger | Low |
| Active tab underline spring | Framer Motion `layoutId` | Low |
| Staggered card entrances | Parent `staggerChildren: 0.06` | Low |
| Skeleton shimmer | CSS background-position animation | Low |

<a id="frontend-architecture"></a>
## Architecture

### Routing

The app uses a custom `useScreenTransition` hook that wraps navigation to track direction (push/pop/modal). This drives `AnimatePresence` exit animations:
- **Push** → slide from right
- **Pop** → slide to right (back navigation)
- **Modal** → slide up from bottom

### State Management

**No external state library.** React Context with `useReducer` is sufficient for this complexity:
- **AppContext** — screen state, active tab, toast queue, cart operations, order tracking, user session
- **Cart persistence** — localStorage via `useEffect`
- **Order tracking** — `setInterval` polling simulation (10s tick advances status through pipeline)

### API Service Layer

All backend communication flows through `src/services/api.ts`:
- Centralized Axios instance with base URL from `VITE_API_URL`
- Automatic JWT token injection via request interceptor
- 401 response interceptor that clears auth state
- Typed helpers: `get<T>()`, `post<T>()`, `patch<T>()`, `del<T>()`
- Error extraction utility

Each domain (auth, canteens, menu, orders, offers, users) has its own service file with DTO normalization functions that convert MongoDB `_id` → frontend `id`.

---

<a id="frontend-project-structure"></a>
## Project Structure

```
src/
├── App.tsx                          # Root: AppProvider + AnimatePresence router
├── App.css                          # Legacy styles
├── index.css                        # Tailwind directives + global styles + theme
├── main.tsx                         # ReactDOM entry point
│
├── components/                      # Shared/reusable UI components
│   ├── BottomNav.tsx                # 5-tab glassmorphic navigation bar
│   ├── StickyCartBar.tsx            # Floating cart summary bar
│   ├── GeminiAssistant.tsx          # Food recommendation chatbot
│   ├── FloatingFoodParticles.tsx    # Ambient animated food emoji particles
│   ├── Toast.tsx                    # Imperative toast notification
│   └── ui/                          # 40+ shadcn/ui primitives (Radix-based)
│       ├── button.tsx, card.tsx, dialog.tsx, input.tsx, ...
│       ├── tabs.tsx, tooltip.tsx, toggle.tsx, switch.tsx, ...
│       └── spinner.tsx, skeleton.tsx, sonner.tsx, ...
│
├── screens/                         # 15 page-level screen components
│   ├── SplashScreen.tsx             # Logo + CSS loader + auth check
│   ├── OnboardingScreen.tsx         # 3-step swipeable carousel
│   ├── LoginScreen.tsx              # Mobile OTP login form
│   ├── HomeScreen.tsx               # Canteens carousel + trending + fastest
│   ├── CanteenDetailScreen.tsx      # Menu grouped by category + search
│   ├── CartScreen.tsx               # Items + combos + bill breakdown
│   ├── PaymentScreen.tsx            # Payment method selection + pay
│   ├── OrderSuccessScreen.tsx       # 3D token + QR + confetti
│   ├── OrderTrackingScreen.tsx      # Live status timeline
│   ├── OrdersScreen.tsx             # Active/past order history
│   ├── GroupOrderScreen.tsx         # Shared cart with participants
│   ├── OffersScreen.tsx             # Deals + streak + mystery box
│   ├── ProfileScreen.tsx            # Wallet + stats + settings
│   ├── CanteenDashboardScreen.tsx   # Staff order management
│   └── AdminScreen.tsx              # KPI dashboard + management
│
├── hooks/
│   ├── useAppContext.tsx            # Global state: reducer, context, provider
│   └── use-mobile.ts                # Responsive breakpoint detection
│
├── services/                        # API client layer (Axios)
│   ├── api.ts                       # Core client: interceptors, typed helpers
│   ├── auth.ts                      # Register, login, OTP, profile
│   ├── canteens.ts                  # CRUD + menu fetch
│   ├── menu.ts                      # CRUD + trending/fast queries
│   ├── offers.ts                    # Offers + coupons CRUD + validation
│   ├── orders.ts                    # Place, list, track, cancel
│   └── users.ts                     # Profile, wallet, admin stats
│
├── types/
│   └── index.ts                     # Canteen, MenuItem, CartItem, Order, Offer,
│                                     UserProfile, DashboardOrder, ScreenName, TabName
│
├── data/
│   └── mockData.ts                  # Full offline dataset (4 canteens, 30+ items, orders)
│
└── assets/                          # Static images
    └── *.png
```

<a id="frontend-getting-started"></a>
## Getting Started

> **🔗 Live App:** [https://frontend-fastfeast.vercel.app](https://frontend-fastfeast.vercel.app) — Try the deployed version now!

```bash
git clone https://github.com/your-org/fast-feast-frontend.git
cd fast-feast-frontend
npm install
npm run dev    # → http://localhost:3000
```

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | `/api` | Backend API base URL |

---

<a id="backend-integration"></a>
## Backend Integration Reference

The frontend expects the backend API at these endpoints:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/auth/register` | User registration |
| POST | `/auth/login` | Email/password login |
| POST | `/auth/otp/send` | Send OTP to phone |
| POST | `/auth/otp/verify` | Verify OTP |
| GET | `/auth/me` | Current user profile |
| PATCH | `/auth/profile` | Update profile |
| GET | `/canteens` | List canteens |
| GET | `/canteens/:id` | Get canteen details |
| GET | `/canteens/:id/menu` | Get canteen with menu |
| GET | `/menu` | List menu items |
| GET | `/menu/trending` | Trending items |
| GET | `/menu/fast` | Fastest items |
| GET | `/menu/canteen/:canteenId` | Menu by canteen |
| POST | `/orders` | Place order |
| GET | `/orders` | User's orders |
| GET | `/orders/active` | Active orders |
| GET | `/offers` | Active offers |
| POST | `/offers/claim/:code` | Claim offer |
| GET | `/offers/coupons` | List coupons |
| GET | `/offers/coupons/validate/:code` | Validate coupon |
| GET | `/users/profile` | Profile with stats |
| POST | `/users/wallet` | Add wallet balance |
| POST | `/chat` | Food assistant chat |
| GET | `/users/admin/stats` | Admin dashboard stats |

---

# 🔧 Backend

<a id="backend-features"></a>
## Features

| Category | Capabilities |
|----------|---------------|
| **🔐 Authentication** | Email/password registration & login, mobile OTP verification flow, JWT token generation with role-based payload, bcrypt password hashing (salt rounds: 12) |
| **👤 User Management** | Profile CRUD, wallet balance (default ₹120), order streak tracking, total orders/saved statistics |
| **🏪 Canteen Management** | Full CRUD with text search, tag filtering, rating system, rush-level tracking (low/medium/high), paginated listing |
| **📋 Menu Management** | Per-canteen menu with categories, veg/non-veg indicators, spice levels, customization options (single/multi select), trending & fast-prep flags, stock tracking |
| **🛒 Order Processing** | Complete pricing engine (subtotal → GST 5% → platform fee ₹5 → discount), queue position calculation, order token generation (A-XXX format), validated state machine (received → preparing → ready → completed/cancelled) |
| **🏷️ Offers & Coupons** | Offer CRUD with claim tracking, coupon CRUD with percentage/fixed discount types, min-order validation, usage limits, expiration dates |
| **🤖 Smart Assistant** | Natural language keyword extraction for budget filtering (`under ₹100`), dietary preferences (`veg`/`non-veg`), speed (`fast`/`quick`), categories (`coffee`/`dessert`/`breakfast`), trending detection |
| **📊 Admin Analytics** | Dashboard stats: total users, orders, revenue, canteens, recent orders with populated user/canteen references |
| **🛡️ Security** | Helmet security headers, CORS configuration, rate limiting (100 requests/15 min per IP), input validation (Zod), noSQL injection prevention (Mongoose) |
| **✅ Graceful Shutdown** | SIGTERM/SIGINT handlers with 10s force-exit timeout, unhandled rejection/exception logging |

<a id="backend-tech-stack"></a>
## Tech Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Runtime** | Node.js | 20+ | JavaScript runtime |
| **Framework** | Express | 4.21.2 | HTTP server & routing |
| **Language** | TypeScript | 5.7.3 | Type safety |
| **Database** | MongoDB + Mongoose | 8.9.5 | Document database & ODM |
| **Auth** | jsonwebtoken + bcryptjs | 9.0.2 / 2.4.3 | JWT tokens & password hashing |
| **Validation** | Zod | 3.24.1 | Schema validation |
| **Security** | Helmet + cors + express-rate-limit | 8.0.0 / 2.8.5 / 7.5.0 | HTTP headers, CORS, rate limiting |
| **Logging** | Morgan | 1.10.0 | HTTP request logging |
| **Dev** | Nodemon + tsx | 3.1.9 / 4.19.2 | Hot reload & TS execution |
| **Testing** | Jest + Supertest + mongodb-memory-server | 30.x / 7.2.2 / 11.2.0 | Unit & integration tests |

<a id="backend-architecture"></a>
## Architecture

### Application Pipeline

```
HTTP Request
  → Helmet (security headers)
  → CORS (cross-origin)
  → Rate Limiter (100 req/15min per IP)
  → Body Parser (JSON + URL-encoded, 10mb)
  → Morgan (request logging)
  → Router
    → Public Routes (no auth)
    → Protected Routes (authenticate middleware)
      → Admin Routes (requireAdmin middleware)
      → Owner Routes (requireCanteenOwner middleware)
  → Controller (business logic + Zod validation)
  → Model (Mongoose CRUD)
  → ApiResponse.success() / ApiResponse.paginated()
  → JSON Response
  → Error Handler (ApiError, ZodError, MongoError → JSON)
```

### Middleware Stack

| Middleware | When | Description |
|-----------|------|-------------|
| `authenticate` | Before protected routes | Verifies JWT from `Authorization: Bearer <token>` header. Attaches full user document to `req.user` |
| `optionalAuth` | When auth is optional | Same as authenticate but silently ignores missing/invalid tokens |
| `requireAdmin` | After authenticate | Checks `req.user.isAdmin === true`, throws 403 otherwise |
| `requireCanteenOwner` | After authenticate | Checks `req.user.isCanteenOwner \|\| req.user.isAdmin`, throws 403 otherwise |
| `errorHandler` | End of pipeline | Routes errors to appropriate HTTP status codes |

### Error Handling Strategy

| Error Type | Status | Behavior |
|-----------|:------:|----------|
| `ApiError` | Custom (400-500) | Returns `{ success: false, message, stack (dev only) }` |
| Mongoose `ValidationError` | 400 | Returns all field validation messages |
| Mongoose `CastError` | 400 | Returns `"Invalid {field}: {value}"` |
| Zod `ZodError` | 400 | Returns field-level validation messages |
| MongoDB duplicate key (11000) | 409 | Returns `"Duplicate value for {field}"` |
| Unknown errors | 500 | Generic in production, full detail in dev |

### API Response Format

**Success:**
```json
{ "success": true, "data": { ... }, "message": "optional message" }
```

**Paginated:**
```json
{ "success": true, "data": [...], "meta": { "page": 1, "limit": 20, "total": 100, "totalPages": 5, "hasMore": true } }
```

**Error:**
```json
{ "success": false, "message": "Error description", "errors": ["field errors"], "stack": "dev only" }
```

<a id="api-reference"></a>
## API Reference

### Health
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Server status, timestamp, uptime |

### Authentication — `/api/auth`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| POST | `/register` | ❌ | Create account: `{ name, email, phone, password }` |
| POST | `/login` | ❌ | Login: `{ email, password }` → JWT token |
| POST | `/otp/send` | ❌ | Send OTP: `{ phone }` (dev: always `123456`) |
| POST | `/otp/verify` | ❌ | Verify OTP: `{ phone, otp, name? }` → auto-register |
| GET | `/me` | ✅ | Get current user profile |
| PATCH | `/profile` | ✅ | Update name/phone |

### Canteens — `/api/canteens`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| GET | `/` | ❌ | List: `?page=&limit=&search=&tag=&sort=&order=` |
| GET | `/:id` | ❌ | Get single canteen |
| GET | `/:id/menu` | ❌ | Get canteen with menu items |
| POST | `/` | ✅ | Create canteen (Admin/Owner) |
| PATCH | `/:id` | ✅ | Update canteen |
| DELETE | `/:id` | ✅ | Soft-delete (Admin only) |
| GET | `/:id/dashboard` | ✅ | Dashboard stats |

### Menu — `/api/menu`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| GET | `/` | ❌ | List: `?canteenId=&category=&isVeg=&search=&sort=` |
| GET | `/trending` | ❌ | Trending items |
| GET | `/fast` | ❌ | Fastest-prep items |
| GET | `/canteen/:canteenId` | ❌ | Menu grouped by category |
| GET | `/:id` | ❌ | Get single item |
| POST | `/` | ✅ | Create item |
| PATCH | `/:id` | ✅ | Update item |
| DELETE | `/:id` | ✅ | Hard delete |

### Orders — `/api/orders`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| POST | `/` | ✅ | Place order: `{ canteenId, items[{menuItemId, quantity}], paymentMethod }` |
| GET | `/` | ✅ | List user's orders: `?page=&limit=&status=` |
| GET | `/active` | ✅ | Active orders (received/preparing/ready) |
| GET | `/canteen/:canteenId` | ✅ | Orders by canteen (Admin/Owner) |
| GET | `/:id` | ✅ | Get single order |
| PATCH | `/:id/status` | ✅ | Update status (validated state machine) |
| PATCH | `/:id/cancel` | ✅ | Cancel (only if "received") |

### Offers — `/api/offers`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| GET | `/` | ❌ | List active offers |
| POST | `/claim/:code` | ✅ | Claim offer by code |
| POST | `/` | ✅ | Create offer (Admin) |
| PATCH | `/:id` | ✅ | Update offer |
| DELETE | `/:id` | ✅ | Soft-delete offer |
| GET | `/coupons` | ❌ | List active coupons |
| POST | `/coupons` | ✅ | Create coupon (Admin) |
| GET | `/coupons/validate/:code` | ✅ | Validate coupon: `?orderValue=` |

### Users — `/api/users`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| GET | `/profile` | ✅ | Profile + aggregated order stats |
| PATCH | `/profile` | ✅ | Update name/email/phone |
| POST | `/wallet` | ✅ | Add wallet balance: `{ amount }` |
| GET | `/orders` | ✅ | User's orders (paginated) |
| GET | `/admin/users` | ✅ | List all users (Admin): `?search=` |
| GET | `/admin/stats` | ✅ | Dashboard stats (Admin) |

### Chat — `/api/chat`
| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| POST | `/` | ❌ | Send message → keyword extraction → menu search → recommendations |

**How the Chat Assistant Works:**
1. Receives natural language message (max 500 chars)
2. Extracts keywords: budget, dietary preference, speed, category, trending
3. Searches for specific food items by name first
4. Falls back to MongoDB query with extracted filters
5. Returns up to 5 recommendations with name, price, canteen name, prep time, stock status

<a id="authentication"></a>
## 🔐 Authentication

### Token Payload
```json
{ "userId": "...", "email": "...", "role": "user | admin | canteen_owner" }
```

### Role Matrix

| Role | `isAdmin` | `isCanteenOwner` | Can |
|------|:---------:|:----------------:|-----|
| **User** | false | false | Place orders, view own orders, manage profile |
| **Canteen Owner** | false | true | Manage canteen, view incoming orders |
| **Admin** | true | * | Full access: canteens, menu, offers, users, analytics |

### Usage
```bash
# Authenticate
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"yourpassword"}'

# Use token
curl http://localhost:5000/api/orders \
  -H "Authorization: Bearer <your-jwt-token>"
```

<a id="database-schema"></a>
## 🗄️ Database Schema

### User
| Field | Type | Details |
|-------|------|---------|
| name | String | 2-50 chars, required |
| email | String | Unique, lowercase, required |
| phone | String | Unique, Indian format `(+91)XXXXXXXXXX`, required |
| password | String | bcrypt hashed (salt 12), `select: false` |
| walletBalance | Number | Default: 120 |
| streakDays | Number | Default: 0 |
| totalOrders | Number | Default: 0 |
| totalSaved | Number | Default: 0 |
| isAdmin | Boolean | Default: false |
| isCanteenOwner | Boolean | Default: false |
| canteenId | ObjectId | Ref: Canteen (for owners) |

### Canteen
| Field | Type | Details |
|-------|------|---------|
| name | String | Required, max 100 |
| description | String | Max 500 |
| rating | Number | 0-5, default: 0 |
| ratingCount | Number | Default: 0 |
| tags | String[] | e.g. ["Fast", "Popular"] |
| rushLevel | Enum | `low` / `medium` / `high` |
| avgWaitTime | String | e.g. "5 min" |
| bannerImage | String | Required, URL |
| categories | String[] | Menu category filters |
| isActive | Boolean | Default: true (soft delete) |
| ownerId | ObjectId | Ref: User |

### MenuItem
| Field | Type | Details |
|-------|------|---------|
| canteenId | ObjectId | Ref: Canteen, required |
| category | String | Required |
| name | String | Required, max 100 |
| description | String | Required, max 500 |
| price | Number | Required, min 0 |
| prepTime | String | Required, e.g. "10 min" |
| isVeg | Boolean | Required |
| isTrending / isFast | Boolean | Feature flags |
| customizationOptions | Array | `{name, type, options[]}` |
| spiceLevels | String[] | `mild` / `medium` / `hot` |
| inStock | Boolean | Default: true |

### Order
| Field | Type | Details |
|-------|------|---------|
| token | String | Unique, auto-generated: "A-XXX" |
| userId | ObjectId | Ref: User |
| canteenId | ObjectId | Ref: Canteen |
| items[] | Array | Menu items with quantities & customizations |
| subtotal | Number | Sum of item prices × quantities |
| gst | Number | subtotal × 0.05 |
| platformFee | Number | ₹5 |
| discount | Number | ₹20 if subtotal > ₹200 |
| finalTotal | Number | subtotal + gst + platformFee — discount |
| status | Enum | `received` → `preparing` → `ready` → `completed` / `cancelled` |
| paymentMethod | Enum | `UPI` / `Wallet` / `Counter` |
| queuePosition | Number | Calculated on placement |

### Offer
| Field | Type | Details |
|-------|------|---------|
| title | String | Required, max 100 |
| discount | String | Display string, e.g. "30% OFF" |
| description | String | Required |
| code | String | Unique, uppercase |
| gradient | String | Tailwind class |
| claimed / maxClaims | Number | Claim tracking |

### Coupon
| Field | Type | Details |
|-------|------|---------|
| code | String | Unique, uppercase |
| discountType | Enum | `percentage` / `fixed` |
| discountValue | Number | Amount or percentage |
| minOrder | Number | Default: 0 |
| maxUses / usedCount | Number | Usage tracking |
| expiresAt | Date | Optional expiration |

### Order Pricing Calculation
```
subtotal = Σ(item.price × quantity)
gst = subtotal × 5%
platformFee = ₹5
discount = subtotal > ₹200 ? ₹20 : ₹0
finalTotal = subtotal + gst + platformFee - discount
```

### Order Status Flow
```
received → preparing → ready → completed
    ↓          ↓
 cancelled   cancelled
```

---

<a id="backend-project-structure"></a>
## Project Structure

```
src/
├── app.ts                    # Express app setup (middleware, routes, error handling)
├── index.ts                  # Server entry point (DB connect, graceful shutdown)
├── config/
│   ├── db.ts                 # MongoDB connection management
│   └── env.ts                # Environment variable configuration
├── controllers/              # Business logic & request handlers
│   ├── auth.controller.ts    # Register, login, OTP, profile
│   ├── canteen.controller.ts # CRUD, dashboard stats, menu fetch
│   ├── chat.controller.ts    # Keyword-driven food recommendation engine
│   ├── menu.controller.ts    # CRUD, trending/fast queries, category grouping
│   ├── offer.controller.ts   # Offer + coupon CRUD, claim, validation
│   ├── order.controller.ts   # Place, list, track, cancel, status transitions
│   └── user.controller.ts    # Profile, wallet, admin stats, user management
├── middleware/
│   ├── auth.middleware.ts     # JWT verification, role authorization
│   ├── error.middleware.ts    # Global error handler (6 error types)
│   └── validate.middleware.ts # Zod request validation
├── models/                   # Mongoose schemas
│   ├── index.ts              # Model re-exports
│   ├── User.ts
│   ├── Canteen.ts
│   ├── MenuItem.ts
│   ├── Order.ts
│   ├── Offer.ts
│   └── Coupon.ts
├── routes/                   # Express route definitions
│   ├── index.ts              # Route aggregator + health check
│   ├── auth.routes.ts
│   ├── canteen.routes.ts
│   ├── chat.routes.ts
│   ├── menu.routes.ts
│   ├── offer.routes.ts
│   ├── order.routes.ts
│   └── user.routes.ts
├── utils/
│   ├── ApiError.ts           # Custom typed error class (7 static builders)
│   ├── ApiResponse.ts        # Standardized response wrapper
│   ├── asyncHandler.ts       # Async error wrapper for controllers
│   ├── constants.ts          # Order status, fees, rates, defaults
│   └── generateToken.ts      # JWT generation with role mapping
├── seed/
│   └── seed.ts               # Database seeder with sample data
└── __tests__/                # Jest test suites (90%+ coverage)
    ├── setup.ts              # mongodb-memory-server setup
    ├── controllers/          # Controller unit tests
    ├── integration/          # API integration tests
    ├── middleware/            # Middleware tests
    └── utils/                # Utility tests
```

<a id="backend-getting-started"></a>
## Getting Started

```bash
git clone https://github.com/your-org/fast-feast-backend.git
cd fast-feast-backend
npm install
cp .env.example .env
npm run seed    # Populate sample data
npm run dev     # → http://localhost:5000
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `NODE_ENV` | `development` | Dev mode: debug logging, error stacks, wide CORS |
| `PORT` | `5000` | Server listen port |
| `MONGODB_URI` | `mongodb://localhost:27017/fastfeast` | MongoDB connection string |
| `JWT_SECRET` | `fastfeast-dev-secret` | JWT signing secret |
| `JWT_EXPIRES_IN` | `7d` | Token expiration |
| `CORS_ORIGIN` | `http://localhost:3000` | Allowed CORS origin |
| `RATE_LIMIT_WINDOW_MS` | `900000` (15 min) | Rate limit window |
| `RATE_LIMIT_MAX_REQUESTS` | `100` | Max requests per window |

<a id="testing"></a>
## 🧪 Testing

The test suite uses **mongodb-memory-server** — no external MongoDB needed.

```bash
npm test                 # Run all tests
npm test -- --coverage   # With coverage
```

### Test Coverage: 90%+

| Module | Tests |
|--------|-------|
| **Controllers** | Auth, canteen, menu, offer, order, user |
| **Middleware** | Auth (authenticate, requireAdmin, requireCanteenOwner), error handler, validation |
| **Utils** | ApiError, ApiResponse, asyncHandler, constants, generateToken |
| **Integration** | Full API flow tests |

<a id="security"></a>
## 🛡️ Security

| Measure | Implementation |
|---------|---------------|
| **Helmet** | 15+ security headers (CSP, X-Frame-Options, XSS-Protection) |
| **CORS** | Configured to only allow `CORS_ORIGIN` (wide-open in dev) |
| **Rate Limiting** | 100 requests / 15 min per IP on `/api` |
| **Input Validation** | Zod schemas on all request bodies |
| **Password Hashing** | bcrypt with 12 salt rounds |
| **JWT Auth** | Bearer tokens with configurable expiry |
| **Graceful Shutdown** | SIGTERM/SIGINT handlers, 10s force-exit timeout |
| **Error Safeguards** | Stack traces hidden in production |

---

# 🛠 Developer Tooling & Workflow

Beyond the codebase itself, the team relies on two key tools to streamline development, collaboration, and API lifecycle management.

## 📋 Notion — Project Management & Documentation

[Notion](https://www.notion.so) serves as the central hub for:

| Purpose | Description |
|---------|-------------|
| **Issue Tracking** | Log bugs, feature requests, and improvements with priority labels, assignees, and status tracking |
| **Product Ideas & Roadmap** | Maintain a living backlog of ideas, community feedback, and planned roadmap items |
| **Technical Documentation** | Document architectural decisions, API design RFCs, onboarding guides, and internal runbooks |
| **Sprint Planning** | Organize work into sprints with task assignments, deadlines, and progress tracking |

Notion keeps the entire team aligned — from product vision down to individual task execution — so everyone knows what to build and why.

## 🔌 Apidog — API Design, Testing & Debugging

[Apidog](https://apidog.com) is the team's API development toolkit for:

| Capability | Description |
|------------|-------------|
| **API Design** | Design and document REST API endpoints with request/response schemas after writing code |
| **Automated Testing** | Run integration tests against the live backend to catch regressions early |
| **Debugging** | Inspect request/response payloads, status codes, and headers in a structured interface |
| **Mock Servers** | Generate mock API responses so frontend development can proceed even when backend endpoints aren't ready |
| **Collaboration** | Share API collections with the team, sync with Git, and generate OpenAPI specs |

Apidog replaces scattered curl commands and Postman collections with a single source of truth for the entire API surface — making it easy to test, debug, and iterate on every endpoint documented in this README.

---

# 🚀 Quick Start

### Prerequisites
- Node.js 20+
- MongoDB 6+ (local, Atlas, or Docker)
- npm 9+

### 1. Clone both repos
```bash
git clone https://github.com/your-org/fast-feast-frontend.git
git clone https://github.com/your-org/fast-feast-backend.git
```

### 2. Install & configure Backend
```bash
cd fast-feast-backend
npm install
cp .env.example .env
npm run seed   # Populate sample data
npm run dev    # → http://localhost:5000
```

### 3. Install & run Frontend
```bash
cd fast-feast-frontend
npm install
npm run dev    # → http://localhost:3000
```

### 4. Open the app
Navigate to **http://localhost:3000** in your browser.

> **🔗 Or try the live demo:** [https://frontend-fastfeast.vercel.app](https://frontend-fastfeast.vercel.app)

---

## 📄 License

MIT © **Cloud10 TEAM**

<div align="center">
  <br />
  <sub>Built with ❤️ for hungry students everywhere</sub>
</div>
