# Security Guidelines for thejoflowers-skybloom-marketplace

## 1. Introduction
This document provides security best practices tailored to the `thejoflowers-skybloom-marketplace` starter template. It embeds security by design throughout the authentication flows (Better Auth), Next.js App Router, Drizzle ORM, Tailwind UI components, and deployment pipelines (Docker, Vercel).

## 2. Core Security Principles
- **Security by Design:** Integrate security reviews at each feature milestone.
- **Least Privilege:** Grant each service, process, and database account only the permissions it needs.
- **Defense in Depth:** Layer controls—authentication, input validation, encryption, and monitoring.
- **Fail Securely:** Avoid revealing stack traces or sensitive details in client responses or logs.
- **Keep Security Simple:** Use proven libraries and clear configurations.
- **Secure Defaults:** Enable secure settings by default (e.g., cookies `Secure`/`HttpOnly`).

## 3. Authentication & Access Control
- **Session Management:**
  - Configure Better Auth sessions with unpredictable, signed IDs and enforce both idle and absolute timeouts.
  - Set cookies with `HttpOnly`, `Secure`, and `SameSite=Lax` or stricter.
  - Implement logout endpoints that fully clear server-side sessions.
- **Password Policies:**
  - Enforce minimum length (≥12 characters), complexity, and rotation if resetting.
  - Store passwords using Argon2 or bcrypt with unique salts.
- **JWT Security (if used):**
  - Avoid unprotected algorithms (`alg: none`).
  - Validate `exp`, `iss`, and `aud` claims.
  - Rotate signing keys periodically and manage them in a secrets manager (e.g., AWS Secrets Manager).
- **Role-Based Access Control (RBAC):**
  - Define roles (e.g., `admin`, `seller`, `buyer`) and attach permission checks on server components and API routes.
  - Do not rely on client flags—always revalidate roles server-side.
- **Multi-Factor Authentication (MFA):**
  - Consider integrating TOTP or SMS-based second factors for sensitive accounts (e.g., admin).

## 4. Input Validation & Output Encoding
- **Server-Side Validation:**
  - Use a schema validation library (e.g., Zod) for all JSON/URL inputs in `app/api` routes before processing.
  - Enforce whitelists for enumerated values (e.g., filter options or user roles).
- **SQL Injection Prevention:**
  - Use Drizzle ORM’s parameterized queries—never interpolate raw strings into SQL.
- **XSS Mitigation:**
  - Sanitize and escape any user-generated HTML before injecting into React components.
  - Leverage a strict Content Security Policy in headers (see Section 7).
- **Redirect and URL Validation:**
  - Maintain an allow-list of internal paths when performing `redirect()` to prevent open-redirect attacks.
- **File Uploads (if added):**
  - Validate file headers (MIME types) and restrict file sizes.
  - Store uploads outside the webroot with randomized filenames to prevent path traversal.

## 5. Data Protection & Privacy
- **Encryption in Transit:**
  - Enforce HTTPS/TLS 1.2+ for all traffic. Reject HTTP requests or redirect them to HTTPS.
- **Encryption at Rest:**
  - Enable database encryption features (e.g., PostgreSQL TDE or disk-level encryption).
  - Encrypt sensitive environment variables and secrets at rest in Vercel or your CI/CD secrets store.
- **PII Handling:**
  - Mask or truncate personally identifiable information (emails, addresses) in logs and error messages.
- **Secrets Management:**
  - Do **not** commit `.env` files or secret keys to version control.
  - Use a secrets manager (AWS Secrets Manager, HashiCorp Vault) or Vercel Environment Variables.

## 6. API & Service Security
- **Rate Limiting & Throttling:**
  - Implement rate limiting (e.g., with Next.js middleware or external edge functions) on authentication and form submission routes to prevent brute-force attacks.
- **CORS Configuration:**
  - Restrict origins to your frontend domain. Avoid wildcard (`*`).
- **Least-Privilege Endpoints:**
  - Expose only necessary API surface. Version your API (`/api/v1/…`) for safe evolution.
- **HTTP Method Enforcement:**
  - Use `GET` for safe data retrieval, `POST`/`PUT`/`DELETE` for state changes. Reject unsupported verbs.
- **Data Minimization:**
  - Return only required fields in API responses. Avoid exposing internal IDs or schema details.

## 7. Web Application Security Hygiene
- **Security Headers:**
  - Configure in `next.config.js` or middleware:
    - `Content-Security-Policy` (restrict script sources, disallow inline styles)
    - `Strict-Transport-Security` (max-age=63072000; includeSubDomains; preload)
    - `X-Content-Type-Options: nosniff`
    - `X-Frame-Options: DENY` (or `SAMEORIGIN` if embedding)
    - `Referrer-Policy: no-referrer-when-downgrade`
- **CSRF Protection:**
  - Use an anti-CSRF token mechanism (e.g., next-csrf or built-in Next.js cookies) for all state-changing forms and API calls.
- **Cookie Hardening:**
  - Set `Secure`, `HttpOnly`, and appropriate `SameSite` attributes for all cookies.
- **Subresource Integrity (SRI):**
  - Add integrity hashes to any third-party scripts or styles loaded from CDNs.

## 8. Infrastructure & Configuration Management
- **Server Hardening:**
  - Disable unnecessary ports and services. Keep SSH or admin endpoints restricted by IP or VPN.
  - Ensure Docker images are based on minimal, up-to-date base images (e.g., `node:18-alpine`).
- **Configuration as Code:**
  - Maintain infrastructure (Docker, Vercel) as code. Avoid manual configuration changes.
- **TLS Configuration:**
  - Use strong cipher suites. Disable SSLv2–v3 and TLS <1.2.
- **Deprecate Debug in Production:**
  - Remove `console.log`, debug flags, and `NEXT_PUBLIC_` debug variables in production builds.

## 9. Dependency Management
- **Vulnerability Scanning:**
  - Integrate SCA tools (e.g., Dependabot, Snyk) into GitHub to detect vulnerable dependencies in `package-lock.json` and transitive packages.
- **Use Lockfiles:**
  - Commit `package-lock.json` to ensure deterministic builds.
- **Minimal Footprint:**
  - Only install necessary packages. Review newly added dependencies for maintenance activity and CVE history.

## 10. Testing & Monitoring
- **Automated Tests:**
  - Unit tests for utility functions, API handlers, and custom hooks (Jest, Vitest).
  - Integration or end-to-end tests for critical flows (Playwright, Cypress).
- **Error Monitoring:**
  - Integrate a service like Sentry or LogRocket to capture unhandled exceptions and performance metrics.
- **Audit Logging:**
  - Log critical events (logins, password resets, permission changes) with user identifiers and timestamps.

## 11. Conclusion
Adhering to these guidelines will help ensure the `thejoflowers-skybloom-marketplace` template remains secure, maintainable, and compliant with industry best practices. Regularly review and update security controls as the project evolves and new threats emerge.