---
paths:
  - "src/global/auth/**"
  - "src/global/api/**"
  - "src/**/*Auth*.tsx"
  - "src/**/*Login*.tsx"
  - "src/app/router.tsx"
  - "**/.env*"
  - "vite.config.*"
  - "**/Dockerfile*"
  - "**/nginx*.conf"
---

# Frontend Security and Auth

The backend is the security boundary. Frontend checks are for UX only; never rely on them for protection.

## Auth

- Domain code reads the user only through `useCurrentUser()` (`global/auth`). It never knows if auth is session, JWT, or passkey.
- `CurrentUser` holds only `userId` and `role` (plus display name if needed).
- Session auth: `withCredentials: true`; cookies are `HttpOnly`, never read from JS. Load the user from `GET /api/auth/me` at startup.
- JWT auth: access token in memory only; refresh token in an `HttpOnly` cookie. Never in `localStorage`/`sessionStorage`.
- `401` from any request clears the user and redirects to login with a safe `redirect` path.
- Route guards: protected routes render a guard component that waits for the user, then redirects if absent.
  Role-only routes check `role` the same way. The backend still enforces both.
- Hide or disable actions the user cannot perform, using a pure helper in `global/auth` (no inline role checks).

## Passkey (WebAuthn), if used

- Base64URL ↔ `ArrayBuffer` conversion lives in `global/auth/webauthn-utils.ts`. Components never touch it.
- Check `window.PublicKeyCredential` before calling. Treat `NotAllowedError` as user cancel, not a server error.

## XSS and URLs

- Render text with JSX binding. `dangerouslySetInnerHTML` only with `DOMPurify.sanitize`, and only when HTML is required.
- User-provided URLs: allow `http:`/`https:` only. Redirect params: allow internal paths starting with a single `/`.
- `target="_blank"` links get `rel="noopener noreferrer"`.

## Secrets and env

- Every `VITE_*` variable ships to the browser. Never put secrets, private keys, or internal hostnames in them.
- `.env.local` and real `.env.*` files are git-ignored. Commit `.env.example` with placeholders.

## Dependencies

- Ask before adding a package. Prefer well-maintained packages already common in the stack.
- Keep the lockfile committed. Do not run `npm audit fix --force`.

## Deployment (static SPA)

- Build: `vite build` → static files served by nginx (or the backend's static resources). No Node server needed.
- Docker: multi-stage (`node:<major>-alpine` build → `nginx:<version>-alpine` runtime). Never `:latest`. Run as non-root.
- SPA fallback: unknown paths serve `index.html`.
- Security headers at the server: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `frame-ancestors 'none'` (CSP) or `X-Frame-Options: DENY`.
- Same-origin `/api` through the reverse proxy in production to avoid CORS and third-party cookie issues.
