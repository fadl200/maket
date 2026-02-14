# Architecture Design for Iraqi Marketplace PWA New Features

## Executive Summary

This document outlines the architecture design for adding seven major features to the existing Iraqi Marketplace PWA without modifying existing functionality. The design follows a modular approach with new components, services, and data models that integrate seamlessly with the current codebase.

---

## Table of Contents

1. [Current Architecture Overview](#current-architecture-overview)
2. [New Features Architecture](#new-features-architecture)
3. [Data Models](#data-models)
4. [Component Structure](#component-structure)
5. [State Management Extensions](#state-management-extensions)
6. [API Endpoints](#api-endpoints)
7. [Security System](#security-system)
8. [Implementation Phases](#implementation-phases)

---

## Current Architecture Overview

### Technology Stack
- **Frontend**: React 18 with TypeScript
- **State Management**: Zustand
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **PWA**: Service Worker ready

### Current Data Models

```typescript
// Existing Seller interface
interface Seller {
  id: string;
  name: string;
  nameAr: string;
  avatar: string;
  coverImage: string;
  bio: string;
  location: string;
  locationAr: string;
  whatsapp: string;
  instagram: string;
  tiktok: string;
  isVerified: boolean;
  rating: number;
  totalRatings: number;
  totalSales: number;
  joinedDate: string;
  categories: string[];
  viewCount: number;
}

// Existing Product interface
interface Product {
  id: string;
  sellerId: string;
  name: string;
  nameAr: string;
  description: string;
  descriptionAr: string;
  price: number;
  originalPrice?: number;
  currency: string;
  images: string[];
  category: string;
  categoryAr: string;
  inStock: boolean;
  viewCount: number;
  createdAt: string;
  tags: string[];
}

// Existing Rating interface
interface Rating {
  id: string;
  sellerId: string;
  buyerName: string;
  rating: number;
  comment: string;
  verified: boolean;
  date: string;
}
```

### Current Navigation Structure
- Pages: `home`, `search`, `seller`, `product`, `favorites`, `profile`, `verify`
- State managed via Zustand store in [`useStore.ts`](iraqi-marketplace-pwa-development/src/store/useStore.ts)

---

## New Features Architecture

### Feature Overview Diagram

```mermaid
graph TB
    subgraph Existing System
        A[Current Pages]
        B[Current Store]
        C[Current Components]
    end
    
    subgraph New Features
        D[Admin Panel]
        E[Sellers List System]
        F[Product Verification]
        G[Smart Cart]
        H[Language System]
        I[Views Counter]
        J[Security Layer]
    end
    
    subgraph Backend Services
        K[Authentication API]
        L[Views API]
        M[Cart API]
        N[Admin API]
    end
    
    A --> D
    B --> G
    B --> H
    C --> I
    J --> K
    D --> N
    I --> L
    G --> M
```

---

## Data Models

### A. Admin Control Panel Models

```typescript
// New User model with role-based access
interface User {
  id: string;
  email: string;
  phone: string;
  name: string;
  nameAr: string;
  role: 'admin' | 'user' | 'seller';
  avatar?: string;
  createdAt: string;
  lastLogin: string;
  isVerified: boolean;
  status: 'active' | 'suspended' | 'pending';
}

// Admin-specific permissions
interface AdminPermissions {
  userId: string;
  permissions: {
    manageUsers: boolean;
    manageSellers: boolean;
    manageProducts: boolean;
    manageOrders: boolean;
    viewAnalytics: boolean;
    manageSettings: boolean;
    verifySellers: boolean;
    verifyProducts: boolean;
  };
}

// Admin audit log
interface AuditLog {
  id: string;
  adminId: string;
  action: string;
  targetType: 'user' | 'seller' | 'product' | 'order';
  targetId: string;
  details: string;
  timestamp: string;
  ipAddress: string;
}
```

### B. Sellers List System Models

```typescript
// Extended Seller model for verification
interface VerifiedSeller extends Seller {
  // Pre-saved data for simplified product addition
  storeName: string;
  storeNameAr: string;
  phoneNumber: string;
  deliveryInfo: {
    deliversToAllIraq: boolean;
    specificCities: string[];
    deliveryTime: string;
    deliveryFee: number;
  };
  
  // Verification status
  verificationStatus: 'pending' | 'verified' | 'rejected';
  verificationDate?: string;
  verificationDocuments: string[];
  
  // Ranking boost
  searchBoost: number; // Verified sellers get higher value
}

// Simplified product creation for verified sellers
interface SimplifiedProductInput {
  name: string;
  nameAr: string;
  description: string;
  descriptionAr: string;
  image: string;
  category: string;
  // Other fields auto-filled from seller profile
}

// Seller application
interface SellerApplication {
  id: string;
  userId: string;
  storeName: string;
  storeNameAr: string;
  phone: string;
  city: string;
  category: string;
  documents: string[];
  status: 'pending' | 'approved' | 'rejected';
  appliedAt: string;
  reviewedAt?: string;
  reviewedBy?: string;
  notes?: string;
}
```

### C. Product Verification System Models

```typescript
// Product verification status
interface ProductVerification {
  productId: string;
  isVerified: boolean;
  verifiedAt?: string;
  verifiedBy?: string;
  verificationType: 'auto' | 'manual';
  documents?: string[];
}

// Extended Product model
interface VerifiedProduct extends Product {
  isVerified: boolean;
  verificationDate?: string;
  searchRank: number; // Calculated based on verification + other factors
}
```

### D. Smart Shopping Cart Models

```typescript
// Cart item
interface CartItem {
  id: string;
  productId: string;
  quantity: number;
  addedAt: string;
  notes?: string;
}

// Cart grouped by seller
interface SellerCart {
  sellerId: string;
  seller: Seller;
  items: CartItem[];
  totalPrice: number;
  totalItems: number;
}

// Complete cart state
interface Cart {
  items: CartItem[];
  sellerCarts: SellerCart[];
  totalPrice: number;
  totalItems: number;
  warningShown: boolean;
}

// Order for WhatsApp
interface WhatsAppOrder {
  sellerId: string;
  sellerPhone: string;
  products: {
    name: string;
    quantity: number;
    price: number;
    total: number;
  }[];
  totalPrice: number;
  message: string;
  whatsappLink: string;
}
```

### E. Language System Models

```typescript
// Language configuration
interface LanguageConfig {
  code: 'en' | 'ar';
  name: string;
  nativeName: string;
  direction: 'ltr' | 'rtl';
}

// Translation keys structure
interface Translations {
  // Navigation
  nav: {
    home: string;
    search: string;
    favorites: string;
    profile: string;
    verify: string;
    cart: string;
  };
  
  // Product
  product: {
    buyViaWhatsApp: string;
    addToCart: string;
    viewCount: string;
    inStock: string;
    outOfStock: string;
    screenshotWarning: string;
  };
  
  // Cart
  cart: {
    title: string;
    empty: string;
    completeOrder: string;
    total: string;
    items: string;
    sellerOrder: string;
  };
  
  // Seller
  seller: {
    products: string;
    reviews: string;
    verified: string;
    deliveryToAllIraq: string;
  };
  
  // Admin
  admin: {
    dashboard: string;
    users: string;
    sellers: string;
    products: string;
    orders: string;
    analytics: string;
    settings: string;
  };
}
```

### F. Views Counting System Models

```typescript
// View record for tracking
interface ViewRecord {
  id: string;
  productId: string;
  viewerId?: string; // Optional: logged-in user
  sessionId: string;
  viewedAt: string;
  ipAddress: string;
  userAgent: string;
  referrer?: string;
}

// View aggregation for performance
interface ViewAggregation {
  productId: string;
  date: string;
  viewCount: number;
  uniqueViewCount: number;
}

// View counter state
interface ViewCounter {
  productId: string;
  totalViews: number;
  todayViews: number;
  lastUpdated: string;
}
```

### G. Security System Models

```typescript
// User session
interface UserSession {
  id: string;
  userId: string;
  token: string;
  refreshToken: string;
  deviceInfo: string;
  ipAddress: string;
  createdAt: string;
  expiresAt: string;
  isActive: boolean;
}

// Security audit
interface SecurityAudit {
  id: string;
  eventType: 'login' | 'logout' | 'failed_login' | 'suspicious_activity' | 'password_change';
  userId?: string;
  ipAddress: string;
  userAgent: string;
  details: string;
  timestamp: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
}

// Rate limiting
interface RateLimit {
  key: string;
  count: number;
  resetAt: string;
  blocked: boolean;
}

// Security settings
interface SecuritySettings {
  maxLoginAttempts: number;
  lockoutDuration: number; // minutes
  sessionTimeout: number; // minutes
  requireStrongPassword: boolean;
  enableTwoFactor: boolean;
  allowedIpRanges?: string[];
}
```

---

## Component Structure

### New Components Directory Structure

```
src/
├── components/
│   ├── admin/                    # Admin Panel Components
│   │   ├── AdminDashboard.tsx
│   │   ├── AdminSidebar.tsx
│   │   ├── UsersTable.tsx
│   │   ├── SellersTable.tsx
│   │   ├── ProductsTable.tsx
│   │   ├── VerificationQueue.tsx
│   │   ├── AnalyticsCharts.tsx
│   │   └── AdminRoute.tsx
│   │
│   ├── cart/                     # Shopping Cart Components
│   │   ├── CartPage.tsx
│   │   ├── CartItem.tsx
│   │   ├── CartSummary.tsx
│   │   ├── SellerCartGroup.tsx
│   │   ├── WhatsAppOrderButton.tsx
│   │   └── ScreenshotWarning.tsx
│   │
│   ├── language/                 # Language Components
│   │   ├── LanguageToggle.tsx
│   │   ├── LanguageProvider.tsx
│   │   └── useTranslation.ts
│   │
│   ├── seller/                   # Seller Components
│   │   ├── SellerApplicationForm.tsx
│   │   ├── SimplifiedProductForm.tsx
│   │   ├── VerifiedSellerBadge.tsx
│   │   └── SellerVerificationStatus.tsx
│   │
│   ├── security/                 # Security Components
│   │   ├── ProtectedRoute.tsx
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   ├── TwoFactorAuth.tsx
│   │   └── PasswordReset.tsx
│   │
│   └── views/                    # Views Counter Components
│       ├── ViewCounter.tsx
│       └── ViewsDisplay.tsx
│
├── pages/
│   ├── admin/                    # Admin Pages
│   │   ├── AdminHomePage.tsx
│   │   ├── AdminUsersPage.tsx
│   │   ├── AdminSellersPage.tsx
│   │   ├── AdminProductsPage.tsx
│   │   └── AdminSettingsPage.tsx
│   │
│   ├── CartPage.tsx              # New Cart Page
│   └── LoginPage.tsx             # New Login Page
│
├── services/                     # API Services
│   ├── api.ts
│   ├── authService.ts
│   ├── cartService.ts
│   ├── viewsService.ts
│   ├── adminService.ts
│   └── sellerService.ts
│
├── hooks/                        # Custom Hooks
│   ├── useAuth.ts
│   ├── useCart.ts
│   ├── useLanguage.ts
│   ├── useViews.ts
│   └── useAdmin.ts
│
├── utils/                        # Utilities
│   ├── security.ts
│   ├── validation.ts
│   ├── encryption.ts
│   └── rateLimiter.ts
│
└── translations/                 # Translation Files
    ├── en.json
    └── ar.json
```

### Component Interaction Diagram

```mermaid
graph LR
    subgraph User Interface
        A[ProductPage]
        B[CartPage]
        C[SellerPage]
        D[SearchPage]
    end
    
    subgraph New Components
        E[ScreenshotWarning]
        F[CartSummary]
        G[LanguageToggle]
        H[ViewCounter]
        I[VerifiedBadge]
    end
    
    subgraph Services
        J[CartService]
        K[ViewsService]
        L[LanguageService]
    end
    
    A --> E
    A --> H
    B --> F
    B --> E
    C --> I
    D --> G
    H --> K
    F --> J
    G --> L
```

---

## State Management Extensions

### Extended Zustand Store

```typescript
// src/store/useStore.ts - Extensions

interface AppState {
  // ... existing state ...
  
  // NEW: Authentication state
  user: User | null;
  isAuthenticated: boolean;
  isAdmin: boolean;
  
  // NEW: Cart state
  cart: Cart;
  
  // NEW: Language state
  language: 'en' | 'ar';
  
  // NEW: Admin state
  adminPanel: {
    selectedTab: string;
    filters: Record<string, any>;
    pagination: {
      page: number;
      limit: number;
    };
  };
  
  // NEW: Actions
  // Auth actions
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  checkAuth: () => Promise<void>;
  
  // Cart actions
  addToCart: (productId: string, quantity: number) => void;
  removeFromCart: (itemId: string) => void;
  updateQuantity: (itemId: string, quantity: number) => void;
  clearCart: () => void;
  completeOrder: () => Promise<WhatsAppOrder[]>;
  
  // Language actions
  setLanguage: (lang: 'en' | 'ar') => void;
  t: (key: string) => string; // Translation helper
  
  // Admin actions
  setAdminTab: (tab: string) => void;
  setAdminFilters: (filters: Record<string, any>) => void;
  
  // Views actions
  incrementViewCount: (productId: string) => Promise<void>;
}
```

### New Store Slices

```typescript
// src/store/slices/cartSlice.ts
interface CartSlice {
  cart: Cart;
  addToCart: (productId: string, quantity: number) => void;
  removeFromCart: (itemId: string) => void;
  updateQuantity: (itemId: string, quantity: number) => void;
  clearCart: () => void;
  getSellerCarts: () => SellerCart[];
  generateWhatsAppOrders: () => WhatsAppOrder[];
}

// src/store/slices/authSlice.ts
interface AuthSlice {
  user: User | null;
  isAuthenticated: boolean;
  isAdmin: boolean;
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => void;
  checkAuth: () => Promise<void>;
  hasPermission: (permission: string) => boolean;
}

// src/store/slices/languageSlice.ts
interface LanguageSlice {
  language: 'en' | 'ar';
  setLanguage: (lang: 'en' | 'ar') => void;
  t: (key: string) => string;
  getDirection: () => 'ltr' | 'rtl';
}
```

---

## API Endpoints

### Authentication Endpoints

```
POST   /api/auth/register          - Register new user
POST   /api/auth/login             - User login
POST   /api/auth/logout            - User logout
POST   /api/auth/refresh           - Refresh access token
POST   /api/auth/forgot-password   - Request password reset
POST   /api/auth/reset-password    - Reset password with token
GET    /api/auth/me                - Get current user
POST   /api/auth/verify-2fa        - Verify 2FA code
```

### Admin Endpoints

```
GET    /api/admin/dashboard        - Dashboard statistics
GET    /api/admin/users            - List all users
GET    /api/admin/users/:id        - Get user details
PUT    /api/admin/users/:id        - Update user
DELETE /api/admin/users/:id        - Delete user
PUT    /api/admin/users/:id/status - Update user status

GET    /api/admin/sellers          - List all sellers
PUT    /api/admin/sellers/:id/verify - Verify seller
PUT    /api/admin/sellers/:id/reject - Reject seller application

GET    /api/admin/products         - List all products
PUT    /api/admin/products/:id/verify - Verify product
DELETE /api/admin/products/:id     - Delete product

GET    /api/admin/audit-logs       - Get audit logs
GET    /api/admin/analytics        - Get analytics data
```

### Cart Endpoints

```
GET    /api/cart                   - Get user cart
POST   /api/cart/items             - Add item to cart
PUT    /api/cart/items/:id         - Update cart item
DELETE /api/cart/items/:id         - Remove from cart
DELETE /api/cart                   - Clear cart
POST   /api/cart/checkout          - Process checkout
```

### Views Endpoints

```
POST   /api/views/product/:id      - Record product view
GET    /api/views/product/:id      - Get view count
GET    /api/views/product/:id/history - Get view history
```

### Seller Endpoints

```
POST   /api/sellers/apply          - Apply as seller
GET    /api/sellers/status         - Get application status
POST   /api/sellers/products       - Add simplified product
GET    /api/sellers/products       - Get seller products
PUT    /api/sellers/products/:id   - Update product
DELETE /api/sellers/products/:id   - Delete product
```

### Product Endpoints (Extended)

```
GET    /api/products               - List products (with verification filter)
GET    /api/products/:id           - Get product details
GET    /api/products/search        - Search products (with ranking)
```

---

## Security System

### Security Architecture Diagram

```mermaid
graph TB
    subgraph Client
        A[React App]
        B[Auth Context]
        C[Secure Storage]
    end
    
    subgraph Security Layer
        D[JWT Validator]
        E[Rate Limiter]
        F[CSRF Protection]
        G[XSS Prevention]
        H[Input Sanitizer]
    end
    
    subgraph Backend
        I[Auth Service]
        J[API Gateway]
        K[Database]
    end
    
    A --> B
    B --> C
    A --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> J
    J --> I
    I --> K
```

### Security Implementation Details

#### 1. Authentication Security

```typescript
// JWT Token Structure
interface JWTPayload {
  userId: string;
  email: string;
  role: 'admin' | 'user' | 'seller';
  permissions: string[];
  iat: number;
  exp: number;
}

// Password Requirements
const passwordPolicy = {
  minLength: 8,
  requireUppercase: true,
  requireLowercase: true,
  requireNumbers: true,
  requireSpecialChars: true,
  maxAge: 90, // days
  historyCount: 5, // prevent reuse
};
```

#### 2. API Security

```typescript
// Rate Limiting Configuration
const rateLimits = {
  login: { windowMs: 15 * 60 * 1000, max: 5 }, // 5 attempts per 15 min
  api: { windowMs: 60 * 1000, max: 100 }, // 100 requests per minute
  views: { windowMs: 60 * 1000, max: 50 }, // 50 view increments per minute
};

// CORS Configuration
const corsConfig = {
  origin: ['https://souqiraq.com', 'http://localhost:5173'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With'],
  credentials: true,
  maxAge: 86400,
};
```

#### 3. Data Protection

```typescript
// Sensitive Data Encryption
interface EncryptionConfig {
  algorithm: 'aes-256-gcm';
  keyLength: 32;
  ivLength: 16;
  saltLength: 64;
  iterations: 100000;
}

// Data Masking for Display
const maskingRules = {
  phone: (value: string) => value.replace(/(\d{4})\d+(\d{3})/, '$1****$2'),
  email: (value: string) => value.replace(/(.{2})@/, '***@'),
  address: (value: string) => value.slice(0, 10) + '...',
};
```

#### 4. Frontend Security

```typescript
// XSS Prevention - Content Security Policy
const cspDirectives = {
  'default-src': ["'self'"],
  'script-src': ["'self'", "'unsafe-inline'"],
  'style-src': ["'self'", "'unsafe-inline'", 'fonts.googleapis.com'],
  'img-src': ["'self'", 'data:', 'https:', 'blob:'],
  'font-src': ["'self'", 'fonts.gstatic.com'],
  'connect-src': ["'self'", 'https://api.souqiraq.com'],
  'frame-ancestors': ["'none'"],
  'form-action': ["'self'"],
  'base-uri': ["'self'"],
};

// Input Sanitization
const sanitizeInput = (input: string): string => {
  return input
    .replace(/</g, '<')
    .replace(/>/g, '>')
    .replace(/"/g, '"')
    .replace(/'/g, '&#x27;')
    .replace(/\//g, '&#x2F;');
};
```

#### 5. Session Management

```typescript
// Session Configuration
interface SessionConfig {
  accessTokenExpiry: 15 * 60; // 15 minutes
  refreshTokenExpiry: 7 * 24 * 60 * 60; // 7 days
  maxConcurrentSessions: 3;
  secureCookie: true;
  httpOnlyCookie: true;
  sameSite: 'strict';
}

// Session Validation
interface SessionValidation {
  validateToken: (token: string) => Promise<JWTPayload | null>;
  refreshTokens: (refreshToken: string) => Promise<TokenPair>;
  revokeSession: (sessionId: string) => Promise<void>;
  revokeAllSessions: (userId: string) => Promise<void>;
}
```

### Security Checklist

- [ ] Implement JWT-based authentication
- [ ] Add rate limiting on all API endpoints
- [ ] Enable HTTPS everywhere
- [ ] Implement CSRF protection
- [ ] Add input validation and sanitization
- [ ] Set up security headers (CSP, X-Frame-Options, etc.)
- [ ] Implement password hashing (bcrypt/argon2)
- [ ] Add brute force protection
- [ ] Set up audit logging
- [ ] Implement secure session management
- [ ] Add 2FA support for admin accounts
- [ ] Regular security audits

---

## Implementation Phases

### Phase 1: Foundation (Security & Language)
1. Implement authentication system
2. Add security middleware
3. Set up language switching
4. Create translation files

### Phase 2: Core Features
1. Implement views counting system
2. Build shopping cart functionality
3. Add screenshot warning component

### Phase 3: Seller System
1. Create seller application flow
2. Implement simplified product addition
3. Add seller verification system

### Phase 4: Product Verification
1. Add product verification status
2. Implement search ranking boost
3. Create admin verification queue

### Phase 5: Admin Panel
1. Build admin dashboard
2. Create user management
3. Add seller management
4. Implement product management
5. Set up analytics

### Phase 6: Testing & Optimization
1. Security testing
2. Performance optimization
3. User acceptance testing
4. Bug fixes and refinements

---

## Integration Points

### Existing Components to Extend

| Component | Extension | New Props/Features |
|-----------|-----------|-------------------|
| [`ProductCard.tsx`](iraqi-marketplace-pwa-development/src/components/ProductCard.tsx) | Add verification badge, view counter | `showVerification`, `incrementView` |
| [`ProductPage.tsx`](iraqi-marketplace-pwa-development/src/pages/ProductPage.tsx) | Add cart button, warning message | `onAddToCart`, `showWarning` |
| [`SellerCard.tsx`](iraqi-marketplace-pwa-development/src/components/SellerCard.tsx) | Add verified seller badge | `verificationStatus` |
| [`SearchPage.tsx`](iraqi-marketplace-pwa-development/src/pages/SearchPage.tsx) | Add verification filter, ranking | `sortByVerification` |
| [`useStore.ts`](iraqi-marketplace-pwa-development/src/store/useStore.ts) | Add new state slices | Cart, Auth, Language slices |

### New Pages to Add

| Page | Route | Description |
|------|-------|-------------|
| CartPage | `/cart` | Shopping cart page |
| LoginPage | `/login` | User authentication |
| RegisterPage | `/register` | User registration |
| AdminDashboard | `/admin` | Admin panel home |
| AdminUsers | `/admin/users` | User management |
| AdminSellers | `/admin/sellers` | Seller management |
| AdminProducts | `/admin/products` | Product management |

---

## Database Schema Extensions

### New Tables

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(100),
  name_ar VARCHAR(100),
  role VARCHAR(20) DEFAULT 'user',
  is_verified BOOLEAN DEFAULT false,
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login TIMESTAMP
);

-- Sessions table
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  token_hash VARCHAR(255) NOT NULL,
  refresh_token_hash VARCHAR(255),
  device_info TEXT,
  ip_address VARCHAR(45),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,
  is_active BOOLEAN DEFAULT true
);

-- Cart items table
CREATE TABLE cart_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  product_id VARCHAR(50),
  quantity INTEGER DEFAULT 1,
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  notes TEXT
);

-- Product views table
CREATE TABLE product_views (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id VARCHAR(50) NOT NULL,
  viewer_id UUID REFERENCES users(id),
  session_id VARCHAR(100),
  viewed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ip_address VARCHAR(45),
  user_agent TEXT
);

-- View aggregations table (for performance)
CREATE TABLE view_aggregations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id VARCHAR(50) NOT NULL,
  date DATE NOT NULL,
  view_count INTEGER DEFAULT 0,
  unique_view_count INTEGER DEFAULT 0,
  UNIQUE(product_id, date)
);

-- Seller applications table
CREATE TABLE seller_applications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  store_name VARCHAR(100),
  store_name_ar VARCHAR(100),
  phone VARCHAR(20),
  city VARCHAR(50),
  category VARCHAR(50),
  documents TEXT[],
  status VARCHAR(20) DEFAULT 'pending',
  applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  reviewed_at TIMESTAMP,
  reviewed_by UUID REFERENCES users(id),
  notes TEXT
);

-- Product verifications table
CREATE TABLE product_verifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id VARCHAR(50) UNIQUE NOT NULL,
  is_verified BOOLEAN DEFAULT false,
  verified_at TIMESTAMP,
  verified_by UUID REFERENCES users(id),
  verification_type VARCHAR(20) DEFAULT 'manual',
  documents TEXT[]
);

-- Audit logs table
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  admin_id UUID REFERENCES users(id),
  action VARCHAR(100) NOT NULL,
  target_type VARCHAR(20),
  target_id VARCHAR(50),
  details TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ip_address VARCHAR(45)
);

-- Security events table
CREATE TABLE security_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type VARCHAR(50) NOT NULL,
  user_id UUID REFERENCES users(id),
  ip_address VARCHAR(45),
  user_agent TEXT,
  details TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  severity VARCHAR(20) DEFAULT 'low'
);
```

---

## Performance Considerations

### Views Counting Optimization
- Use Redis for real-time view counting
- Batch write to database every 5 minutes
- Implement debouncing on frontend (1 view per session per product per day)

### Cart Performance
- Store cart in localStorage for guests
- Sync with server for authenticated users
- Use optimistic updates for better UX

### Search Ranking
- Pre-calculate search rank scores
- Use Elasticsearch for full-text search
- Cache popular search results

### Language Switching
- Lazy load translation files
- Cache translations in localStorage
- Use React Context for efficient re-renders

---

## Testing Strategy

### Unit Tests
- Test all new utility functions
- Test store actions and reducers
- Test component rendering

### Integration Tests
- Test cart flow end-to-end
- Test authentication flow
- Test admin operations

### Security Tests
- SQL injection tests
- XSS vulnerability tests
- CSRF protection tests
- Authentication bypass tests
- Rate limiting tests

### Performance Tests
- Load testing for views API
- Cart performance under load
- Search performance with large datasets

---

## Conclusion

This architecture design provides a comprehensive blueprint for implementing the seven new features while maintaining the existing functionality. The modular approach ensures:

1. **No Breaking Changes**: All new features are additive
2. **Scalability**: Designed to handle growth
3. **Security**: Built-in security from the ground up
4. **Maintainability**: Clear separation of concerns
5. **Performance**: Optimized for real-world usage

The implementation should follow the phased approach outlined above, with each phase building upon the previous one to ensure a stable and robust system.
