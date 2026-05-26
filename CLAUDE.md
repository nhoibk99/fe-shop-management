# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**fe-shop-management** is a React-based e-commerce frontend application for a phone shop management system. It includes product browsing, cart management, user authentication, order placement, and admin functionality.

**Tech Stack:**
- React 18.2 with TypeScript
- Vite (build tool, running on port 3000)
- Redux Toolkit for state management
- React Router v6 for routing
- TailwindCSS for styling
- Axios compatible (uses native Fetch API)
- Lucide React for icons

## Core Commands

```bash
# Development
npm run dev              # Start dev server (http://localhost:3000)

# Build & Lint
npm run build          # TypeScript check + Vite build
npm run lint           # ESLint with strict rules (max-warnings 0)
npm run preview        # Preview production build locally

# Dependencies installed via npm (no yarn/pnpm)
```

## Project Architecture

### Directory Structure

```
src/
├── main.tsx              # Entry point with Redux + Router setup
├── App.tsx              # Route definitions (no Layout wrapper)
├── index.css            # Tailwind imports + CSS variables
├── pages/               # Page components (each has own Header)
│   ├── LandingPage.tsx
│   ├── ProductList.tsx, ProductDetail.tsx
│   ├── NewPhones.tsx, UsedPhones.tsx  (filtered product views)
│   ├── Cart.tsx, Checkout.tsx
│   ├── Login.tsx, Register.tsx
│   ├── AdminDashboard.tsx, UserProfile.tsx, MyInfo.tsx
│   └── About.tsx, FlashSale.tsx, Accessories.tsx
├── components/          # Reusable UI components
│   ├── Header.tsx       # Navigation with search & cart
│   ├── Footer.tsx
│   ├── ProductCard.tsx, ProductDetail page components
│   ├── Cart/Checkout components (SidebarFilter, ShippingAddressForm, OrderSummaryCard)
│   ├── ui/              # Headless UI primitives (button, card, input, label, textarea)
│   └── [other components]
├── store/               # Redux state management
│   ├── store.ts         # Store configuration
│   └── slices/
│       ├── authSlice.ts   # Login/Register async thunks, JWT token management
│       ├── productSlice.ts # Product fetch, search, filter operations
│       └── cartSlice.ts    # Cart operations + createOrder async thunk
├── services/
│   └── api.ts           # Centralized API client using Fetch API
└── lib/
    └── utils.ts         # cn() utility for Tailwind class merging
```

### Key Architectural Patterns

#### State Management (Redux Toolkit)

The app uses Redux with three slices:

1. **authSlice** - Manages authentication state
   - Actions: `login()`, `register()`, `logout()` (async thunks)
   - Stores user info, JWT token (persisted in localStorage), auth loading/error state
   - Token automatically included in authenticated API requests

2. **productSlice** - Manages product data
   - Async thunks: `fetchProducts()`, `fetchProductById()`, `searchProducts()`, `filterProducts()`, `fetchProductsByCategory()`
   - Stores product list, current product detail, loading and error states
   - Filter supports: condition (NEW/USED), categoryId, price range, inStock flag

3. **cartSlice** - Manages shopping cart
   - Sync actions: `addToCart()`, `removeFromCart()`, `updateQuantity()`, `clearCart()`
   - Async thunk: `createOrder()` for checkout
   - Maintains items array and total calculation

#### API Integration

**API Service** (`src/services/api.ts`):
- Class-based singleton implementing centralized fetch client
- Base URL: `http://localhost:8080/api/v1` (configurable in file)
- Features:
  - JWT Bearer token management via headers
  - Comprehensive console logging for debugging (emoji-prefixed: 🔐, 📦, 🔍, etc.)
  - Error handling with fallback messages
  - Performance logging utilities

**Endpoints Used:**
- Auth: `POST /auth/login`, `POST /auth/register`
- Products: `GET /products`, `GET /products/{id}`, `POST /products/search`, `GET /products/filter`, `GET /products/category/{id}`
- Categories: `GET /categories`, `GET /categories/{id}`
- Orders: `POST /orders`, `GET /orders/my-orders`, `GET /orders/{id}`
- Users: `GET /users/me`, `PUT /users/{id}`

Token is stored in `localStorage` under key `'token'` and persists across sessions.

#### Routing

App.tsx uses React Router v6 with flat route structure (no nested layouts):
- Each page is responsible for rendering its own Header
- No centralized Layout component
- Routes include public (/, /login, /register, /about) and authenticated pages (/profile, /admin, /my-info, /checkout)

#### Styling

- **TailwindCSS v3** with custom CSS variables for theming (--primary, --background, etc.)
- **cn()** utility from `src/lib/utils.ts` merges Tailwind classes using clsx + tailwind-merge
- UI components in `src/components/ui/` are headless Radix-based primitives

### Data Flow Example

```
User clicks "Add to Cart" → ProductCard component
  → dispatch(addToCart({id, name, price, quantity}))
  → cartSlice reducer updates state & localStorage
  → Cart component receives updated items via Redux selector

User searches products → Header component
  → dispatch(searchProducts(query))
  → productSlice async thunk calls apiService.searchProducts()
  → API request made with Bearer token
  → Redux state updated with results
  → ProductList component re-renders
```

## Important Implementation Details

### Authentication Flow

1. User submits Login/Register form
2. Component dispatches Redux async thunk (login/register)
3. Thunk calls apiService.login() or apiService.register()
4. API returns `{ token, user, message }`
5. Token stored in localStorage, authSlice.isAuthenticated set to true
6. Subsequent API requests include `Authorization: Bearer {token}`

### Product Filtering

NewPhones and UsedPhones pages use:
```typescript
dispatch(filterProducts({ condition: 'NEW' }))
dispatch(filterProducts({ condition: 'USED' }))
```
Filter supports additional params: categoryId, minPrice, maxPrice, inStock.

### Cart & Checkout

- Cart stored in Redux (non-persistent by default, clears on page refresh)
- Checkout calls `createOrder()` async thunk
- Order request body: `{ orderItems: [{ productId, quantity, price }, ...] }`

## Backend Integration

Vite proxy configuration (`vite.config.ts`) proxies `/api/*` requests to `http://localhost:8080` for development.

Backend server should be running before starting frontend:
```
Backend: java -jar [jar] or ./mvnw spring-boot:run (port 8080)
Frontend: npm run dev (port 3000)
```

See `README-API-INTEGRATION.md` for detailed API reference and troubleshooting.

## Type Safety

- Strict TypeScript mode enabled (noUnusedLocals, noUnusedParameters, noFalltyroughCasesInSwitch)
- API types defined in `src/services/api.ts`: User, Product, Category, Order, AuthResponse, etc.
- Redux state types exported from `src/store/store.ts`: RootState, AppDispatch

## Build & Deployment

- `npm run build` runs `tsc` type check, then `vite build` (generates dist/)
- Vite target: ES2020, jsx: react-jsx
- No separate test runner configured (create test files as needed)

## Development Notes

- Comprehensive debug logging throughout (console.log with emoji prefixes for easy identification)
- Redux DevTools Extension compatible
- All pages render independently; refactor shared layouts as needed
- Product images handled via imageUrl/images fields in API response
- Specs field in Product type supports both old (JSON string) and new (object) formats for backward compatibility
