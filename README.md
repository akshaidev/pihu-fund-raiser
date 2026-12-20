# Pihu's Care Fund

A lightweight, single-page UPI fundraiser web app built with React, Vite, Tailwind CSS, and Firebase. Donors pay directly via any UPI app or QR code, upload a payment screenshot, and appear on a live leaderboard once verified by an admin.

## Features

- **Live Goal Tracking** — Displays verified and pending totals against three milestone goal bars (`₹5,000`, `₹7,500`, and `₹10,000`).
- **Direct UPI Payments** — Supports one-tap `upi://pay` deep links, copyable UPI ID, and a live QR code (`qrcode.react`) pre-filled with the selected amount.
- **Interactive Donation Flow** — Amount slider (`₹1`–`₹5,000`), reactive cat mood, cumulative donor levels (`LVL 0`–`LVL 5`), and donor titles.
- **Private Screenshot Verification** — Compresses payment screenshots client-side and stores them in a restricted Firestore collection visible only to admins.
- **Public Leaderboard** — Aggregates donations per display name, sortable by **Top** or **Latest**.
- **Milestone Messages** — Donors earn a message credit each time they unlock a new level to send a short note (up to 280 characters) to the admin.
- **Admin Dashboard** — Protected by Firebase Email/Password auth to review screenshots, verify/un-verify/delete entries, and read donor messages.

---

## Setup & Configuration

### 1. Install dependencies

```bash
npm install
```

### 2. Set your UPI ID & branding

Open `src/App.tsx` and update:

- `UPI_ID` — your own UPI ID (e.g. `yourname@okbank`).
- `upiLink` payee name (`pn`) if you want a custom payee label in UPI apps.
- `GOALS`, `USER_LEVELS`, and `TITLES` (optional) to customize amounts and labels.
- `public/pihu.jpg`, `public/favicon.svg`, and `index.html` (optional) for your own image and page title.

### 3. Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication** and turn on:
   - **Anonymous** (used automatically for donors submitting entries)
   - **Email/Password** (used for admin sign-in)
3. Create an admin user under **Authentication → Users** (Email/Password).
4. Enable **Cloud Firestore** and replace `firebaseConfig` in `src/App.tsx` with your project's web app config.
5. Configure **Firestore Rules** for the app collections (`artifacts/{appId}/public/data/`):
   - `pihu_donations`: public read; authenticated create (`status == 'Pending'`); admin-only update/delete.
   - `pihu_proofs`: authenticated create; admin-only read/update/delete.
   - `pihu_messages`: authenticated create; admin-only read/delete.

   *(Admin = `request.auth != null && request.auth.token.email != null`, since anonymous users have no email.)*

---

## Local Development

```bash
npm run dev
```

Other available scripts:

- `npm run build` — Type-check and build production assets to `dist/`
- `npm run preview` — Preview the production build locally
- `npm run lint` — Run `oxlint`

---

## Deploying to Your Own Hosting

1. Build the static bundle:

   ```bash
   npm run build
   ```

2. Upload the generated `dist/` folder to any static hosting provider:
   - **Vercel / Netlify / Cloudflare Pages**: Set build command to `npm run build` and output directory to `dist`.
   - **Firebase Hosting / GitHub Pages / Nginx / S3**: Serve the contents of `dist/`.

   *(If deploying under a subpath like `https://example.com/fundraiser/`, set `base: '/fundraiser/'` in `vite.config.ts` before building.)*

---

## Using the App

- **Donors**: Tap **Donate**, enter a display name, pay via the UPI app button / QR code / copied UPI ID, upload the payment screenshot, and submit. The entry appears on the leaderboard as pending until verified.
- **Admin**: Click **Admin** (lock icon in the header) and sign in with your Firebase Email/Password account. Use **Review queue** to inspect screenshots and verify or reject entries, and **Messages** to read notes from donors.
