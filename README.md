# CAMT Competition Registration System

Web app for registering participants in CAMT (College of Arts, Media and Technology, Chiang Mai University) competitions and workshops: sign-up, course registration, payment slip upload and verification, QR check-in, surveys, and PDF certificates. Includes an admin back office.

Built June–August 2026.

## Features
**Participants**: sign up / log in / reset password, browse and register for courses, upload payment slips, view registration status, check in, answer surveys, profile.
**Admin** (`/admin`): dashboard (Recharts), events, courses, applicants, slip verification, students and users, attendance and check-in, bulk import, surveys, certificate generation (jsPDF), settings. Thai/English UI.

## Tech stack
React 18, Vite 5, React Router 6, Supabase (Auth, Postgres, RLS), Recharts, jsPDF. Deployed on Vercel (SPA rewrites in `vercel.json`).

## Getting started
```bash
npm install
cp .env.example .env   # fill in your Supabase URL and anon key
npm run dev
```
Apply the SQL in `supabase/migrations/` in your Supabase project's SQL Editor. `npm run build` outputs `dist/`.

## Project structure
```
src/pages/        participant pages
src/pages/admin/  admin back office
src/lib/          supabase client, i18n, roles, certificate generator
supabase/         SQL migrations
```

## Notes
The Supabase anon key is public by design; data access is protected by Row Level Security. No secrets are committed (`.env` is git-ignored).
