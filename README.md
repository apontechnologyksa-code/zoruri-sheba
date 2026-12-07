# Zoruri API Hub — Vercel starter

## Deploy
1. Upload these files to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: Other; Build command: leave blank; Output directory: `.`.
4. Deploy.

## Included
- Responsive dark API marketplace UI
- Search and category filter
- Browser-side Base64, URL, Hex and SHA-256 developer tools
- Admin dashboard UI demo (not secure/persistent)

## Important
This starter intentionally does not scrape government portals or expose private NID, biometric, location, call-list, or identity records. The identity verification card is a placeholder and requires a documented, authorized provider integration. Do not put API secrets in `index.html`; use server-side Vercel Functions and environment variables when adding a legitimate provider.

The admin screen is only a front-end demo. Before using it with real customers, add server-side authentication, database persistence, audit logs, rate limits, and payment verification.
