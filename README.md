# SIR Kerala 2025 – Live Countdown (Bilingual, v2)

Next.js (App Router) + TailwindCSS site with a **30‑day live countdown**, bilingual captions (EN + ML), **language toggle**, branding (group/district), QR code, and WhatsApp share link.

## Local
npm install
npm run dev
# open http://localhost:3000

## Deploy on Vercel (Free)
1) Push this folder to a new GitHub repo.
2) vercel.com → Add New Project → Import Git Repository → Framework: Next.js → Deploy.
3) Share the public URL.

### Customize
- Start: `CAMPAIGN_START_ISO` in `app/page.tsx` (default: 2025‑11‑04 00:00 IST)
- Captions: `CAPTIONS` array (EN + ML pairs)
- Branding: `GROUP_NAME`, `DISTRICT_LABEL`, and `LOGO_URL`
