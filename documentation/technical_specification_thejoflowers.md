# Technical Specification Document: "Thejoflowers" - Korean Florist Company Profile & Marketplace

## Document Information
- **Project Name**: Thejoflowers
- **Version**: 1.0.0
- **Date**: December 1, 2025
- **Theme**: Sky Bloom Garden Korean Florist
- **Document Type**: Technical Specification

---

## 1. Project Overview

### 1.1 Executive Summary
"Thejoflowers" is a comprehensive web application combining Company Profile and Marketplace/E-Commerce functionality, specifically designed for a Korean-style florist business. The platform will showcase floral arrangements while providing complete e-commerce capabilities including product catalog, shopping cart, payment processing, and admin dashboard.

### 1.2 Business Objectives
- Establish professional online presence for Korean florist business
- Enable direct-to-consumer floral product sales
- Provide seamless bilingual experience (Indonesian/English)
- Streamline order management and financial reporting
- Support promotional activities and voucher system

### 1.3 Target Audience
- **Primary**: Customers seeking Korean-style floral arrangements
- **Secondary**: Wholesale clients and corporate accounts
- **Tertiary**: Administrative staff managing products and orders

---

## 2. Technical Architecture

### 2.1 System Architecture Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │  External APIs  │
│   (Vue 3)       │◄──►│  (Laravel 11)   │◄──►│  • Midtrans     │
│                 │    │                 │    │  • RajaOngkir   │
│ • Inertia.js    │    │ • Jetstream     │    │                 │
│ • Tailwind CSS  │    │ • Sanctum       │    │                 │
│ • Vue Router    │    │ • Eloquent      │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │   Database      │
                       │   (MySQL)       │
                       │                 │
                       │ • Products      │
                       │ • Orders        │
                       │ • Users         │
                       │ • Categories    │
                       └─────────────────┘
```

### 2.2 Technology Stack

#### Frontend Layer
- **Framework**: Vue 3 (Composition API)
- **Routing**: Vue Router 4
- **State Management**: Pinia (Vue 3)
- **Inertia**: Inertia.js for SPA-like navigation
- **UI Framework**: Tailwind CSS 3.x
- **Component Library**: Custom components with Headless UI
- **Build Tool**: Vite
- **Package Manager**: npm

#### Backend Layer
- **Framework**: Laravel 11
- **Authentication**: Laravel Jetstream (Inertia + Vue + Sessions)
- **API**: RESTful APIs + Inertia responses
- **ORM**: Eloquent ORM
- **Database**: MySQL 8.0+
- **Authentication**: Laravel Sanctum (API tokens)
- **Queue System**: Redis + Laravel Queues
- **File Storage**: Laravel Filesystem (local/S3)

#### Third-Party Integrations
- **Payment Gateway**: Midtrans Snap
- **Shipping**: RajaOngkir (Starter/Basic plan)
- **Email Service**: Laravel Mail (SMTP)
- **File Upload**: Laravel Media Library

### 2.3 Development Environment
- **Containerization**: Docker + Docker Compose
- **Local Development**: Laravel Sail / Laravel Valet
- **Version Control**: Git
- **Code Quality**: ESLint, Prettier, PHP CS Fixer
- **Testing**: PHPUnit, Jest/Vitest

---

## 3. UI/UX Design Specification - "Sky Bloom Garden" Theme

### 3.1 Design Philosophy
The "Sky Bloom Garden" theme embodies Korean aesthetic principles with clean, airy visuals and soft color palettes inspired by Korean floristry.

### 3.2 Color Palette

```css
:root {
  /* Primary Colors */
  --sky-blue-primary: #4496CA;
  --cloud-blue-secondary: #D7ECFA;
  --sunshine-yellow-cta: #F7D74C;
  --pastel-meadow-green: #B7D8A8;
  --warm-beige-cream: #F3E8D3;

  /* Accent Colors */
  --coral-peach-highlight: #F6B6A5;
  --soft-brown-text: #A97C50;

  /* Neutral Colors */
  --white-pure: #FFFFFF;
  --gray-light: #F8F9FA;
  --gray-medium: #6C757D;
  --gray-dark: #343A40;
}
```

### 3.3 Typography

#### Font Stack
```css
/* Primary Font */
.font-inter {
  font-family: 'Inter', sans-serif;
}

/* Accent Serif Font */
.font-playfair {
  font-family: 'Playfair Display', serif;
}
```

#### Typography Scale
- **Headings**: Playfair Display (24px, 32px, 48px, 64px)
- **Body Text**: Inter (14px, 16px, 18px)
- **UI Elements**: Inter (12px, 14px, 16px)

### 3.4 Design Components

#### Layout System
- **Container**: Max-width 1280px with responsive breakpoints
- **Grid**: 12-column system with Tailwind's grid utilities
- **Spacing**: 8px base unit system
- **Border Radius**: Large rounded corners (rounded-xl, rounded-2xl)

#### Card Components
```css
.card-primary {
  background: var(--warm-beige-cream);
  border-radius: 1rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.07);
}

.card-secondary {
  background: var(--white-pure);
  border-radius: 1.5rem;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
}
```

#### Button Components
```css
.btn-primary {
  background: var(--sunshine-yellow-cta);
  color: var(--gray-dark);
  border-radius: 0.75rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-secondary {
  background: var(--sky-blue-primary);
  color: var(--white-pure);
  border-radius: 0.75rem;
  font-weight: 600;
}
```

### 3.5 Responsive Design

#### Breakpoints
```css
/* Tailwind CSS Breakpoints */
sm: 640px   /* Small tablets */
md: 768px   /* Tablets */
lg: 1024px  /* Desktops */
xl: 1280px  /* Large desktops */
2xl: 1536px /* Extra large screens */
```

#### Mobile-First Approach
- **Mobile**: 320px - 767px (single column, optimized touch targets)
- **Tablet**: 768px - 1023px (two-column layouts)
- **Desktop**: 1024px+ (multi-column, enhanced interactions)

---

## 4. Database Design

### 4.1 Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ USER_ADDRESSES : has
    USERS ||--o{ WISHLISTS : creates

    CATEGORIES ||--o{ PRODUCTS : contains
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    PRODUCTS ||--o{ CART_ITEMS : appears_in
    PRODUCTS ||--o{ ORDER_ITEMS : included_in
    PRODUCTS ||--o{ PRODUCT_VARIANTS : has
    PRODUCTS ||--o{ WISHLISTS : appears_in
    PRODUCTS ||--o{ PRODUCT_REVIEWS : has

    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_SHIPPING : has
    ORDERS ||--o{ ORDER_PAYMENTS : has
    ORDERS ||--o{ ORDER_STATUS_HISTORY : tracks

    VOUCHERS ||--o{ ORDER_VOUCHERS : applied_in

    PRODUCT_VARIANTS ||--o{ CART_ITEMS : used_in
    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : ordered_as
```

### 4.2 Table Structures

#### Users & Authentication
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NULL,
    avatar VARCHAR(255) NULL,
    role ENUM('customer', 'admin', 'super_admin') DEFAULT 'customer',
    is_active BOOLEAN DEFAULT true,
    remember_token VARCHAR(100) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE user_addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    label VARCHAR(100) NOT NULL, -- 'Home', 'Office', etc.
    recipient_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    address TEXT NOT NULL,
    province VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    district VARCHAR(100) NOT NULL,
    postal_code VARCHAR(10) NOT NULL,
    is_default BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Product Management
```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT NULL,
    image VARCHAR(255) NULL,
    parent_id BIGINT NULL,
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    category_id BIGINT NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT NULL,
    short_description TEXT NULL,
    base_price DECIMAL(10,2) NOT NULL,
    compare_price DECIMAL(10,2) NULL,
    cost_price DECIMAL(10,2) NULL,
    weight DECIMAL(8,2) NULL, -- in kg
    dimensions JSON NULL, -- {length, width, height}
    stock_quantity INT DEFAULT 0,
    track_stock BOOLEAN DEFAULT true,
    allow_backorder BOOLEAN DEFAULT false,
    is_digital BOOLEAN DEFAULT false,
    is_featured BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    sort_order INT DEFAULT 0,
    seo_title VARCHAR(255) NULL,
    seo_description TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
);

CREATE TABLE product_variants (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL, -- 'Small', 'Medium', 'Large' etc.
    price DECIMAL(10,2) NOT NULL,
    compare_price DECIMAL(10,2) NULL,
    weight DECIMAL(8,2) NULL,
    stock_quantity INT DEFAULT 0,
    image VARCHAR(255) NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);

CREATE TABLE product_images (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    image_url VARCHAR(255) NOT NULL,
    alt_text VARCHAR(255) NULL,
    sort_order INT DEFAULT 0,
    is_primary BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);
```

#### Shopping Cart & Orders
```sql
CREATE TABLE carts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NULL,
    session_id VARCHAR(255) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE cart_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cart_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    variant_id BIGINT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL, -- Price at time of adding to cart
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (variant_id) REFERENCES product_variants(id) ON DELETE CASCADE
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id BIGINT NOT NULL,
    status ENUM('pending', 'confirmed', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded') DEFAULT 'pending',
    currency VARCHAR(3) DEFAULT 'IDR',
    subtotal DECIMAL(10,2) NOT NULL,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    shipping_amount DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,
    notes TEXT NULL,
    shipped_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    cancellation_reason TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT
);

CREATE TABLE order_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    variant_id BIGINT NULL,
    product_name VARCHAR(255) NOT NULL, -- Snapshot at time of order
    variant_name VARCHAR(255) NULL, -- Snapshot at time of order
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
    FOREIGN KEY (variant_id) REFERENCES product_variants(id) ON DELETE RESTRICT
);
```

#### Payments & Shipping
```sql
CREATE TABLE payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    payment_method VARCHAR(50) NOT NULL, -- 'midtrans_snap', 'bank_transfer', etc.
    payment_type VARCHAR(50) NOT NULL, -- 'credit_card', 'bank_transfer', 'ewallet'
    payment_gateway VARCHAR(50) NOT NULL, -- 'midtrans', 'manual'
    gateway_transaction_id VARCHAR(255) NULL, -- Midtrans transaction ID
    amount DECIMAL(10,2) NOT NULL,
    status ENUM('pending', 'processing', 'success', 'failed', 'expired', 'cancelled') DEFAULT 'pending',
    paid_at TIMESTAMP NULL,
    expiry_at TIMESTAMP NULL,
    payment_details JSON NULL, -- Store gateway-specific details
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT
);

CREATE TABLE shipping_addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    recipient_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    address TEXT NOT NULL,
    province VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    district VARCHAR(100) NOT NULL,
    postal_code VARCHAR(10) NOT NULL,
    courier_name VARCHAR(100) NOT NULL, -- 'JNE', 'J&T', 'SiCepat', etc.
    service_name VARCHAR(100) NOT NULL, -- 'REG', 'YES', 'OKE', etc.
    tracking_number VARCHAR(100) NULL,
    shipping_cost DECIMAL(10,2) NOT NULL,
    estimated_delivery VARCHAR(100) NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT
);
```

#### Vouchers & Promotions
```sql
CREATE TABLE vouchers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    type ENUM('fixed', 'percentage') NOT NULL,
    value DECIMAL(10,2) NOT NULL,
    min_purchase_amount DECIMAL(10,2) DEFAULT 0,
    max_discount_amount DECIMAL(10,2) NULL,
    usage_limit INT NULL, -- Total usage limit
    usage_limit_per_user INT NULL, -- Per user limit
    used_count INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    starts_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE order_vouchers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    voucher_id BIGINT NOT NULL,
    discount_amount DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (voucher_id) REFERENCES vouchers(id) ON DELETE RESTRICT
);
```

#### Content Management
```sql
CREATE TABLE banners (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    image_url VARCHAR(255) NOT NULL,
    mobile_image_url VARCHAR(255) NULL,
    link_url VARCHAR(255) NULL,
    link_target ENUM('_self', '_blank') DEFAULT '_self',
    position ENUM('home_hero', 'home_below_hero', 'category_top', 'sidebar') DEFAULT 'home_hero',
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    starts_at TIMESTAMP NULL,
    expires_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE galleries (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    description TEXT NULL,
    image_url VARCHAR(255) NOT NULL,
    thumbnail_url VARCHAR(255) NULL,
    category VARCHAR(100) NULL, -- 'arrangements', 'events', 'shop', etc.
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE pages (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    content LONGTEXT NULL,
    meta_title VARCHAR(255) NULL,
    meta_description TEXT NULL,
    is_published BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### Financial Management
```sql
CREATE TABLE expenses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    description VARCHAR(255) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    category VARCHAR(100) NOT NULL, -- 'operations', 'marketing', 'inventory', etc.
    date DATE NOT NULL,
    receipt_image VARCHAR(255) NULL,
    notes TEXT NULL,
    created_by BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE RESTRICT
);
```

---

## 5. API Specification

### 5.1 Authentication & User Management

#### Authentication Endpoints
```php
// Jetstream + Sanctum endpoints (automatically handled)
POST /login                    // User login
POST /logout                   // User logout
POST /register                 // User registration
POST /password/reset           // Password reset request
POST /password/reset/{token}   // Password reset confirmation

// API endpoints for Vue.js frontend
GET  /api/user                 // Get current authenticated user
PUT  /api/user/profile         // Update user profile
PUT  /api/user/password        // Change password
POST /api/user/avatar          // Upload avatar
```

#### User Addresses API
```php
GET    /api/user/addresses              // Get user addresses
POST   /api/user/addresses              // Create new address
GET    /api/user/addresses/{id}         // Get specific address
PUT    /api/user/addresses/{id}         // Update address
DELETE /api/user/addresses/{id}         // Delete address
PUT    /api/user/addresses/{id}/default // Set as default
```

### 5.2 Product Catalog API

#### Products
```php
GET  /api/products                     // List products with filtering/sorting
GET  /api/products/search              // Search products
GET  /api/products/featured            // Get featured products
GET  /api/products/{slug}              // Get product details
GET  /api/products/{slug}/variants     // Get product variants
GET  /api/products/{slug}/reviews      // Get product reviews
POST /api/products/{slug}/reviews      // Submit product review
```

#### Categories
```php
GET /api/categories                    // List all categories
GET /api/categories/{slug}             // Get category details
GET /api/categories/{slug}/products    // Get products in category
```

### 5.3 Shopping Cart API
```php
GET    /api/cart                       // Get current cart
POST   /api/cart/items                 // Add item to cart
PUT    /api/cart/items/{id}            // Update cart item quantity
DELETE /api/cart/items/{id}            // Remove item from cart
DELETE /api/cart                       // Clear entire cart
POST   /api/cart/merge                 // Merge guest cart with user cart
```

### 5.4 Order Management API

#### Checkout & Orders
```php
POST   /api/orders                     // Create new order
GET    /api/orders                     // Get user orders
GET    /api/orders/{orderNumber}       // Get order details
PUT    /api/orders/{orderNumber}/cancel // Cancel order
GET    /api/orders/{orderNumber}/track // Track order status
```

#### Payment Processing
```php
POST /api/payments/midtrans/snap       // Generate Midtrans Snap token
POST /api/payments/midtrans/callback   // Midtrans payment callback
GET  /api/payments/midtrans/status     // Check payment status
```

#### Shipping
```php
POST /api/shipping/calculate           // Calculate shipping cost
GET  /api/shipping/couriers            // Get available couriers
GET  /api/shipping/provinces           // Get provinces list
GET  /api/shipping/cities/{provinceId} // Get cities by province
GET  /api/shipping/districts/{cityId}  // Get districts by city
```

### 5.5 Voucher API
```php
GET  /api/vouchers/validate/{code}      // Validate voucher code
GET  /api/vouchers/active              // Get active vouchers
```

### 5.6 Admin API Routes

#### Product Management
```php
GET    /api/admin/products             // List all products
POST   /api/admin/products             // Create product
GET    /api/admin/products/{id}        // Get product details
PUT    /api/admin/products/{id}        // Update product
DELETE /api/admin/products/{id}        // Delete product
POST   /api/admin/products/{id}/images // Upload product images
```

#### Order Management
```php
GET  /api/admin/orders                 // List all orders
GET  /api/admin/orders/{id}            // Get order details
PUT  /api/admin/orders/{id}/status     // Update order status
PUT  /api/admin/orders/{id}/tracking   // Update tracking number
```

#### Financial Reports
```php
GET /api/admin/reports/sales           // Sales reports
GET /api/admin/reports/income          // Income reports
GET /api/admin/reports/expenses        // Expense reports
GET /api/admin/reports/cashflow        // Cashflow reports
POST /api/admin/expenses               // Add expense
GET  /api/admin/expenses               // List expenses
```

---

## 6. Frontend Architecture

### 6.1 Project Structure
```
resources/js/
├── app.js                    # Main Vue app entry point
├── bootstrap.js              # Laravel bootstrap file
├── components/               # Reusable Vue components
│   ├── global/              # Global components
│   │   ├── Header.vue
│   │   ├── Footer.vue
│   │   ├── LanguageSwitcher.vue
│   │   └── CartButton.vue
│   ├── forms/               # Form components
│   │   ├── Input.vue
│   │   ├── Select.vue
│   │   ├── TextArea.vue
│   │   └── FileUpload.vue
│   ├── product/             # Product-related components
│   │   ├── ProductCard.vue
│   │   ├── ProductGrid.vue
│   │   ├── ProductDetail.vue
│   │   └── ProductVariant.vue
│   └── ui/                  # UI elements
│       ├── Button.vue
│       ├── Modal.vue
│       ├── Card.vue
│       └── Loading.vue
├── layouts/                 # Inertia.js layouts
│   ├── AppLayout.vue        # Main layout
│   ├── GuestLayout.vue      # Guest layout
│   └── AdminLayout.vue      # Admin dashboard layout
├── pages/                   # Inertia.js pages
│   ├── Welcome.vue
│   ├── About.vue
│   ├── Contact.vue
│   ├── Gallery.vue
│   ├── Products/
│   │   ├── Index.vue
│   │   ├── Show.vue
│   │   └── Search.vue
│   ├── Cart/
│   │   ├── Index.vue
│   │   └── Checkout.vue
│   ├── Auth/
│   │   ├── Login.vue
│   │   ├── Register.vue
│   │   └── ForgotPassword.vue
│   ├── Account/
│   │   ├── Dashboard.vue
│   │   ├── Profile.vue
│   │   ├── Orders.vue
│   │   └── Addresses.vue
│   └── Admin/
│       ├── Dashboard.vue
│       ├── Products/
│       ├── Orders/
│       └── Reports/
├── stores/                  # Pinia stores
│   ├── cart.js             # Shopping cart state
│   ├── auth.js             # Authentication state
│   ├── products.js         # Product catalog state
│   └── wishlist.js         # Wishlist state
└── composables/            # Vue composables
    ├── useCart.js
    ├── useAuth.js
    ├── useProducts.js
    └── useI18n.js
```

### 6.2 State Management (Pinia)

#### Cart Store
```javascript
// stores/cart.js
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({
    items: [],
    subtotal: 0,
    tax: 0,
    shipping: 0,
    discount: 0,
    total: 0,
    loading: false
  }),

  getters: {
    itemCount: (state) => {
      return state.items.reduce((total, item) => total + item.quantity, 0)
    },

    hasItems: (state) => {
      return state.items.length > 0
    }
  },

  actions: {
    async addItem(productId, variantId = null, quantity = 1) {
      // Add item to cart API call
    },

    async removeItem(itemId) {
      // Remove item from cart API call
    },

    async updateQuantity(itemId, quantity) {
      // Update item quantity API call
    },

    async clearCart() {
      // Clear cart API call
    },

    async loadCart() {
      // Load current cart from API
    }
  }
})
```

### 6.3 Component Examples

#### Product Card Component
```vue
<!-- components/product/ProductCard.vue -->
<template>
  <div class="bg-white rounded-2xl shadow-lg overflow-hidden group hover:shadow-xl transition-shadow duration-300">
    <div class="relative overflow-hidden">
      <img
        :src="product.image"
        :alt="product.name"
        class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
      >

      <!-- Product badges -->
      <div class="absolute top-3 left-3 space-y-2">
        <span
          v-if="product.is_featured"
          class="inline-block px-3 py-1 bg-sunshine-yellow-cta text-gray-800 text-xs font-semibold rounded-full"
        >
          {{ __('Featured') }}
        </span>
        <span
          v-if="product.is_new"
          class="inline-block px-3 py-1 bg-sky-blue-primary text-white text-xs font-semibold rounded-full"
        >
          {{ __('New') }}
        </span>
      </div>

      <!-- Quick actions -->
      <div class="absolute top-3 right-3 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
        <button
          @click="toggleWishlist"
          class="p-2 bg-white rounded-full shadow-md hover:bg-gray-50 transition-colors"
        >
          <HeartIcon :class="isInWishlist ? 'text-red-500 fill-current' : 'text-gray-400'" />
        </button>
      </div>
    </div>

    <div class="p-5">
      <div class="mb-2">
        <span class="text-sm text-soft-brown-text font-medium">
          {{ product.category.name }}
        </span>
      </div>

      <h3 class="font-playfair text-xl text-gray-800 mb-2 line-clamp-2">
        {{ product.name }}
      </h3>

      <p class="text-gray-600 text-sm mb-3 line-clamp-2">
        {{ product.short_description }}
      </p>

      <div class="flex items-center justify-between mb-4">
        <div>
          <div class="flex items-center space-x-2">
            <span class="text-2xl font-bold text-sky-blue-primary">
              {{ formatCurrency(product.price) }}
            </span>
            <span
              v-if="product.compare_price"
              class="text-lg text-gray-400 line-through"
            >
              {{ formatCurrency(product.compare_price) }}
            </span>
          </div>
        </div>

        <div class="flex items-center space-x-1">
          <StarIcon class="w-4 h-4 text-yellow-400 fill-current" />
          <span class="text-sm text-gray-600">
            {{ product.rating || '0.0' }}
          </span>
        </div>
      </div>

      <InertiaLink
        :href="route('products.show', product.slug)"
        class="w-full bg-sky-blue-primary text-white text-center py-3 rounded-xl font-semibold hover:bg-sky-blue-600 transition-colors duration-300"
      >
        {{ __('View Details') }}
      </InertiaLink>
    </div>
  </div>
</template>

<script setup>
import { HeartIcon, StarIcon } from '@heroicons/vue/24/outline'
import { computed } from 'vue'
import { usePage } from '@inertiajs/vue3'
import { useWishlistStore } from '@/stores/wishlist'

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const wishlist = useWishlistStore()
const page = usePage()

const isInWishlist = computed(() => {
  return wishlist.hasItem(props.product.id)
})

const toggleWishlist = () => {
  if (isInWishlist.value) {
    wishlist.removeItem(props.product.id)
  } else {
    wishlist.addItem(props.product.id)
  }
}

const formatCurrency = (amount) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR'
  }).format(amount)
}
</script>
```

#### Language Switcher Component
```vue
<!-- components/global/LanguageSwitcher.vue -->
<template>
  <div class="relative">
    <button
      @click="isOpen = !isOpen"
      class="flex items-center space-x-2 px-3 py-2 rounded-lg hover:bg-gray-100 transition-colors"
    >
      <span class="text-2xl">{{ currentLanguage.flag }}</span>
      <span class="text-sm font-medium text-gray-700">{{ currentLanguage.name }}</span>
      <ChevronDownIcon class="w-4 h-4 text-gray-500" />
    </button>

    <div
      v-show="isOpen"
      class="absolute right-0 mt-2 w-48 bg-white rounded-lg shadow-lg border border-gray-200 z-50"
    >
      <a
        v-for="lang in languages"
        :key="lang.code"
        :href="route('language.switch', { lang: lang.code })"
        class="flex items-center space-x-3 px-4 py-3 hover:bg-gray-50 transition-colors"
        :class="{ 'bg-sky-blue-50 text-sky-blue-primary': lang.code === currentLocale }"
      >
        <span class="text-2xl">{{ lang.flag }}</span>
        <span class="font-medium">{{ lang.name }}</span>
      </a>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { ChevronDownIcon } from '@heroicons/vue/24/outline'
import { usePage } from '@inertiajs/vue3'

const isOpen = ref(false)
const page = usePage()

const languages = [
  { code: 'id', name: 'Bahasa Indonesia', flag: '🇮🇩' },
  { code: 'en', name: 'English', flag: '🇬🇧' }
]

const currentLocale = computed(() => page.props.locale)

const currentLanguage = computed(() => {
  return languages.find(lang => lang.code === currentLocale.value) || languages[0]
})

// Close dropdown when clicking outside
document.addEventListener('click', (e) => {
  if (!e.target.closest('.relative')) {
    isOpen.value = false
  }
})
</script>
```

---

## 7. Backend Architecture

### 7.1 Laravel Project Structure
```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   │   ├── AuthenticatedSessionController.php
│   │   │   ├── RegisteredUserController.php
│   │   │   └── PasswordResetController.php
│   │   ├── Frontend/
│   │   │   ├── ProductController.php
│   │   │   ├── CartController.php
│   │   │   ├── CheckoutController.php
│   │   │   ├── OrderController.php
│   │   │   └── PageController.php
│   │   ├── API/
│   │   │   ├── ProductApiController.php
│   │   │   ├── CartApiController.php
│   │   │   ├── OrderApiController.php
│   │   │   └── PaymentApiController.php
│   │   └── Admin/
│   │       ├── ProductAdminController.php
│   │       ├── OrderAdminController.php
│   │       ├── UserAdminController.php
│   │       └── ReportController.php
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Models/
│   ├── User.php
│   ├── Product.php
│   ├── Category.php
│   ├── Order.php
│   ├── Cart.php
│   ├── Payment.php
│   └── Voucher.php
├── Services/
│   ├── PaymentService.php
│   ├── ShippingService.php
│   ├── CartService.php
│   └── MidtransService.php
├── Jobs/
│   ├── ProcessPayment.php
│   ├── SendOrderConfirmation.php
│   └── UpdateInventory.php
└── Observers/
    ├── ProductObserver.php
    ├── OrderObserver.php
    └── PaymentObserver.php
```

### 7.2 Service Layer Examples

#### Payment Service
```php
<?php

namespace App\Services;

use App\Models\Order;
use App\Models\Payment;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

class MidtransService
{
    protected $serverKey;
    protected $isProduction;
    protected $apiUrl;

    public function __construct()
    {
        $this->serverKey = config('services.midtrans.server_key');
        $this->isProduction = config('services.midtrans.is_production', false);
        $this->apiUrl = $this->isProduction
            ? 'https://app.midtrans.com/snap/v1/transactions'
            : 'https://app.sandbox.midtrans.com/snap/v1/transactions';
    }

    /**
     * Create Snap transaction
     */
    public function createSnapTransaction(Order $order): array
    {
        $payload = [
            'transaction_details' => [
                'order_id' => $order->order_number,
                'gross_amount' => $order->total_amount,
            ],
            'customer_details' => [
                'first_name' => $order->user->name,
                'email' => $order->user->email,
                'phone' => $order->shippingAddress->phone,
                'shipping_address' => [
                    'address' => $order->shippingAddress->address,
                    'city' => $order->shippingAddress->city,
                    'postal_code' => $order->shippingAddress->postal_code,
                    'country_code' => 'IDN'
                ]
            ],
            'item_details' => $this->buildItemDetails($order),
            'expiry' => [
                'unit' => 'hours',
                'duration' => 24
            ],
            'callbacks' => [
                'finish' => route('payment.finish'),
                'error' => route('payment.error'),
                'pending' => route('payment.pending')
            ]
        ];

        try {
            $response = Http::withBasicAuth($this->serverKey, '')
                ->asJson()
                ->post($this->apiUrl, $payload);

            if ($response->successful()) {
                $data = $response->json();

                // Create payment record
                Payment::create([
                    'order_id' => $order->id,
                    'payment_method' => 'midtrans_snap',
                    'payment_type' => 'online_payment',
                    'payment_gateway' => 'midtrans',
                    'gateway_transaction_id' => $data['token'] ?? null,
                    'amount' => $order->total_amount,
                    'status' => 'pending',
                    'payment_details' => $data,
                    'expiry_at' => now()->addHours(24),
                ]);

                return [
                    'success' => true,
                    'token' => $data['token'],
                    'redirect_url' => $data['redirect_url']
                ];
            }

            Log::error('Midtrans API Error: ' . $response->body());
            return ['success' => false, 'error' => 'Failed to create transaction'];

        } catch (\Exception $e) {
            Log::error('Midtrans Service Error: ' . $e->getMessage());
            return ['success' => false, 'error' => 'Payment service unavailable'];
        }
    }

    /**
     * Build item details for Midtrans
     */
    private function buildItemDetails(Order $order): array
    {
        $items = [];

        foreach ($order->items as $item) {
            $items[] = [
                'id' => $item->product_id,
                'price' => (int) $item->unit_price,
                'quantity' => $item->quantity,
                'name' => $item->product_name,
                'category' => $item->product->category->name ?? 'General'
            ];
        }

        // Add shipping cost as item
        if ($order->shipping_amount > 0) {
            $items[] = [
                'id' => 'SHIPPING',
                'price' => (int) $order->shipping_amount,
                'quantity' => 1,
                'name' => 'Shipping Cost (' . $order->shippingAddress->courier_name . ')',
                'category' => 'Shipping'
            ];
        }

        // Add discount if any
        if ($order->discount_amount > 0) {
            $items[] = [
                'id' => 'DISCOUNT',
                'price' => - (int) $order->discount_amount,
                'quantity' => 1,
                'name' => 'Discount',
                'category' => 'Discount'
            ];
        }

        return $items;
    }

    /**
     * Handle Midtrans webhook callback
     */
    public function handleCallback(array $notification): bool
    {
        try {
            $orderId = $notification['order_id'];
            $transactionStatus = $notification['transaction_status'];
            $fraudStatus = $notification['fraud_status'] ?? 'accept';
            $paymentType = $notification['payment_type'];

            $order = Order::where('order_number', $orderId)->first();
            if (!$order) {
                Log::error("Order not found: {$orderId}");
                return false;
            }

            $payment = $order->payment;
            if (!$payment) {
                Log::error("Payment not found for order: {$orderId}");
                return false;
            }

            // Update payment status
            $status = $this->mapTransactionStatus($transactionStatus, $fraudStatus);
            $payment->update([
                'status' => $status,
                'payment_type' => $paymentType,
                'payment_details' => array_merge($payment->payment_details ?? [], $notification),
                'paid_at' => $status === 'success' ? now() : $payment->paid_at,
            ]);

            // Update order status based on payment
            if ($status === 'success') {
                $order->update([
                    'status' => 'confirmed',
                    'confirmed_at' => now()
                ]);

                // Trigger order confirmation jobs
                ProcessOrderConfirmation::dispatch($order);
            } elseif (in_array($status, ['failed', 'expired', 'cancelled'])) {
                $order->update([
                    'status' => 'cancelled',
                    'cancelled_at' => now(),
                    'cancellation_reason' => 'Payment ' . $status
                ]);

                // Restore stock
                $order->items->each(function ($item) {
                    $item->product->increment('stock_quantity', $item->quantity);
                });
            }

            return true;

        } catch (\Exception $e) {
            Log::error('Midtrans callback error: ' . $e->getMessage());
            return false;
        }
    }

    /**
     * Map Midtrans transaction status to our status
     */
    private function mapTransactionStatus(string $transactionStatus, string $fraudStatus): string
    {
        return match ($transactionStatus) {
            'capture' => $fraudStatus === 'challenge' ? 'processing' : 'success',
            'settlement' => 'success',
            'pending' => 'pending',
            'deny' => 'failed',
            'expire' => 'expired',
            'cancel' => 'cancelled',
            default => 'pending'
        };
    }
}
```

#### Shipping Service
```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;

class RajaOngkirService
{
    protected $apiKey;
    protected $apiUrl;

    public function __construct()
    {
        $this->apiKey = config('services.rajaongkir.api_key');
        $this->apiUrl = config('services.rajaongkir.is_production', false)
            ? 'https://api.rajaongkir.com/basic'
            : 'https://api.rajaongkir.com/starter';
    }

    /**
     * Get provinces
     */
    public function getProvinces(): array
    {
        return Cache::remember('rajaongkir.provinces', 86400, function () {
            $response = Http::withHeaders([
                'key' => $this->apiKey
            ])->get("{$this->apiUrl}/province");

            if ($response->successful()) {
                return $response->json('rajaongkir.results', []);
            }

            return [];
        });
    }

    /**
     * Get cities by province
     */
    public function getCities($provinceId): array
    {
        return Cache::remember("rajaongkir.cities.{$provinceId}", 86400, function () use ($provinceId) {
            $response = Http::withHeaders([
                'key' => $this->apiKey
            ])->get("{$this->apiUrl}/city?province={$provinceId}");

            if ($response->successful()) {
                return $response->json('rajaongkir.results', []);
            }

            return [];
        });
    }

    /**
     * Calculate shipping cost
     */
    public function calculateCost(array $payload): array
    {
        try {
            $response = Http::withHeaders([
                'key' => $this->apiKey
            ])->asForm()->post("{$this->apiUrl}/cost", $payload);

            if ($response->successful()) {
                $results = $response->json('rajaongkir.results', []);
                $costs = [];

                foreach ($results as $result) {
                    $costs[] = [
                        'courier' => $result['name'],
                        'services' => collect($result['costs'])->map(function ($cost) {
                            return [
                                'service' => $cost['service'],
                                'description' => $cost['description'],
                                'cost' => $cost['cost'][0]['value'],
                                'etd' => $cost['cost'][0]['etd']
                            ];
                        })->toArray()
                    ];
                }

                return ['success' => true, 'results' => $costs];
            }

            return ['success' => false, 'error' => 'Failed to calculate shipping cost'];

        } catch (\Exception $e) {
            return ['success' => false, 'error' => $e->getMessage()];
        }
    }

    /**
     * Get available couriers
     */
    public function getAvailableCouriers(): array
    {
        return [
            'jne' => 'Jalur Nugraha Ekakurir (JNE)',
            'pos' => 'POS Indonesia',
            'tiki' => 'Citra Van Titipan Kilat (TIKI)'
        ];
    }
}
```

### 7.3 Model Examples

#### Product Model
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Support\Str;

class Product extends Model
{
    use HasFactory;

    protected $fillable = [
        'category_id',
        'sku',
        'name',
        'slug',
        'description',
        'short_description',
        'base_price',
        'compare_price',
        'cost_price',
        'weight',
        'dimensions',
        'stock_quantity',
        'track_stock',
        'allow_backorder',
        'is_digital',
        'is_featured',
        'is_active',
        'sort_order',
        'seo_title',
        'seo_description'
    ];

    protected $casts = [
        'base_price' => 'decimal:2',
        'compare_price' => 'decimal:2',
        'cost_price' => 'decimal:2',
        'weight' => 'decimal:2',
        'dimensions' => 'array',
        'track_stock' => 'boolean',
        'allow_backorder' => 'boolean',
        'is_digital' => 'boolean',
        'is_featured' => 'boolean',
        'is_active' => 'boolean'
    ];

    // Boot method for model events
    protected static function boot()
    {
        parent::boot();

        static::creating(function ($product) {
            if (empty($product->slug)) {
                $product->slug = Str::slug($product->name);
            }
        });

        static::updating(function ($product) {
            if ($product->isDirty('name') && empty($product->slug)) {
                $product->slug = Str::slug($product->name);
            }
        });
    }

    // Relationships
    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }

    public function variants(): HasMany
    {
        return $this->hasMany(ProductVariant::class);
    }

    public function images(): HasMany
    {
        return $this->hasMany(ProductImage::class)->orderBy('sort_order');
    }

    public function primaryImage(): HasMany
    {
        return $this->hasMany(ProductImage::class)->where('is_primary', true);
    }

    public function cartItems(): HasMany
    {
        return $this->hasMany(CartItem::class);
    }

    public function orderItems(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    public function reviews(): HasMany
    {
        return $this->hasMany(ProductReview::class);
    }

    // Scopes
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    public function scopeFeatured($query)
    {
        return $query->where('is_featured', true);
    }

    public function scopeInStock($query)
    {
        return $query->where('stock_quantity', '>', 0)
                     ->orWhere('allow_backorder', true);
    }

    public function scopeByCategory($query, $categorySlug)
    {
        return $query->whereHas('category', function ($q) use ($categorySlug) {
            $q->where('slug', $categorySlug);
        });
    }

    // Accessors
    public function getPriceAttribute()
    {
        return $this->base_price;
    }

    public function getImageAttribute()
    {
        $primaryImage = $this->primaryImage->first();
        return $primaryImage?->image_url ?? asset('images/products/default.jpg');
    }

    public function getFormattedPriceAttribute()
    {
        return 'IDR ' . number_format($this->base_price, 0, ',', '.');
    }

    public function getFormattedComparePriceAttribute()
    {
        return $this->compare_price
            ? 'IDR ' . number_format($this->compare_price, 0, ',', '.')
            : null;
    }

    public function getIsInStockAttribute()
    {
        return $this->stock_quantity > 0 || $this->allow_backorder;
    }

    public function getRatingAttribute()
    {
        return $this->reviews()->avg('rating') ?? 0;
    }

    public function getReviewsCountAttribute()
    {
        return $this->reviews()->count();
    }

    // Methods
    public function hasEnoughStock($quantity = 1)
    {
        return !$this->track_stock || ($this->stock_quantity >= $quantity) || $this->allow_backorder;
    }

    public function decreaseStock($quantity)
    {
        if ($this->track_stock && !$this->allow_backorder) {
            $this->decrement('stock_quantity', $quantity);
        }
    }

    public function increaseStock($quantity)
    {
        if ($this->track_stock && !$this->allow_backorder) {
            $this->increment('stock_quantity', $quantity);
        }
    }

    public function getUrlAttribute()
    {
        return route('products.show', $this->slug);
    }
}
```

---

## 8. Multi-Language Implementation (Indonesian/English)

### 8.1 Laravel Localization Setup

#### Language Files Structure
```
resources/lang/
├── id/                    # Indonesian
│   ├── auth.php
│   ├── pagination.php
│   ├── passwords.php
│   ├── validation.php
│   └── app/
│       ├── frontend.php
│       ├── products.php
│       ├── cart.php
│       ├── checkout.php
│       ├── account.php
│       └── admin.php
└── en/                    # English
    ├── auth.php
    ├── pagination.php
    ├── passwords.php
    ├── validation.php
    └── app/
        ├── frontend.php
        ├── products.php
        ├── cart.php
        ├── checkout.php
        ├── account.php
        └── admin.php
```

#### Language File Example (Indonesian)
```php
<?php
// resources/lang/id/app/frontend.php

return [
    // Navigation
    'home' => 'Beranda',
    'products' => 'Produk',
    'categories' => 'Kategori',
    'about' => 'Tentang Kami',
    'contact' => 'Kontak',
    'gallery' => 'Galeri',
    'cart' => 'Keranjang',
    'account' => 'Akun Saya',
    'login' => 'Masuk',
    'register' => 'Daftar',
    'logout' => 'Keluar',

    // Homepage
    'welcome_message' => 'Selamat Datang di Thejoflowers',
    'hero_subtitle' => 'Bunga Korea Terindah untuk Momen Spesial Anda',
    'shop_now' => 'Belanja Sekarang',
    'featured_products' => 'Produk Unggulan',
    'best_sellers' => 'Produk Terlaris',
    'new_arrivals' => 'Produk Terbaru',

    // Products
    'add_to_cart' => 'Tambah ke Keranjang',
    'buy_now' => 'Beli Sekarang',
    'out_of_stock' => 'Habis Stok',
    'in_stock' => 'Tersedia',
    'sku' => 'Kode Produk',
    'category' => 'Kategori',
    'description' => 'Deskripsi',
    'specifications' => 'Spesifikasi',
    'reviews' => 'Ulasan',
    'write_review' => 'Tulis Ulasan',
    'related_products' => 'Produk Terkait',

    // Cart
    'shopping_cart' => 'Keranjang Belanja',
    'item_added_to_cart' => 'Item berhasil ditambahkan ke keranjang',
    'cart_empty' => 'Keranjang Anda kosong',
    'subtotal' => 'Subtotal',
    'total' => 'Total',
    'checkout' => 'Checkout',
    'continue_shopping' => 'Lanjutkan Belanja',
    'remove' => 'Hapus',
    'quantity' => 'Jumlah',
    'price' => 'Harga',
    'update_cart' => 'Perbarui Keranjang',

    // Checkout
    'checkout_process' => 'Proses Checkout',
    'shipping_address' => 'Alamat Pengiriman',
    'payment_method' => 'Metode Pembayaran',
    'shipping_method' => 'Metode Pengiriman',
    'order_summary' => 'Ringkasan Pesanan',
    'place_order' => 'Buat Pesanan',
    'processing_payment' => 'Memproses Pembayaran...',
    'order_placed_successfully' => 'Pesanan Berhasil Dibuat',
    'thank_you_for_your_order' => 'Terima kasih atas pesanan Anda',

    // Account
    'my_account' => 'Akun Saya',
    'profile' => 'Profil',
    'orders' => 'Pesanan Saya',
    'addresses' => 'Alamat Pengiriman',
    'order_history' => 'Riwayat Pesanan',
    'order_number' => 'Nomor Pesanan',
    'order_date' => 'Tanggal Pesanan',
    'order_status' => 'Status Pesanan',
    'order_total' => 'Total Pesanan',
    'view_details' => 'Lihat Detail',

    // Contact
    'get_in_touch' => 'Hubungi Kami',
    'contact_information' => 'Informasi Kontak',
    'send_message' => 'Kirim Pesan',
    'your_name' => 'Nama Anda',
    'your_email' => 'Email Anda',
    'subject' => 'Subjek',
    'message' => 'Pesan',
    'phone' => 'Telepon',
    'address' => 'Alamat',
    'opening_hours' => 'Jam Buka',

    // General
    'loading' => 'Memuat...',
    'search' => 'Cari',
    'search_products' => 'Cari Produk...',
    'filters' => 'Filter',
    'sort_by' => 'Urutkan',
    'showing_results' => 'Menampilkan :from - :to dari :total hasil',
    'no_results_found' => 'Tidak ada hasil yang ditemukan',
    'page_not_found' => 'Halaman tidak ditemukan',
    'server_error' => 'Terjadi kesalahan pada server',
    'close' => 'Tutup',
    'cancel' => 'Batal',
    'save' => 'Simpan',
    'edit' => 'Edit',
    'delete' => 'Hapus',
    'yes' => 'Ya',
    'no' => 'Tidak',
    'ok' => 'OK',
];
```

#### Language File Example (English)
```php
<?php
// resources/lang/en/app/frontend.php

return [
    // Navigation
    'home' => 'Home',
    'products' => 'Products',
    'categories' => 'Categories',
    'about' => 'About Us',
    'contact' => 'Contact',
    'gallery' => 'Gallery',
    'cart' => 'Cart',
    'account' => 'My Account',
    'login' => 'Login',
    'register' => 'Register',
    'logout' => 'Logout',

    // Homepage
    'welcome_message' => 'Welcome to Thejoflowers',
    'hero_subtitle' => 'Most Beautiful Korean Flowers for Your Special Moments',
    'shop_now' => 'Shop Now',
    'featured_products' => 'Featured Products',
    'best_sellers' => 'Best Sellers',
    'new_arrivals' => 'New Arrivals',

    // Products
    'add_to_cart' => 'Add to Cart',
    'buy_now' => 'Buy Now',
    'out_of_stock' => 'Out of Stock',
    'in_stock' => 'In Stock',
    'sku' => 'Product SKU',
    'category' => 'Category',
    'description' => 'Description',
    'specifications' => 'Specifications',
    'reviews' => 'Reviews',
    'write_review' => 'Write Review',
    'related_products' => 'Related Products',

    // Cart
    'shopping_cart' => 'Shopping Cart',
    'item_added_to_cart' => 'Item added to cart successfully',
    'cart_empty' => 'Your cart is empty',
    'subtotal' => 'Subtotal',
    'total' => 'Total',
    'checkout' => 'Checkout',
    'continue_shopping' => 'Continue Shopping',
    'remove' => 'Remove',
    'quantity' => 'Quantity',
    'price' => 'Price',
    'update_cart' => 'Update Cart',

    // Checkout
    'checkout_process' => 'Checkout Process',
    'shipping_address' => 'Shipping Address',
    'payment_method' => 'Payment Method',
    'shipping_method' => 'Shipping Method',
    'order_summary' => 'Order Summary',
    'place_order' => 'Place Order',
    'processing_payment' => 'Processing Payment...',
    'order_placed_successfully' => 'Order Placed Successfully',
    'thank_you_for_your_order' => 'Thank you for your order',

    // Account
    'my_account' => 'My Account',
    'profile' => 'Profile',
    'orders' => 'My Orders',
    'addresses' => 'Shipping Addresses',
    'order_history' => 'Order History',
    'order_number' => 'Order Number',
    'order_date' => 'Order Date',
    'order_status' => 'Order Status',
    'order_total' => 'Order Total',
    'view_details' => 'View Details',

    // Contact
    'get_in_touch' => 'Get In Touch',
    'contact_information' => 'Contact Information',
    'send_message' => 'Send Message',
    'your_name' => 'Your Name',
    'your_email' => 'Your Email',
    'subject' => 'Subject',
    'message' => 'Message',
    'phone' => 'Phone',
    'address' => 'Address',
    'opening_hours' => 'Opening Hours',

    // General
    'loading' => 'Loading...',
    'search' => 'Search',
    'search_products' => 'Search Products...',
    'filters' => 'Filters',
    'sort_by' => 'Sort By',
    'showing_results' => 'Showing :from - :to of :total results',
    'no_results_found' => 'No results found',
    'page_not_found' => 'Page not found',
    'server_error' => 'Server error occurred',
    'close' => 'Close',
    'cancel' => 'Cancel',
    'save' => 'Save',
    'edit' => 'Edit',
    'delete' => 'Delete',
    'yes' => 'Yes',
    'no' => 'No',
    'ok' => 'OK',
];
```

### 8.2 Middleware for Language Detection
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\App;
use Illuminate\Support\Facades\Session;

class SetLocale
{
    public function handle(Request $request, Closure $next)
    {
        // Priority order for locale detection:
        // 1. URL parameter
        // 2. Session
        // 3. Browser preference
        // 4. Default config

        $locale = $request->get('lang')
            ?? Session::get('locale')
            ?? $request->getPreferredLanguage(['id', 'en'])
            ?? config('app.locale');

        // Validate locale
        if (!in_array($locale, ['id', 'en'])) {
            $locale = config('app.locale');
        }

        // Set locale for the application
        App::setLocale($locale);
        Session::put('locale', $locale);

        // Share locale with Inertia
        inertia()->share('locale', $locale);
        inertia()->share('translations', $this->getTranslations($locale));

        return $next($request);
    }

    private function getTranslations($locale)
    {
        return [
            'app' => [
                'frontend' => trans('app/frontend', [], $locale),
                'products' => trans('app/products', [], $locale),
                'cart' => trans('app/cart', [], $locale),
                'checkout' => trans('app/checkout', [], $locale),
                'account' => trans('app/account', [], $locale),
                'admin' => trans('app/admin', [], $locale),
            ],
            'auth' => trans('auth', [], $locale),
            'validation' => trans('validation', [], $locale),
        ];
    }
}
```

### 8.3 Language Switch Controller
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Session;

class LanguageController extends Controller
{
    public function switch(Request $request)
    {
        $language = $request->get('lang');

        if (in_array($language, ['id', 'en'])) {
            Session::put('locale', $language);
        }

        return back();
    }
}
```

### 8.4 Route Configuration
```php
// routes/web.php
Route::get('language/{lang}', [LanguageController::class, 'switch'])
    ->name('language.switch')
    ->where('lang', 'id|en');

// Apply SetLocale middleware to all web routes
Route::middleware(['web', 'set.locale'])->group(function () {
    // All web routes here
    Route::get('/', [HomeController::class, 'index'])->name('home');
    Route::get('/products', [ProductController::class, 'index'])->name('products.index');
    // ... other routes
});
```

### 8.5 Vue.js Translation Helper
```javascript
// resources/js/composables/useI18n.js
import { computed } from 'vue'
import { usePage } from '@inertiajs/vue3'

export function useI18n() {
    const page = usePage()

    const locale = computed(() => page.props.locale)
    const translations = computed(() => page.props.translations)

    const __ = (key, parameters = {}) => {
        const translation = getNestedValue(translations.value, key)

        if (!translation) {
            console.warn(`Translation missing: ${key}`)
            return key
        }

        return replaceParameters(translation, parameters)
    }

    const trans = __ // Alias for backward compatibility

    return {
        locale,
        translations,
        __,
        trans
    }
}

function getNestedValue(obj, key) {
    return key.split('.').reduce((o, i) => o && o[i], obj)
}

function replaceParameters(str, parameters) {
    return str.replace(/:(\w+)/g, (match, key) => {
        return parameters[key] !== undefined ? parameters[key] : match
    })
}
```

### 8.6 Usage in Vue Components
```vue
<template>
  <div>
    <h1>{{ __('app.frontend.welcome_message') }}</h1>

    <button @click="addToCart">
      {{ __('app.frontend.add_to_cart') }}
    </button>

    <div v-if="cartEmpty">
      {{ __('app.frontend.cart_empty') }}
    </div>

    <p>
      {{ __('app.frontend.showing_results', { from: 1, to: 10, total: 50 }) }}
    </p>
  </div>
</template>

<script setup>
import { useI18n } from '@/composables/useI18n'

const { __, locale } = useI18n()

// Example usage
const addToCart = () => {
  // Add to cart logic
  alert(__('app.frontend.item_added_to_cart'))
}
</script>
```

---

## 9. Security Implementation

### 9.1 Authentication & Authorization

#### Laravel Jetstream Configuration
```php
// config/jetstream.php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
],

'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
    Features::updateProfileInformation(),
    Features::updatePasswords(),
    Features::twoFactorAuthentication([
        'confirmPassword' => true,
    ]),
],
```

#### Custom Middleware for Role-based Access
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class CheckRole
{
    public function handle(Request $request, Closure $next, ...$roles)
    {
        $user = Auth::user();

        if (!$user || !in_array($user->role, $roles)) {
            abort(403, 'Unauthorized action.');
        }

        return $next($request);
    }
}
```

#### Admin Route Protection
```php
// routes/web.php
Route::middleware(['auth', 'verified', 'role:admin,super_admin'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/dashboard', [AdminController::class, 'dashboard'])->name('dashboard');
    Route::resource('products', ProductAdminController::class);
    Route::resource('orders', OrderAdminController::class);
});
```

### 9.2 Input Validation & Sanitization

#### Request Classes
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreProductRequest extends FormRequest
{
    public function authorize()
    {
        return auth()->user()->isAdmin();
    }

    public function rules()
    {
        return [
            'name' => 'required|string|max:255',
            'slug' => 'nullable|string|max:255|unique:products,slug,' . $this->product,
            'category_id' => 'required|exists:categories,id',
            'description' => 'required|string',
            'short_description' => 'nullable|string|max:500',
            'base_price' => 'required|numeric|min:0',
            'compare_price' => 'nullable|numeric|min:0',
            'weight' => 'nullable|numeric|min:0',
            'dimensions' => 'nullable|array',
            'dimensions.length' => 'nullable|numeric|min:0',
            'dimensions.width' => 'nullable|numeric|min:0',
            'dimensions.height' => 'nullable|numeric|min:0',
            'stock_quantity' => 'required|integer|min:0',
            'track_stock' => 'boolean',
            'allow_backorder' => 'boolean',
            'is_featured' => 'boolean',
            'is_active' => 'boolean',
            'images' => 'nullable|array|max:10',
            'images.*' => 'image|mimes:jpeg,png,jpg,webp|max:2048',
        ];
    }

    public function sanitize()
    {
        return $this->merge([
            'name' => strip_tags($this->name),
            'description' => clean($this->description),
            'short_description' => strip_tags($this->short_description),
            'slug' => $this->slug ?: Str::slug($this->name),
        ]);
    }
}
```

### 9.3 XSS Protection

#### HTMLPurifier Configuration
```php
// app/Providers/AppServiceProvider.php
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\HtmlString;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        Blade::directive('clean', function ($string) {
            return new HtmlString(clean($string));
        });
    }
}
```

#### Custom Clean Helper
```php
<?php

if (!function_exists('clean')) {
    function clean($html, $config = null)
    {
        if (empty($html)) {
            return '';
        }

        $purifier = new \HTMLPurifier($config);
        return $purifier->purify($html);
    }
}
```

### 9.4 CSRF Protection

#### AJAX CSRF Setup
```javascript
// resources/js/bootstrap.js
import axios from 'axios';

window.axios = axios;

window.axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest';

// CSRF Token
const token = document.head.querySelector('meta[name="csrf-token"]');
if (token) {
    window.axios.defaults.headers.common['X-CSRF-TOKEN'] = token.content;
} else {
    console.error('CSRF token not found');
}
```

### 9.5 Rate Limiting

#### API Rate Limiting
```php
// routes/api.php
Route::middleware('throttle:60,1')->group(function () {
    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/register', [AuthController::class, 'register']);
    Route::post('/password/reset', [PasswordResetController::class, 'sendResetLink']);
});

Route::middleware('throttle:30,1')->group(function () {
    Route::post('/contact', [ContactController::class, 'send']);
    Route::post('/reviews', [ReviewController::class, 'store']);
});
```

### 9.6 File Upload Security

#### Secure File Upload Configuration
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;
use Intervention\Image\Facades\Image;

class FileUploadController extends Controller
{
    public function uploadProductImage(Request $request)
    {
        $request->validate([
            'image' => 'required|image|mimes:jpeg,png,jpg,webp|max:2048',
        ]);

        try {
            $file = $request->file('image');
            $extension = $file->getClientOriginalExtension();

            // Generate unique filename
            $filename = uniqid('product_') . '.' . $extension;

            // Create directories if they don't exist
            $directory = 'products/' . date('Y/m');
            Storage::disk('public')->makeDirectory($directory);

            // Optimize and resize image
            $image = Image::make($file);

            // Resize to max width 1200px while maintaining aspect ratio
            $image->resize(1200, null, function ($constraint) {
                $constraint->aspectRatio();
                $constraint->upsize();
            });

            // Create thumbnail
            $thumbnail = clone $image;
            $thumbnail->resize(300, null, function ($constraint) {
                $constraint->aspectRatio();
                $constraint->upsize();
            });

            // Save images
            $path = $directory . '/' . $filename;
            $thumbnailPath = $directory . '/thumb_' . $filename;

            Storage::disk('public')->put($path, (string) $image->encode());
            Storage::disk('public')->put($thumbnailPath, (string) $thumbnail->encode());

            return response()->json([
                'success' => true,
                'image_url' => Storage::url($path),
                'thumbnail_url' => Storage::url($thumbnailPath),
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'error' => 'Failed to upload image',
            ], 500);
        }
    }
}
```

---

## 10. Performance Optimization

### 10.1 Caching Strategy

#### Redis Cache Configuration
```php
// config/cache.php
'default' => env('CACHE_DRIVER', 'redis'),

'stores' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'cache',
        'lock_connection' => 'default',
    ],
],
```

#### Product Caching
```php
<?php

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;

class ProductController extends Controller
{
    public function index(Request $request)
    {
        $cacheKey = 'products.' . md5(json_encode($request->query()));

        $products = Cache::remember($cacheKey, 3600, function () use ($request) {
            $query = Product::with(['category', 'primaryImage'])
                           ->active()
                           ->inStock();

            // Apply filters
            if ($request->category) {
                $query->byCategory($request->category);
            }

            if ($request->min_price) {
                $query->where('base_price', '>=', $request->min_price);
            }

            if ($request->max_price) {
                $query->where('base_price', '<=', $request->max_price);
            }

            if ($request->sort) {
                switch ($request->sort) {
                    case 'price_low':
                        $query->orderBy('base_price', 'asc');
                        break;
                    case 'price_high':
                        $query->orderBy('base_price', 'desc');
                        break;
                    case 'newest':
                        $query->orderBy('created_at', 'desc');
                        break;
                    case 'name_asc':
                        $query->orderBy('name', 'asc');
                        break;
                    default:
                        $query->orderBy('sort_order')->orderBy('created_at', 'desc');
                }
            }

            return $query->paginate(12);
        });

        return inertia('Products/Index', [
            'products' => $products,
            'filters' => $request->only(['category', 'min_price', 'max_price', 'sort']),
        ]);
    }
}
```

#### Cache Observer for Models
```php
<?php

namespace App\Observers;

use App\Models\Product;

class ProductObserver
{
    public function saved(Product $product)
    {
        // Clear product-related caches
        $this->clearProductCache();
    }

    public function deleted(Product $product)
    {
        $this->clearProductCache();
    }

    private function clearProductCache()
    {
        $patterns = [
            'products.*',
            'featured_products',
            'categories.*',
        ];

        foreach ($patterns as $pattern) {
            Cache::forget($pattern);
        }
    }
}
```

### 10.2 Database Optimization

#### Database Indexes
```sql
-- Products table indexes
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_is_active ON products(is_active);
CREATE INDEX idx_products_is_featured ON products(is_featured);
CREATE INDEX idx_products_created_at ON products(created_at);
CREATE INDEX idx_products_price ON products(base_price);
CREATE INDEX idx_products_stock ON products(stock_quantity);

-- Composite index for active products with stock
CREATE INDEX idx_products_active_stock ON products(is_active, stock_quantity);

-- Orders table indexes
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_orders_order_number ON orders(order_number);

-- Order items indexes
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);
```

#### Query Optimization
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    // Eager load relationships to prevent N+1 queries
    protected $with = ['category', 'primaryImage'];

    // Select only necessary columns
    protected $appends = ['image_url', 'formatted_price'];

    public function scopeActiveWithImages($query)
    {
        return $query->active()
                    ->with(['primaryImage' => function ($q) {
                        $q->select('id', 'product_id', 'image_url', 'alt_text');
                    }])
                    ->select([
                        'id', 'name', 'slug', 'category_id',
                        'base_price', 'compare_price', 'short_description',
                        'stock_quantity', 'is_featured', 'created_at'
                    ]);
    }

    public function scopeForListing($query)
    {
        return $query->activeWithImages()
                    ->inStock()
                    ->withCount(['reviews' => function ($q) {
                        $q->where('is_approved', true);
                    }])
                    ->withAvg('reviews', 'rating');
    }
}
```

### 10.3 Frontend Performance

#### Vue.js Lazy Loading
```javascript
// resources/js/app.js
import { createApp, h } from 'vue'
import { createInertiaApp } from '@inertiajs/vue3'
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers'

createInertiaApp({
    title: (title) => `${title} - ${appName}`,
    resolve: (name) => resolvePageComponent(`./Pages/${name}.vue`),
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) })
            .use(plugin)
            .mount(el)
    },
    progress: {
        color: '#4299e1',
        showSpinner: true,
    },
})
```

#### Component Lazy Loading
```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// Lazy load heavy components
const ProductModal = defineAsyncComponent(() =>
    import('@/components/ProductModal.vue')
)

const CartSidebar = defineAsyncComponent(() =>
    import('@/components/CartSidebar.vue')
)
</script>
```

#### Image Optimization Component
```vue
<!-- components/ui/OptimizedImage.vue -->
<template>
  <div class="relative overflow-hidden">
    <img
      v-if="!loaded"
      :src="placeholder"
      :alt="alt"
      class="absolute inset-0 w-full h-full object-cover blur-sm"
    >
    <img
      ref="imageRef"
      :src="src"
      :alt="alt"
      :class="imageClass"
      @load="onLoad"
      @error="onError"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  src: {
    type: String,
    required: true
  },
  alt: {
    type: String,
    required: true
  },
  placeholder: {
    type: String,
    default: '/images/placeholder.jpg'
  },
  lazy: {
    type: Boolean,
    default: true
  }
})

const imageRef = ref(null)
const loaded = ref(false)
const imageClass = ref('opacity-0 transition-opacity duration-300')

const onLoad = () => {
  loaded.value = true
  imageClass.value = 'opacity-100 transition-opacity duration-300'
}

const onError = () => {
  imageRef.value.src = '/images/error-placeholder.jpg'
}

onMounted(() => {
  if (props.lazy && 'IntersectionObserver' in window) {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          imageRef.value.src = props.src
          observer.unobserve(imageRef.value)
        }
      },
      { threshold: 0.1 }
    )

    observer.observe(imageRef.value)
  }
})
</script>
```

### 10.4 CDN & Static Assets

#### Cloudinary Integration for Images
```php
<?php

namespace App\Services;

class CloudinaryService
{
    public function uploadImage($file, $folder = 'products')
    {
        try {
            $result = \Cloudinary::upload($file, [
                'folder' => $folder,
                'resource_type' => 'image',
                'quality' => 'auto:good',
                'fetch_format' => 'auto',
            ]);

            return [
                'success' => true,
                'url' => $result->getSecurePath(),
                'public_id' => $result->getPublicId(),
            ];

        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
            ];
        }
    }

    public function generateUrl($publicId, $options = [])
    {
        return cloudinary_url($publicId, array_merge([
            'quality' => 'auto',
            'fetch_format' => 'auto',
        ], $options));
    }
}
```

---

## 11. Testing Strategy

### 11.1 Backend Testing (PHPUnit)

#### Product Model Tests
```php
<?php

namespace Tests\Unit;

use App\Models\Category;
use App\Models\Product;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ProductTest extends TestCase
{
    use RefreshDatabase;

    /** @test */
    public function it_can_create_a_product()
    {
        $category = Category::factory()->create();

        $product = Product::factory()->create([
            'category_id' => $category->id,
            'name' => 'Test Flower',
            'base_price' => 100000,
        ]);

        $this->assertInstanceOf(Product::class, $product);
        $this->assertEquals('Test Flower', $product->name);
        $this->assertEquals(100000, $product->base_price);
        $this->assertEquals($category->id, $product->category_id);
    }

    /** @test */
    public function it_generates_slug_automatically()
    {
        $product = Product::factory()->create([
            'name' => 'Beautiful Korean Rose',
        ]);

        $this->assertEquals('beautiful-korean-rose', $product->slug);
    }

    /** @test */
    public function it_can_check_if_product_is_in_stock()
    {
        $product = Product::factory()->create([
            'stock_quantity' => 10,
            'track_stock' => true,
        ]);

        $this->assertTrue($product->hasEnoughStock(5));
        $this->assertTrue($product->hasEnoughStock(10));
        $this->assertFalse($product->hasEnoughStock(15));
    }

    /** @test */
    public function it_can_decrease_stock()
    {
        $product = Product::factory()->create([
            'stock_quantity' => 20,
            'track_stock' => true,
        ]);

        $product->decreaseStock(5);

        $this->assertEquals(15, $product->fresh()->stock_quantity);
    }

    /** @test */
    public function it_belongs_to_category()
    {
        $category = Category::factory()->create();
        $product = Product::factory()->create(['category_id' => $category->id]);

        $this->assertInstanceOf(Category::class, $product->category);
        $this->assertEquals($category->id, $product->category->id);
    }
}
```

#### API Tests
```php
<?php

namespace Tests\Feature\Api;

use App\Models\Product;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ProductApiTest extends TestCase
{
    use RefreshDatabase;

    /** @test */
    public function it_can_list_products()
    {
        Product::factory()->count(15)->create();

        $response = $this->getJson('/api/products');

        $response->assertStatus(200)
                ->assertJsonStructure([
                    'data' => [
                        '*' => [
                            'id',
                            'name',
                            'slug',
                            'price',
                            'category',
                            'image_url'
                        ]
                    ],
                    'meta' => [
                        'current_page',
                        'last_page',
                        'per_page',
                        'total'
                    ]
                ]);
    }

    /** @test */
    public function it_can_search_products()
    {
        Product::factory()->create([
            'name' => 'Beautiful Red Rose',
            'description' => 'Perfect for valentine\'s day'
        ]);

        Product::factory()->create([
            'name' => 'White Lily',
            'description' => 'Elegant flower decoration'
        ]);

        $response = $this->getJson('/api/products/search?q=rose');

        $response->assertStatus(200)
                ->assertJsonCount(1, 'data')
                ->assertJsonFragment(['name' => 'Beautiful Red Rose']);
    }

    /** @test */
    public function it_can_show_product_details()
    {
        $product = Product::factory()
            ->hasImages(3)
            ->hasVariants(2)
            ->create();

        $response = $this->getJson("/api/products/{$product->slug}");

        $response->assertStatus(200)
                ->assertJsonStructure([
                    'id',
                    'name',
                    'slug',
                    'description',
                    'price',
                    'category',
                    'images',
                    'variants',
                    'is_in_stock',
                    'rating'
                ]);
    }
}
```

### 11.2 Frontend Testing (Jest)

#### Component Tests
```javascript
// tests/js/components/ProductCard.test.js
import { mount } from '@vue/test-utils'
import ProductCard from '@/components/product/ProductCard.vue'
import { createPinia, setActivePinia } from 'pinia'

describe('ProductCard', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('renders product information correctly', () => {
    const product = {
      id: 1,
      name: 'Beautiful Korean Rose',
      slug: 'beautiful-korean-rose',
      price: 150000,
      category: { name: 'Roses' },
      image: 'https://example.com/image.jpg',
      short_description: 'A beautiful rose arrangement',
      is_featured: true,
      rating: 4.5
    }

    const wrapper = mount(ProductCard, {
      props: { product }
    })

    expect(wrapper.text()).toContain('Beautiful Korean Rose')
    expect(wrapper.text()).toContain('Roses')
    expect(wrapper.text()).toContain('A beautiful rose arrangement')
    expect(wrapper.text()).toContain('4.5')
    expect(wrapper.text()).toContain('Featured')
  })

  it('formats price correctly', () => {
    const product = {
      id: 1,
      name: 'Test Product',
      price: 150000,
      category: { name: 'Test' },
      image: 'https://example.com/image.jpg'
    }

    const wrapper = mount(ProductCard, {
      props: { product }
    })

    expect(wrapper.text()).toContain('Rp 150.000')
  })

  it('handles click events correctly', async () => {
    const product = {
      id: 1,
      name: 'Test Product',
      price: 150000,
      category: { name: 'Test' },
      image: 'https://example.com/image.jpg'
    }

    const wrapper = mount(ProductCard, {
      props: { product },
      global: {
        mocks: {
          route: (name, params) => `/products/${params.slug}`
        }
      }
    })

    const viewDetailsButton = wrapper.find('a')
    expect(viewDetailsButton.exists()).toBe(true)
    expect(viewDetailsButton.text()).toContain('View Details')
  })
})
```

#### Store Tests
```javascript
// tests/js/stores/cart.test.js
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from '@/stores/cart'
import axios from 'axios'

jest.mock('axios')

describe('Cart Store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    axios.mockClear()
  })

  it('initializes with empty cart', () => {
    const cart = useCartStore()

    expect(cart.items).toEqual([])
    expect(cart.itemCount).toBe(0)
    expect(cart.subtotal).toBe(0)
    expect(cart.total).toBe(0)
    expect(cart.hasItems).toBe(false)
  })

  it('calculates item count correctly', () => {
    const cart = useCartStore()

    cart.items = [
      { id: 1, quantity: 2 },
      { id: 2, quantity: 3 }
    ]

    expect(cart.itemCount).toBe(5)
    expect(cart.hasItems).toBe(true)
  })

  it('adds item to cart successfully', async () => {
    const cart = useCartStore()

    axios.post.mockResolvedValue({
      data: {
        success: true,
        item: { id: 1, product_id: 1, quantity: 1, price: 100000 }
      }
    })

    await cart.addItem(1)

    expect(axios.post).toHaveBeenCalledWith('/api/cart/items', {
      product_id: 1,
      quantity: 1
    })
    expect(cart.items).toHaveLength(1)
  })

  it('handles cart API errors', async () => {
    const cart = useCartStore()

    axios.post.mockRejectedValue(new Error('Network error'))

    await cart.addItem(1)

    expect(cart.loading).toBe(false)
    expect(cart.items).toHaveLength(0)
  })
})
```

### 11.3 E2E Testing (Cypress)

#### E2E Test Example
```javascript
// cypress/e2e/product-purchase-flow.cy.js
describe('Product Purchase Flow', () => {
  beforeEach(() => {
    // Login and setup test data
    cy.login()
    cy.visit('/')
  })

  it('allows user to browse products and add to cart', () => {
    // View products page
    cy.get('[data-testid="nav-products"]').click()
    cy.url().should('include', '/products')

    // Check products are displayed
    cy.get('[data-testid="product-card"]').should('have.length.greaterThan', 0)

    // Add first product to cart
    cy.get('[data-testid="product-card"]').first().within(() => {
      cy.get('[data-testid="add-to-cart"]').click()
    })

    // Verify cart update
    cy.get('[data-testid="cart-count"]').should('contain', '1')
    cy.get('[data-testid="cart-notification"]').should('be.visible')
      .and('contain', 'Item added to cart successfully')
  })

  it('allows user to complete checkout process', () => {
    // Add product to cart
    cy.addProductToCart()

    // Go to cart
    cy.get('[data-testid="cart-button"]').click()
    cy.url().should('include', '/cart')

    // Verify cart contents
    cy.get('[data-testid="cart-items"]').should('have.length', 1)

    // Start checkout
    cy.get('[data-testid="checkout-button"]').click()
    cy.url().should('include', '/checkout')

    // Fill shipping address
    cy.get('[data-testid="shipping-form"]').within(() => {
      cy.get('[data-testid="recipient-name"]').type('John Doe')
      cy.get('[data-testid="phone"]').type('08123456789')
      cy.get('[data-testid="address"]').type('123 Test Street')
      cy.get('[data-testid="city"]').type('Jakarta')
      cy.get('[data-testid="postal-code"]').type('12345')
    })

    // Select shipping method
    cy.get('[data-testid="shipping-options"]').should('be.visible')
    cy.get('[data-testid="shipping-option"]').first().click()

    // Place order
    cy.get('[data-testid="place-order"]').click()

    // Verify order confirmation
    cy.url().should('include', '/checkout/success')
    cy.get('[data-testid="order-confirmation"]').should('be.visible')
    cy.get('[data-testid="order-number"]').should('not.be.empty')
  })

  it('displays error for invalid checkout data', () => {
    cy.addProductToCart()
    cy.visit('/checkout')

    // Try to place order without filling required fields
    cy.get('[data-testid="place-order"]').click()

    // Verify validation errors
    cy.get('[data-testid="validation-errors"]').should('be.visible')
    cy.get('[data-testid="error-recipient-name"]').should('contain', 'required')
  })
})
```

---

## 12. Deployment Configuration

### 12.1 Production Environment Setup

#### Environment Variables (.env)
```bash
# APP CONFIGURATION
APP_NAME="Thejoflowers"
APP_ENV=production
APP_KEY=base64:your-app-key
APP_DEBUG=false
APP_URL=https://thejoflowers.com

# DATABASE
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=thejoflowers_prod
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

# CACHE
CACHE_DRIVER=redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# QUEUE
QUEUE_CONNECTION=redis

# FILESYSTEM
FILESYSTEM_DISK=public
# Or use s3 for production
FILESYSTEM_CLOUD=s3
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_DEFAULT_REGION=ap-southeast-1
AWS_BUCKET=thejoflowers-bucket
AWS_USE_PATH_STYLE_ENDPOINT=false

# EMAIL
MAIL_MAILER=smtp
MAIL_HOST=your-smtp-host
MAIL_PORT=587
MAIL_USERNAME=your-email@thejoflowers.com
MAIL_PASSWORD=your-email-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=info@thejoflowers.com
MAIL_FROM_NAME="${APP_NAME}"

# MIDTRANS PAYMENT
MIDTRANS_SERVER_KEY=your-midtrans-server-key
MIDTRANS_CLIENT_KEY=your-midtrans-client-key
MIDTRANS_IS_PRODUCTION=true

# RAJAONGKIR SHIPPING
RAJAONGKIR_API_KEY=your-rajaongkir-api-key
RAJAONGKIR_IS_PRODUCTION=true

# CLOUDINARY (Optional)
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
```

#### Dockerfile for Production
```dockerfile
FROM node:18-alpine as frontend-build

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM php:8.2-fpm as backend

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    oniguruma-dev \
    libxml2-dev \
    zip \
    unzip \
    libzip-dev \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd pdo pdo_mysql mysqli zip bcmath opcache

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www

# Copy application files
COPY . .

# Copy built frontend assets
COPY --from=frontend-build /app/public/build /var/www/public/build

# Install PHP dependencies
RUN composer install --no-dev --optimize-autoloader

# Set permissions
RUN chown -R www-data:www-data /var/www \
    && chmod -R 755 /var/www/storage \
    && chmod -R 755 /var/www/bootstrap/cache

# Expose port
EXPOSE 9000

CMD ["php-fpm"]
```

#### Nginx Configuration
```nginx
server {
    listen 80;
    server_name thejoflowers.com www.thejoflowers.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name thejoflowers.com www.thejoflowers.com;

    root /var/www/public;
    index index.php index.html;

    # SSL Configuration
    ssl_certificate /etc/ssl/certs/thejoflowers.crt;
    ssl_certificate_key /etc/ssl/private/thejoflowers.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;

    # Gzip Compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;

    # Laravel routes
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP-FPM
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_read_timeout 300;
    }

    # Static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Content-Type-Options nosniff;
    }

    # Security: Block access to sensitive files
    location ~ /\. {
        deny all;
    }

    location ~ ^/(ENV|env)\.php$ {
        deny all;
    }
}
```

### 12.2 Deployment Script
```bash
#!/bin/bash

# deploy.sh
set -e

echo "🚀 Starting deployment for Thejoflowers..."

# Pull latest changes
git pull origin main

# Install dependencies
echo "📦 Installing dependencies..."
composer install --no-dev --optimize-autoloader
npm ci
npm run build

# Run database migrations
echo "🗄️ Running database migrations..."
php artisan migrate --force

# Clear caches
echo "🧹 Clearing caches..."
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Optimize production
echo "⚡ Optimizing for production..."
php artisan optimize

# Restart services
echo "🔄 Restarting services..."
sudo supervisorctl restart laravel-worker-*
sudo systemctl reload nginx
sudo systemctl reload php8.2-fpm

# Health check
echo "🏥 Running health check..."
curl -f http://localhost/health || exit 1

echo "✅ Deployment completed successfully!"
```

### 12.3 Monitoring & Logging

#### Laravel Telescope Configuration
```php
// config/telescope.php
'watchers' => [
    Watchers\CacheWatcher::class => env('TELESCOPE_CACHE_WATCHER', true),
    Watchers\CommandWatcher::class => env('TELESCOPE_COMMAND_WATCHER', true),
    Watchers\DumpWatcher::class => env('TELESCOPE_DUMP_WATCHER', true),
    Watchers\EventWatcher::class => env('TELESCOPE_EVENT_WATCHER', true),
    Watchers\ExceptionWatcher::class => env('TELESCOPE_EXCEPTION_WATCHER', true),
    Watchers\JobWatcher::class => env('TELESCOPE_JOB_WATCHER', true),
    Watchers\LogWatcher::class => env('TELESCOPE_LOG_WATCHER', true),
    Watchers\MailWatcher::class => env('TELESCOPE_MAIL_WATCHER', true),
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created', 'eloquent.updated', 'eloquent.deleted'],
    ],
    Watchers\NotificationWatcher::class => env('TELESCOPE_NOTIFICATION_WATCHER', true),
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 100,
    ],
    Watchers\RedisWatcher::class => env('TELESCOPE_REDIS_WATCHER', true),
    Watchers\RequestWatcher::class => env('TELESCOPE_REQUEST_WATCHER', true),
    Watchers\GateWatcher::class => [
        'enabled' => env('TELESCOPE_GATE_WATCHER', true),
        'ignore_abilities' => [],
        'ignore_packages' => true,
    ],
    Watchers\ScheduleWatcher::class => env('TELESCOPE_SCHEDULE_WATCHER', true),
],
```

#### Health Check Endpoint
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;

class HealthController extends Controller
{
    public function check(Request $request)
    {
        $checks = [
            'database' => $this->checkDatabase(),
            'cache' => $this->checkCache(),
            'storage' => $this->checkStorage(),
            'external_apis' => $this->checkExternalApis(),
        ];

        $status = collect($checks)->every(fn($check) => $check['status']) ? 'healthy' : 'unhealthy';
        $statusCode = $status === 'healthy' ? 200 : 503;

        return response()->json([
            'status' => $status,
            'timestamp' => now()->toISOString(),
            'checks' => $checks,
        ], $statusCode);
    }

    private function checkDatabase()
    {
        try {
            DB::connection()->getPdo();
            return ['status' => true, 'message' => 'Database connection successful'];
        } catch (\Exception $e) {
            return ['status' => false, 'message' => 'Database connection failed: ' . $e->getMessage()];
        }
    }

    private function checkCache()
    {
        try {
            $key = 'health_check_' . time();
            Cache::put($key, 'test', 60);
            $value = Cache::get($key);
            Cache::forget($key);

            return $value === 'test'
                ? ['status' => true, 'message' => 'Cache working correctly']
                : ['status' => false, 'message' => 'Cache read/write failed'];
        } catch (\Exception $e) {
            return ['status' => false, 'message' => 'Cache error: ' . $e->getMessage()];
        }
    }

    private function checkStorage()
    {
        try {
            $testFile = 'health_check_' . time() . '.txt';
            Storage::put($testFile, 'health check');
            $exists = Storage::exists($testFile);
            Storage::delete($testFile);

            return $exists
                ? ['status' => true, 'message' => 'Storage working correctly']
                : ['status' => false, 'message' => 'Storage read/write failed'];
        } catch (\Exception $e) {
            return ['status' => false, 'message' => 'Storage error: ' . $e->getMessage()];
        }
    }

    private function checkExternalApis()
    {
        $results = [];

        // Check Midtrans
        try {
            $response = \Http::timeout(5)->get('https://api.sandbox.midtrans.com/v2/status/b2214c36-6314-4553-9bf3-0c8b6b6c5d33/status', [], [
                'Authorization' => 'Basic ' . base64_encode(config('services.midtrans.server_key') . ':')
            ]);
            $results['midtrans'] = $response->successful();
        } catch (\Exception $e) {
            $results['midtrans'] = false;
        }

        // Check RajaOngkir
        try {
            $response = \Http::timeout(5)->withHeaders([
                'key' => config('services.rajaongkir.api_key')
            ])->get('https://api.rajaongkir.com/starter/province');
            $results['rajaongkir'] = $response->successful();
        } catch (\Exception $e) {
            $results['rajaongkir'] = false;
        }

        $allWorking = collect($results)->every(fn($result) => $result);

        return [
            'status' => $allWorking,
            'message' => $allWorking ? 'All external APIs working' : 'Some external APIs failed',
            'details' => $results
        ];
    }
}
```

---

## 13. Financial Module Specification

### 13.1 Auto-Income System (Midtrans Callback)

#### Payment Observer
```php
<?php

namespace App\Observers;

use App\Models\Order;
use App\Models\Payment;
use App\Models\IncomeRecord;
use App\Services\MidtransService;
use Illuminate\Support\Facades\Log;

class PaymentObserver
{
    public function updated(Payment $payment)
    {
        if ($payment->wasChanged('status') && $payment->status === 'success') {
            $this->recordIncome($payment);
            $this->updateOrderFinancials($payment);
        }
    }

    private function recordIncome(Payment $payment)
    {
        try {
            IncomeRecord::create([
                'order_id' => $payment->order_id,
                'source' => 'midtrans',
                'gateway_transaction_id' => $payment->gateway_transaction_id,
                'amount' => $payment->amount,
                'payment_method' => $payment->payment_type,
                'status' => 'received',
                'received_at' => now(),
                'description' => "Payment received for order #{$payment->order->order_number}",
            ]);

            Log::info("Income recorded for order #{$payment->order->order_number}");
        } catch (\Exception $e) {
            Log::error("Failed to record income for payment #{$payment->id}: " . $e->getMessage());
        }
    }

    private function updateOrderFinancials(Payment $payment)
    {
        $order = $payment->order;

        $order->update([
            'payment_status' => 'paid',
            'paid_at' => now(),
            'financial_status' => 'completed'
        ]);
    }
}
```

#### Income Record Model
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class IncomeRecord extends Model
{
    protected $fillable = [
        'order_id',
        'source',
        'gateway_transaction_id',
        'amount',
        'payment_method',
        'status',
        'received_at',
        'description'
    ];

    protected $casts = [
        'amount' => 'decimal:2',
        'received_at' => 'datetime',
    ];

    // Relationships
    public function order()
    {
        return $this->belongsTo(Order::class);
    }

    // Scopes
    public function scopeSuccessful($query)
    {
        return $query->where('status', 'received');
    }

    public function scopeByDateRange($query, $startDate, $endDate)
    {
        return $query->whereBetween('received_at', [$startDate, $endDate]);
    }

    public function scopeBySource($query, $source)
    {
        return $query->where('source', $source);
    }
}
```

### 13.2 Manual Expenses Input

#### Expense Management Controller
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Expense;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;

class ExpenseController extends Controller
{
    public function index(Request $request)
    {
        $expenses = Expense::with(['creator'])
            ->when($request->category, function ($query, $category) {
                $query->where('category', $category);
            })
            ->when($request->date_from, function ($query, $dateFrom) {
                $query->whereDate('date', '>=', $dateFrom);
            })
            ->when($request->date_to, function ($query, $dateTo) {
                $query->whereDate('date', '<=', $dateTo);
            })
            ->orderBy('date', 'desc')
            ->paginate(20);

        $categories = Expense::select('category')
            ->distinct()
            ->pluck('category');

        return inertia('Admin/Expenses/Index', [
            'expenses' => $expenses,
            'categories' => $categories,
            'filters' => $request->only(['category', 'date_from', 'date_to']),
        ]);
    }

    public function create()
    {
        $categories = [
            'operations' => 'Operations',
            'marketing' => 'Marketing',
            'inventory' => 'Inventory',
            'utilities' => 'Utilities',
            'salaries' => 'Salaries',
            'rent' => 'Rent',
            'maintenance' => 'Maintenance',
            'other' => 'Other'
        ];

        return inertia('Admin/Expenses/Create', compact('categories'));
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'description' => 'required|string|max:255',
            'amount' => 'required|numeric|min:0',
            'category' => 'required|string|max:100',
            'date' => 'required|date|before_or_equal:today',
            'receipt_image' => 'nullable|image|mimes:jpeg,png,jpg,pdf|max:5120',
            'notes' => 'nullable|string|max:1000',
        ]);

        $expense = new Expense($validated);
        $expense->created_by = auth()->id();

        if ($request->hasFile('receipt_image')) {
            $path = $request->file('receipt_image')->store('receipts', 'public');
            $expense->receipt_image = $path;
        }

        $expense->save();

        return redirect()->route('admin.expenses.index')
            ->with('success', 'Expense recorded successfully');
    }

    public function show(Expense $expense)
    {
        $expense->load(['creator']);

        return inertia('Admin/Expenses/Show', compact('expense'));
    }

    public function edit(Expense $expense)
    {
        $categories = [
            'operations' => 'Operations',
            'marketing' => 'Marketing',
            'inventory' => 'Inventory',
            'utilities' => 'Utilities',
            'salaries' => 'Salaries',
            'rent' => 'Rent',
            'maintenance' => 'Maintenance',
            'other' => 'Other'
        ];

        return inertia('Admin/Expenses/Edit', [
            'expense' => $expense,
            'categories' => $categories,
        ]);
    }

    public function update(Request $request, Expense $expense)
    {
        $validated = $request->validate([
            'description' => 'required|string|max:255',
            'amount' => 'required|numeric|min:0',
            'category' => 'required|string|max:100',
            'date' => 'required|date|before_or_equal:today',
            'receipt_image' => 'nullable|image|mimes:jpeg,png,jpg,pdf|max:5120',
            'notes' => 'nullable|string|max:1000',
        ]);

        if ($request->hasFile('receipt_image')) {
            // Delete old receipt if exists
            if ($expense->receipt_image) {
                Storage::disk('public')->delete($expense->receipt_image);
            }

            $path = $request->file('receipt_image')->store('receipts', 'public');
            $validated['receipt_image'] = $path;
        }

        $expense->update($validated);

        return redirect()->route('admin.expenses.index')
            ->with('success', 'Expense updated successfully');
    }

    public function destroy(Expense $expense)
    {
        if ($expense->receipt_image) {
            Storage::disk('public')->delete($expense->receipt_image);
        }

        $expense->delete();

        return redirect()->route('admin.expenses.index')
            ->with('success', 'Expense deleted successfully');
    }
}
```

### 13.3 Sales Recap & Financial Reports

#### Report Controller
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Order;
use App\Models\IncomeRecord;
use App\Models\Expense;
use App\Models\Product;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Carbon\Carbon;

class ReportController extends Controller
{
    public function dashboard()
    {
        // Today's summary
        $today = now();
        $todayIncome = IncomeRecord::whereDate('received_at', $today)->sum('amount');
        $todayExpenses = Expense::whereDate('date', $today)->sum('amount');
        $todayOrders = Order::whereDate('created_at', $today)->count();

        // This month summary
        $thisMonth = Carbon::now()->startOfMonth();
        $monthIncome = IncomeRecord::whereDate('received_at', '>=', $thisMonth)->sum('amount');
        $monthExpenses = Expense::whereDate('date', '>=', $thisMonth)->sum('amount');
        $monthOrders = Order::whereDate('created_at', '>=', $thisMonth)->count();

        // Recent transactions
        $recentOrders = Order::with(['user', 'items.product'])
            ->orderBy('created_at', 'desc')
            ->take(10)
            ->get();

        return inertia('Admin/Reports/Dashboard', [
            'todaySummary' => [
                'income' => $todayIncome,
                'expenses' => $todayExpenses,
                'profit' => $todayIncome - $todayExpenses,
                'orders' => $todayOrders,
            ],
            'monthSummary' => [
                'income' => $monthIncome,
                'expenses' => $monthExpenses,
                'profit' => $monthIncome - $monthExpenses,
                'orders' => $monthOrders,
            ],
            'recentOrders' => $recentOrders,
        ]);
    }

    public function salesReport(Request $request)
    {
        $period = $request->get('period', 'month'); // day, week, month, year
        $startDate = $this->getStartDate($period);
        $endDate = now();

        // Sales data
        $salesData = Order::whereBetween('created_at', [$startDate, $endDate])
            ->where('status', '!=', 'cancelled')
            ->selectRaw('DATE(created_at) as date, COUNT(*) as orders, SUM(total_amount) as revenue')
            ->groupBy('date')
            ->orderBy('date')
            ->get();

        // Top products
        $topProducts = DB::table('order_items')
            ->join('orders', 'order_items.order_id', '=', 'orders.id')
            ->join('products', 'order_items.product_id', '=', 'products.id')
            ->whereBetween('orders.created_at', [$startDate, $endDate])
            ->where('orders.status', '!=', 'cancelled')
            ->selectRaw('
                order_items.product_name,
                SUM(order_items.quantity) as total_quantity,
                SUM(order_items.total_price) as total_revenue,
                COUNT(DISTINCT orders.id) as unique_orders
            ')
            ->groupBy('order_items.product_id', 'order_items.product_name')
            ->orderBy('total_quantity', 'desc')
            ->take(10)
            ->get();

        // Payment methods breakdown
        $paymentMethods = IncomeRecord::whereBetween('received_at', [$startDate, $endDate])
            ->selectRaw('payment_method, COUNT(*) as count, SUM(amount) as total')
            ->groupBy('payment_method')
            ->get();

        return inertia('Admin/Reports/Sales', [
            'salesData' => $salesData,
            'topProducts' => $topProducts,
            'paymentMethods' => $paymentMethods,
            'period' => $period,
            'dateRange' => [
                'start' => $startDate->toDateString(),
                'end' => $endDate->toDateString(),
            ],
        ]);
    }

    public function incomeExpenseReport(Request $request)
    {
        $startDate = $request->get('start_date', Carbon::now()->startOfMonth()->toDateString());
        $endDate = $request->get('end_date', Carbon::now()->toDateString());

        $start = Carbon::parse($startDate);
        $end = Carbon::parse($endDate);

        // Daily income and expenses
        $dailyData = [];
        $currentDate = $start->copy();

        while ($currentDate <= $end) {
            $income = IncomeRecord::whereDate('received_at', $currentDate)->sum('amount');
            $expenses = Expense::whereDate('date', $currentDate)->sum('amount');

            $dailyData[] = [
                'date' => $currentDate->toDateString(),
                'income' => $income,
                'expenses' => $expenses,
                'profit' => $income - $expenses,
            ];

            $currentDate->addDay();
        }

        // Category breakdown
        $expenseCategories = Expense::whereBetween('date', [$startDate, $endDate])
            ->selectRaw('category, COUNT(*) as count, SUM(amount) as total')
            ->groupBy('category')
            ->orderBy('total', 'desc')
            ->get();

        // Summary
        $totalIncome = IncomeRecord::whereBetween('received_at', [$startDate, $endDate])->sum('amount');
        $totalExpenses = Expense::whereBetween('date', [$startDate, $endDate])->sum('amount');
        $netProfit = $totalIncome - $totalExpenses;

        return inertia('Admin/Reports/IncomeExpense', [
            'dailyData' => $dailyData,
            'expenseCategories' => $expenseCategories,
            'summary' => [
                'totalIncome' => $totalIncome,
                'totalExpenses' => $totalExpenses,
                'netProfit' => $netProfit,
            ],
            'filters' => [
                'start_date' => $startDate,
                'end_date' => $endDate,
            ],
        ]);
    }

    public function cashflowReport(Request $request)
    {
        $period = $request->get('period', 'month');
        $months = $request->get('months', 12);

        $cashflowData = [];
        $startDate = Carbon::now()->subMonths($months)->startOfMonth();

        for ($i = 0; $i < $months; $i++) {
            $monthStart = $startDate->copy()->addMonths($i);
            $monthEnd = $monthStart->copy()->endOfMonth();

            $income = IncomeRecord::whereBetween('received_at', [$monthStart, $monthEnd])->sum('amount');
            $expenses = Expense::whereBetween('date', [$monthStart, $monthEnd])->sum('amount');
            $cashflow = $income - $expenses;

            $cashflowData[] = [
                'month' => $monthStart->format('M Y'),
                'income' => $income,
                'expenses' => $expenses,
                'cashflow' => $cashflow,
            ];
        }

        return inertia('Admin/Reports/Cashflow', [
            'cashflowData' => $cashflowData,
            'period' => $period,
            'months' => $months,
        ]);
    }

    public function exportReport(Request $request)
    {
        $type = $request->get('type'); // sales, income_expense, cashflow
        $format = $request->get('format', 'excel'); // excel, pdf

        // Implementation depends on export library (e.g., Laravel Excel, DomPDF)

        switch ($type) {
            case 'sales':
                return $this->exportSalesReport($format, $request);
            case 'income_expense':
                return $this->exportIncomeExpenseReport($format, $request);
            case 'cashflow':
                return $this->exportCashflowReport($format, $request);
            default:
                return back()->with('error', 'Invalid report type');
        }
    }

    private function getStartDate($period)
    {
        return match ($period) {
            'day' => now()->subDays(1),
            'week' => now()->subWeeks(1),
            'month' => now()->subMonth(),
            'year' => now()->subYear(),
            default => now()->subMonth(),
        };
    }
}
```

### 13.4 Export Functionality

#### Laravel Excel Export Classes
```php
<?php

namespace App\Exports;

use App\Models\Order;
use Maatwebsite\Excel\Concerns\FromQuery;
use Maatwebsite\Excel\Concerns\WithMapping;
use Maatwebsite\Excel\Concerns\WithHeadings;
use Maatwebsite\Excel\Concerns\ShouldAutoSize;
use Maatwebsite\Excel\Concerns\WithStyles;
use PhpOffice\PhpSpreadsheet\Worksheet\Worksheet;

class SalesReportExport implements FromQuery, WithMapping, WithHeadings, ShouldAutoSize, WithStyles
{
    protected $startDate;
    protected $endDate;

    public function __construct($startDate, $endDate)
    {
        $this->startDate = $startDate;
        $this->endDate = $endDate;
    }

    public function query()
    {
        return Order::with(['user', 'items.product'])
            ->whereBetween('created_at', [$this->startDate, $this->endDate])
            ->where('status', '!=', 'cancelled');
    }

    public function map($order): array
    {
        return [
            $order->order_number,
            $order->created_at->format('Y-m-d H:i:s'),
            $order->user->name,
            $order->user->email,
            $order->total_amount,
            $order->status,
            $order->payment->status ?? 'pending',
            $order->items->count(),
            $order->items->sum('quantity'),
        ];
    }

    public function headings(): array
    {
        return [
            'Order Number',
            'Date',
            'Customer Name',
            'Customer Email',
            'Total Amount',
            'Order Status',
            'Payment Status',
            'Items Count',
            'Total Quantity',
        ];
    }

    public function styles(Worksheet $sheet)
    {
        return [
            1 => ['font' => ['bold' => true]],
        ];
    }
}
```

---

## 14. Conclusion

This Technical Specification document provides a comprehensive blueprint for developing "Thejoflowers" - a Korean-style florist marketplace built on Laravel 11 + Vue 3 with Inertia.js. The specification covers:

### 14.1 Key Features Implemented
- **Company Profile**: Professional landing pages, about, contact, and gallery
- **E-commerce**: Complete product catalog, cart, checkout, and payment integration
- **Admin Dashboard**: Product management, order processing, financial reports
- **Multi-language**: Indonesian/English support with Laravel localization
- **Payment Integration**: Midtrans Snap for secure online payments
- **Shipping Integration**: RajaOngkir for accurate shipping cost calculation
- **Financial Module**: Auto-income recording, manual expenses, comprehensive reporting
- **Korean Design Theme**: "Sky Bloom Garden" aesthetic with specific color palette and components

### 14.2 Technical Strengths
- **Scalable Architecture**: Modular, maintainable codebase following Laravel best practices
- **Performance Optimized**: Caching strategies, database optimization, lazy loading
- **Security Focused**: Input validation, XSS protection, CSRF tokens, rate limiting
- **Testing Coverage**: Unit, feature, and E2E tests for reliability
- **Production Ready**: Docker containerization, deployment scripts, monitoring

### 14.3 Development Guidelines
- Follow Laravel conventions and Vue 3 Composition API patterns
- Implement comprehensive error handling and logging
- Maintain clean separation of concerns
- Use semantic HTML and accessible design principles
- Optimize for mobile-first responsive design
- Implement proper SEO optimization

### 14.4 Next Steps
1. Set up development environment with Laravel Sail/Docker
2. Install and configure third-party services (Midtrans, RajaOngkir)
3. Implement core models and migrations
4. Build authentication and authorization system
5. Develop frontend components following design specifications
6. Implement API endpoints and business logic
7. Set up testing suite
8. Configure deployment pipeline

This specification provides all necessary technical details to successfully build and deploy Thejoflowers marketplace application with the exact requirements specified for the Korean florist theme and bilingual functionality.