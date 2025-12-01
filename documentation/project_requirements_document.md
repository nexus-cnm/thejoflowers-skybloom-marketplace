# Project Requirements Document: thejoflowers-skybloom-marketplace

## 1. Project Overview

The **thejoflowers-skybloom-marketplace** project is a Next.js–based starter template designed to kickstart the development of a full-stack online marketplace. It provides a ready-made foundation that includes user authentication (sign-up, sign-in, sign-out), a responsive and accessible UI (light/dark modes), a modular dashboard layout, database connectivity, and deployment configurations. By bundling these essentials into one opinionated, production-ready boilerplate, developers can skip repetitive setup tasks and focus immediately on building marketplace-specific features.

This template is built to solve the common pain point of “rewriting the same setup over and over” whenever a new marketplace project starts. The key objectives are:

• Speed: Reduce initial setup time from days to hours.  
• Consistency: Enforce best practices in routing, styling, and data access.  
• Maintainability: Leverage TypeScript, modular components, and clear folder structure for long-term ease of use.  
• Deployability: Offer Docker and Vercel configurations so that teams can ship to production with minimal DevOps overhead.

**Success Criteria**

1. A developer can clone the repo, configure `.env` variables, and have a working app in under 30 minutes.  
2. Core features—authentication, theming, dashboard—work reliably in both local and Vercel environments.  
3. The template demonstrates clear code organization that new team members can understand in under an hour.

---

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1.0)**

- User Authentication via Better Auth (sign-up, sign-in, sign-out).  
- Responsive UI with Tailwind CSS and CSS variables for light/dark themes.  
- Theme toggler using `next-themes`.  
- Modular dashboard structure under `app/dashboard`, including sidebar navigation.  
- Database integration: PostgreSQL + Drizzle ORM (schema and client setup).  
- Reusable UI components via Shadcn/ui and Radix UI primitives.  
- API routes for authentication (`app/api/auth/[...all]/route.ts`).  
- Dockerfile and (optional) `docker-compose.yml` for containerized development.  
- Vercel configuration for seamless deployment.  
- Environment variable management (`.env` usage).  

**Out-of-Scope (Future Phases)**

- Product catalog CRUD (listing, search, filters).  
- Shopping cart and checkout/payment integration.  
- Order management workflows.  
- Messaging between buyers and sellers.  
- Admin panel with user roles and permissions.  
- Analytics dashboards/metrics.  
- Internationalization (i18n) or multi-language support.  
- Automated tests (unit/integration) and CI pipelines—though recommended.  

---

## 3. User Flow

**New Visitor to Dashboard**

A new user lands on the homepage (`/`), sees a hero section (placeholder) with “Sign Up” and “Sign In” buttons. Clicking “Sign Up” opens the sign-up page (`/sign-up`), where the user enters email, password, and submits. The form posts to the catch-all API route under `app/api/auth/[...all]/route.ts`. On successful registration, Better Auth creates a session and redirects the user to the dashboard (`/dashboard`). The dashboard layout displays a left sidebar (Profile, Settings, etc.) and a main content area saying “Welcome to your dashboard.”

**Returning User Journey**

A returning user clicks “Sign In,” fills out credentials on `/sign-in`, and is authenticated via the same catch-all route. Once inside `/dashboard`, they can toggle between light/dark mode using the theme switch in the header. The sidebar allows navigation to different dashboard sections (currently placeholders). To sign out, the user clicks the “Sign Out” button, which calls the API route and returns them to the homepage in an unauthenticated state.

---

## 4. Core Features

- **Authentication Module**: Better Auth integration for sign-up, sign-in, sign-out, session management.  
- **Responsive Theming**: Light/dark mode support using Tailwind CSS, CSS variables, and `next-themes`.  
- **Dashboard Layout**: Reusable layout component with sidebar and header, scoped under `app/dashboard`.  
- **Database Layer**: PostgreSQL schema definitions (`db/schema.ts`), Drizzle ORM client (`db/index.ts`).  
- **UI Component Library**: Shadcn/ui + Radix UI primitives (buttons, inputs, cards, etc.) in `components/ui`.  
- **API Routing**: Next.js App Router with catch-all route `app/api/auth/[...all]/route.ts` for auth endpoints.  
- **Containerization**: Dockerfile and optional `docker-compose.yml` for local and CI environments.  
- **Deployment Setup**: Vercel integration via `vercel.json` or default settings.  
- **Utility Functions**: Common helpers in `lib/utils.ts` and auth setup in `lib/auth.ts`/`lib/auth-client.ts`.  

---

## 5. Tech Stack & Tools

- Frontend: Next.js (App Router), React, TypeScript.  
- Styling: Tailwind CSS, CSS Variables, `next-themes`.  
- UI Kit: Shadcn/ui built on Radix UI primitives.  
- Authentication: Better Auth (client and server wrappers).  
- Database & ORM: PostgreSQL + Drizzle ORM (type-safe data access).  
- Containerization: Docker.  
- Deployment: Vercel.  
- Config & Env: dotenv (`.env`), Next.js env loading.  
- Developer Tools (recommended): VS Code, ESLint, Prettier.  

_No AI models or external libraries beyond those above are required in this template._

---

## 6. Non-Functional Requirements

- **Performance**:  
  • First Contentful Paint (FCP) under 1s on 3G mobile.  
  • Server-Side Rendering (SSR) for critical pages.  
  • Caching and revalidation for static assets.
- **Security**:  
  • All secrets in environment variables (no hard-coded keys).  
  • HTTPS enforcement in production.  
  • CSRF protection on forms via Better Auth tokens.  
  • Secure cookies (httpOnly, sameSite).
- **Usability & Accessibility**:  
  • WCAG-friendly component library (Shadcn/ui).  
  • Keyboard navigation for modals, forms, toggles.  
- **Reliability**:  
  • 99.9% uptime in production (Vercel SLA).  
  • Graceful error pages for 404/500 states.  
- **Maintainability**:  
  • Clear folder structure.  
  • TypeScript for type safety.  
  • Centralized styling and theme management.

---

## 7. Constraints & Assumptions

- Requires Node.js >= 18.x and Docker installed locally.  
- Assumes Better Auth service credentials are available and valid.  
- PostgreSQL must be reachable via provided connection string.  
- Vercel account set up for deployment (free tier is sufficient).  
- No third-party payment or external marketplace services integrated yet.  
- Assumes developer familiarity with Next.js conventions and TypeScript.

---

## 8. Known Issues & Potential Pitfalls

1. **Theme Flash on Load**  
   - Next-themes can cause a brief flash of the default theme.  
   - *Mitigation:* Inline critical CSS or use `next-themes`’s built-in script to restore the last theme before hydration.

2. **Drizzle ORM Migrations**  
   - Schema changes require manual migration steps.  
   - *Mitigation:* Document migration process or integrate a migration tool like `drizzle-kit`.

3. **Authentication Rate Limits**  
   - Better Auth providers may throttle login requests.  
   - *Mitigation:* Implement exponential back-off or notify users after repeated failures.

4. **Cold Starts on Vercel**  
   - Serverless Functions may introduce latency on first request.  
   - *Mitigation:* Use ISR (Incremental Static Regeneration) where possible or a small keep-alive ping.

5. **Environment Drift**  
   - Local Docker setup may differ slightly from Vercel’s environment.  
   - *Mitigation:* Align Node, OS, and Docker images; use same ENV vars and Dockerfile.

By following this PRD, an AI model or a development team can generate the exact folder structures, API handlers, component templates, and deployment scripts needed without ambiguity. All subsequent technical documents will flow naturally from these clear requirements.