# Tech Stack Document

This document outlines the technologies chosen for the `thejoflowers-skybloom-marketplace` starter template. It explains why each piece was selected and how it contributes to the overall user experience, developer productivity, and system reliability. No technical background is required to understand these choices.

## Frontend Technologies

We want the user interface to be fast, responsive, and visually consistent. Here’s how we achieve that:

- **Next.js (App Router)**
  • Handles both server-rendered pages and client-side navigation for a smooth user experience.  
  • Provides built-in support for static site generation (SSG) and server-side rendering (SSR), making pages load faster and improving SEO.  
  • Uses a simple folder-based routing structure, so adding new pages is as easy as creating a new file.

- **TypeScript**
  • Adds type checking on top of JavaScript, catching mistakes early and making code easier to maintain.  
  • Offers better developer tooling (autocomplete and error checking) so new features can be built with confidence.

- **Tailwind CSS**
  • A utility-first CSS framework: you compose styles directly in HTML-like classes, speeding up design work.  
  • Ensures a consistent look and feel across the app without writing custom CSS for every component.

- **CSS Variables & `next-themes`**
  • CSS variables store theme colors and spacing values, making global styling simple to manage.  
  • `next-themes` library enables easy light/dark mode toggling, improving accessibility and user preference support.

- **Shadcn/ui & Radix UI**
  • A ready-made library of accessible UI components (buttons, forms, modals, etc.) built on Radix primitives and styled with Tailwind.  
  • Speeds up development by providing consistent, well-tested building blocks for common interface elements.

## Backend Technologies

Under the hood, we need secure user management and reliable data storage. The following technologies work together to provide that:

- **Better Auth**
  • A ready-to-use authentication service handling sign-up, sign-in, sign-out, and session management.  
  • Abstracts away complex security details so developers can focus on building features.

- **Next.js API Routes**
  • Built into Next.js under `app/api/auth/[...all]/route.ts` for authentication requests.  
  • Allows us to write server-side code alongside our frontend files, keeping related logic in one place.

- **PostgreSQL**
  • A reliable, open-source relational database for storing user data, marketplace listings, and other structured information.  
  • Proven performance and scalability for production workloads.

- **Drizzle ORM**
  • A TypeScript-first library for interacting with PostgreSQL in a type-safe way.  
  • Ensures that database queries match your code’s expectations, reducing runtime errors.

## Infrastructure and Deployment

To keep environments consistent and make deployments painless, we use:

- **Docker**
  • Packages the application and its dependencies into a container, ensuring “it works on my machine” issues go away.  
  • Used for both local development and can be leveraged in production or testing environments.

- **Vercel**
  • A platform optimized for hosting Next.js applications.  
  • Offers automatic build & deploy from your Git repository, global CDN, and instant rollbacks if something goes wrong.

- **Version Control (Git & GitHub)**
  • All code is tracked in Git.  
  • GitHub integration enables collaboration, code reviews, and triggers deployment pipelines on push.

- **CI/CD Pipelines**
  • Vercel automatically runs builds and tests on every push, delivering updates to production seamlessly.  
  • Ensures quick feedback on code changes and consistent release processes.

## Third-Party Integrations

We rely on a few external services and libraries to speed up development and add functionality out of the box:

- **Better Auth**  
  Handles user authentication and session storage without custom security code.

- **Shadcn/ui & Radix UI**  
  Provides accessible, pre-styled UI components, reducing design and QA effort.

- **next-themes**  
  Manages theme switching (light/dark) on user devices.

- **Vercel**  
  Simplifies deployment and hosting of the Next.js application.

## Security and Performance Considerations

We’ve baked in best practices to keep data safe and your site fast:

- **Secure Authentication**  
  • Better Auth manages user credentials and session tokens securely.  
  • All sensitive settings (database credentials, API keys) are stored in environment variables, not in code.

- **Type Safety**  
  • Using TypeScript and Drizzle ORM ensures database queries and application logic stay in sync, reducing runtime errors.

- **Optimized Rendering**  
  • Next.js server-side rendering (SSR) and static generation (SSG) serve pages quickly and improve SEO.  
  • Splitting code into server components and client components reduces the amount of JavaScript sent to the browser.

- **Consistent Environments**  
  • Docker ensures that development, testing, and production systems behave the same way, minimizing unexpected bugs.

- **Performance via CDN**  
  • Vercel’s global content delivery network (CDN) delivers static assets (images, CSS, JavaScript) from servers closest to users.

## Conclusion and Overall Tech Stack Summary

This starter template brings together a collection of modern, well-supported technologies to help you build a full-featured marketplace quickly:

- Frontend: Next.js, TypeScript, Tailwind CSS, CSS variables, next-themes, Shadcn/ui (Radix UI)
- Backend: Better Auth, Next.js API Routes, PostgreSQL, Drizzle ORM
- Infrastructure: Docker, Vercel, Git/GitHub, CI/CD pipelines
- Integrations: Better Auth, Shadcn/ui, next-themes, Vercel

Each choice is designed to:

- Speed up development with ready-made solutions
- Provide a consistent and responsive user experience
- Ensure security and type safety across the stack
- Enable smooth deployments and scalability

With this foundation in place, you can focus on adding the unique features your marketplace needs, confident that the underlying architecture is solid and production-ready.