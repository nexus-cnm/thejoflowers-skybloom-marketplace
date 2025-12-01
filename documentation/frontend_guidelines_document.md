# Frontend Guideline Document for thejoflowers-skybloom-marketplace

This document outlines the frontend architecture, design principles, and technologies used in the **thejoflowers-skybloom-marketplace** project. It serves as a clear, step-by-step guide that anyone can follow—no deep technical background required.

## 1. Frontend Architecture

### 1.1 Overview
- **Next.js (App Router)**: Our core framework. It supports server-side rendering (SSR), static site generation (SSG), and client-side interactivity using a file-based routing system.
- **TypeScript**: Provides type safety, better tooling, and clearer code contracts.
- **Tailwind CSS**: A utility-first CSS framework for rapid UI building and consistent styling.
- **Shadcn/ui + Radix UI**: A set of accessible, pre-built UI components styled with Tailwind.
- **next-themes**: Manages light/dark mode toggling using CSS variables.
- **Better Auth**: A hosted service for secure sign-up, sign-in, and session management.
- **Drizzle ORM + PostgreSQL**: A type-safe database layer, running on PostgreSQL.
- **Docker**: Ensures consistent development and production environments.
- **Vercel**: Our deployment target, optimized for Next.js apps.

### 1.2 Scalability, Maintainability & Performance
- **Modular structure**: Separating pages, layouts, components, database logic, and utilities makes it easy to find and update code.
- **Server & client components**: Next.js lets us decide whether a component runs on the server (faster initial load, smaller JS bundle) or the client (interactive behavior).
- **Type safety**: Everywhere we use TypeScript and Drizzle, we catch errors at compile time rather than at runtime.
- **Utility CSS**: Tailwind’s purge mechanism removes unused styles, keeping CSS bundles small.
- **Containerization**: Docker ensures that “it works on my machine” is not a problem when you onboard new developers or deploy.

## 2. Design Principles

### 2.1 Key Principles
1. **Usability**: Clear navigation, consistent UI patterns, and intuitive interactions.
2. **Accessibility (A11y)**: All core components come from Shadcn/ui (built on Radix), which follows WAI-ARIA best practices.
3. **Responsiveness**: Mobile-first design that adapts seamlessly to desktop screens.
4. **Performance**: Minimizing bundle size, leveraging SSR, and prioritizing critical rendering paths.
5. **Consistency**: Common styling conventions, shared components, and global theming.
6. **Security**: Relying on Better Auth for hardened authentication flows and server-side checks.

### 2.2 Applying These Principles
- **Forms & Buttons**: Use accessible labels, focus outlines, and ARIA attributes where needed.
- **Layout**: Utilizes Tailwind’s responsive utilities (`sm:`, `md:`, `lg:`) to adjust grids, margins, and font sizes.
- **Feedback**: Clear loading spinners, error messages, and success confirmations.

## 3. Styling and Theming

### 3.1 Styling Approach
- **Utility-first (Tailwind CSS)**: Write styles directly in markup using small, composable classes (e.g., `px-4 py-2 bg-primary rounded`).
- **Global CSS variables**: Define color, spacing, and typography variables in `globals.css`.
- **No extra pre-processor**: Tailwind and CSS variables handle everything.

### 3.2 Theming
- **Light & Dark modes**: Controlled by `next-themes`. Switching themes updates a top-level CSS class (`<body class="dark">`) and swaps variable values.

### 3.3 Visual Style
- **Modern flat design**: Clean, minimal, subtle shadows, rounded corners.
- **Color Palette** (defined in `tailwind.config.ts` and `globals.css`):
  • --color-bg:    #F8FAFC (light), #1E293B (dark)
  • --color-surface: #FFFFFF (light), #374151 (dark)
  • --color-primary: #3B82F6
  • --color-primary-hover: #60A5FA
  • --color-secondary: #10B981
  • --color-accent:   #6366F1
  • --color-text-primary: #111827 (light), #F8FAFC (dark)
  • --color-text-secondary: #6B7280
  • --color-error:   #EF4444

### 3.4 Typography
- **Font Family**: ‘Inter’, sans-serif (loaded via a web font). System fallback: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto`.
- **Font Scale**: Base font size 16px, headings follow a 1.25 modular scale.

## 4. Component Structure

### 4.1 Directory Layout
```
/components
  /ui        ← Shadcn/ui wrappers (Button, Input, Card)
  auth-buttons.tsx
  app-sidebar.tsx
  theme-toggle.tsx
/app
  layout.tsx
  page.tsx
  /dashboard
  /sign-in
  /sign-up
/db
  schema.ts
  index.ts
/lib
  auth.ts
  auth-client.ts
  utils.ts
```

### 4.2 Reusability & Maintainability
- **Single responsibility**: Each component does one thing (e.g., `Button`, `Form`, `Sidebar`).
- **Composition**: Build complex UIs by combining simple components.
- **Server vs. client**: Use `"use client"` at the top of files that need browser APIs or interactivity.

## 5. State Management

### 5.1 Current Approach
- **Local state**: React’s `useState`, `useEffect` for form inputs, toggle states, etc.
- **Context API**: Behind `next-themes` and any global settings (e.g., user session via Better Auth client).
- **Server components**: Fetch data directly (Drizzle ORM calls) and pass props to child components.

### 5.2 Sharing State
- **Props drilling**: Used sparingly for small trees.
- **Context**: For theme mode and authentication status.

### 5.3 Future Scaling
- If UI complexity grows (shopping cart, multi-step flows), consider lightweight libraries like **Zustand** or **Jotai**.

## 6. Routing and Navigation

### 6.1 File-Based Routing (App Router)
- Each folder under `app/` maps to a route.
  • `/app/sign-in/page.tsx` → `/sign-in`
  • `/app/dashboard/layout.tsx` → wraps all `/dashboard/*` routes

### 6.2 Nested Layouts
- **Global layout**: `app/layout.tsx` includes site header and footer.
- **Dashboard layout**: `app/dashboard/layout.tsx` adds a sidebar and dashboard nav.

### 6.3 Client-Side Transitions
- **`next/link`** for internal links—preloads on hover.

## 7. Performance Optimization

### 7.1 Code Splitting & Lazy Loading
- Each route and dynamic import automatically creates a separate JavaScript chunk.
- Use `next/dynamic` for rarely used components.

### 7.2 Image & Asset Optimization
- **next/image** for responsive, optimized images.
- Purging unused CSS classes in production.

### 7.3 Server Components
- Offload data fetching to the server—smaller client bundles and faster time-to-interactive.

### 7.4 Caching & CDN
- Vercel’s global CDN for serving static assets.
- Set up HTTP cache headers for images and API responses.

## 8. Testing and Quality Assurance

### 8.1 Unit & Integration Testing
- **Jest** or **Vitest** + **React Testing Library** for:
  • Utility functions (`utils.ts`)
  • Individual components (Button, Input, Form)
  • Hooks and context behaviors

### 8.2 End-to-End (E2E) Testing
- **Cypress** or **Playwright** for critical user flows:
  • Sign-up / Sign-in
  • Theme toggling
  • Dashboard navigation

### 8.3 Linting & Formatting
- **ESLint** with TypeScript rules.
- **Prettier** for consistent code style.
- Integrate into CI (GitHub Actions or similar).

### 8.4 Type Checking
- **`tsc --noEmit`** in CI to catch type errors.

## 9. Conclusion and Frontend Summary

This **thejoflowers-skybloom-marketplace** frontend is built for clarity, consistency, and performance. By combining Next.js, TypeScript, Tailwind CSS, Shadcn/ui, and Better Auth, we achieve:

- **Scalable architecture** that separates concerns.
- **Maintainable code** with reusable components and type safety.
- **Fast user experiences** via SSR, code splitting, and optimized assets.
- **Accessible, responsive UIs** that work across devices and support light/dark modes.

Following these guidelines ensures new features can be added confidently and that onboarded team members have a clear roadmap for development, styling, testing, and deployment. Enjoy building your marketplace!