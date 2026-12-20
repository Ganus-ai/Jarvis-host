# JARVIS HOST — Public Beta Portal

A database-backed public beta portal with a landing page, registration, login, admin approval, customer dashboard, admin control panel, account status management, audit activity, and announcements.

## Dashboard update
- Admin login now routes to `admin.html`; customer login routes to `dashboard.html`.
- Admin overview shows live account counts, account approvals, recent audit activity, and announcements.
- Customer dashboard shows account status, planned services, and announcements.
- Existing login, registration, homepage, database tables, and session-based authentication are retained.
- Added `GET /api/admin/overview` for admin-only summary data.

## Important limits
This does **not** run Discord bots or Minecraft servers. There is no Docker/Pterodactyl integration, terminal, file manager, billing, or uptime guarantee. Do not collect bot tokens or server secrets. Real hosting requires isolated compute infrastructure, monitoring, backups, abuse controls, and security review.

## Requirements
Node.js 20+ and PostgreSQL.

## Local setup
1. Extract the ZIP.
2. Copy `.env.example` to `.env`.
3. Fill in `DATABASE_URL`, a unique `SESSION_SECRET` of 32+ characters, `ADMIN_EMAIL`, and a strong unique `ADMIN_PASSWORD`.
4. Run `npm install`, then `npm start`.
5. Visit `http://localhost:3000`.

The first admin account is created automatically at startup if the admin environment values are supplied. Keep `.env` private and never upload it to public repositories.

## Public deployment
Deploy this Node.js app on a host that supports Node 20, persistent environment variables, HTTPS, and PostgreSQL connections. Provision PostgreSQL separately. Set `NODE_ENV=production`, `DATABASE_URL`, `SESSION_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `PGSSL=true` if required by the database provider. Free tiers may sleep or have limits; verify current provider terms and database persistence before launch.

Before a real public launch, add CSRF protection, email verification, password reset, admin password change, privacy policy/terms, support/abuse reporting, monitoring, tested backups, and independent security review.
