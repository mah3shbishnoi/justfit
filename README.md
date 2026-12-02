# JustFit

Multi-gym management app for fitness clubs, trainers, staff, and gym members. Android and iOS.

Private client project — this repo is a showcase only. No source code is in this repo. Demo on request.

## Download

**Android APK (latest release):**
https://github.com/mah3shbishnoi/JustFit/releases/latest

Download the APK, allow install from this source, and open the app. The release page has the APK for demo — no source code is included.

## What it does

- **Multi-gym and branches:** One owner account across gyms, with branch switching and owner-only branch creation.
- **Members and plans:** Member profiles, membership plans, renewals, and expiring-member alerts.
- **Attendance:** In-app check-in, attendance history, and biometric check-in from the gym desk machine (see below).
- **Finance:** Payments, expenses, and receipts, with PDF and Excel reports (charts included).
- **Trainers and staff:** Role-based access — trainers see only their assigned members, no finance or member editing.
- **Classes:** Class sessions and enrolments.
- **Member portal:** Members log in with an owner-set password and see their own membership and attendance.
- **Subscription and trial:** Gym subscription plans with a 30-day trial, and a 30-day device trial check.

## Biometric check-in (eSSL)

A member puts their thumb or face on the eSSL machine at the gym desk, and the check-in appears in the app automatically.

Machine → COMM config (ADMS) → Nginx bridge on an Oracle Cloud Always Free VM (plain HTTP, port 80) → Supabase Edge Function → Postgres → live punch feed in the app. Only the member PIN, punch time, and in/out status travel — no fingerprint or face data leaves the machine. Connected to a real machine and fully tested.

## Tech stack

- **App:** Flutter (Dart), Riverpod, GoRouter, Supabase
- **Backend:** PostgreSQL with row-level security, Supabase Edge Functions (TypeScript), Node.js / Express backend with Sharp image compression (WebP)
- **Web:** Next.js admin and payment web apps
- **Other:** PDF and Excel (Syncfusion) reports, image compression before upload
