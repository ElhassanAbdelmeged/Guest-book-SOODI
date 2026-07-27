# Ahmed & Mai Wedding Website

A bilingual (Arabic / English) wedding website with a **playing cards theme**, an animated homepage, a **live guest book** that visitors can flip through like a real book, and a scannable **QR code** for sharing photos.

> **Henna Night** — Tuesday, August 4, 2026 · Groom's Home, San El Hagar
> **Wedding Ceremony** — Wednesday, August 5, 2026 · 7:00 PM · Riviera Hall, Ismailia

## Features

- Playing-cards themed design (King of Hearts = Ahmed, Queen of Hearts = Mai)
- Two-event details section (Henna + Wedding), each with its own Google Maps link
- Animated hero with dealt cards, floating suits, and a live **countdown timer**
- Full **Arabic (RTL)** and **English (LTR)** support with one-tap language toggle
- **Live guest book** powered by Supabase — messages appear in real time as flippable book pages
- Clickable / scannable **QR code** linking to the shared Google Drive photo album
- Fully responsive and ready to deploy on **GitHub Pages**

## Tech Stack

- [Vite](https://vitejs.dev/) + React + TypeScript
- [Tailwind CSS](https://tailwindcss.com/)
- [Supabase](https://supabase.com/) (real-time database for the guest book)
- [react-pageflip](https://www.npmjs.com/package/react-pageflip) (book flip effect)
- [Framer Motion](https://www.framer.com/motion/) (animations)
- [react-i18next](https://react.i18next.com/) (bilingual support)

## Getting Started (local development)

```bash
npm install
npm run dev
```

Then open the printed local URL (usually http://localhost:5173).

The site runs fine without any configuration — but the guest book will show a
"not configured" note until you connect Supabase (see below).

## Setting up the live Guest Book (Supabase)

This project already has a dedicated Supabase project (`Guest-book-SOODI`,
ref `pyztxmegxgdebuzuxhzx`). To wire it up:

1. Open the project at [supabase.com/dashboard](https://supabase.com/dashboard/project/pyztxmegxgdebuzuxhzx).
2. Open **SQL Editor** and run:

   ```sql
   create table messages (
     id uuid default gen_random_uuid() primary key,
     name text not null,
     message text not null,
     created_at timestamptz default now()
   );

   alter table messages enable row level security;

   create policy "Anyone can read" on messages
     for select using (true);

   create policy "Anyone can insert" on messages
     for insert with check (true);
   ```

3. Enable realtime for the table: **Database → Replication** (or **Realtime**) →
   add the `messages` table to the `supabase_realtime` publication.
4. Go to **Project Settings → API** and copy the **Project URL** and the
   **anon public** key.
5. Copy `.env.example` to `.env` and paste your values:

   ```env
   VITE_SUPABASE_URL=https://pyztxmegxgdebuzuxhzx.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-public-key
   ```

6. Restart `npm run dev`. The guest book is now live locally.

## Linking Supabase to the GitHub repo (for deployment)

The site itself talks to Supabase directly from the browser using the anon
key — there's no server, so "linking" the two means giving the GitHub Actions
build the same two values as secrets:

1. Get your credentials from Supabase: **Project Settings → API** → copy the
   **Project URL** and **anon public** key (project ref `pyztxmegxgdebuzuxhzx`).
2. In GitHub, go to your repo → **Settings → Secrets and variables → Actions**
   → **New repository secret**, and add:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
3. In GitHub, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
4. Push to `main`. The existing workflow at
   [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) will build
   with those secrets injected and deploy automatically.
5. (Optional, for schema version control) In the Supabase dashboard, open
   **Project Settings → Integrations → GitHub** and connect this repo. That
   lets Supabase auto-run any SQL migration files you add under
   `supabase/migrations/` on push — not required for this site to work, but
   useful if you want the `messages` table schema tracked in git.

## Photo album QR code

The QR code in the **Photos** section is both scannable and clickable. It
currently links to the Malek & Noha album placeholder — update it for Ahmed &
Mai's own shared album:

1. Create a shared Google Drive (or similar) folder for photo uploads.
2. Edit `DRIVE_URL` in [`src/components/PhotoUpload.tsx`](src/components/PhotoUpload.tsx)
   with the new folder link.
3. Replace `public/qr-code.png` with a QR code image pointing to that same link.

## Deploying to GitHub Pages

This repo includes a GitHub Actions workflow at
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) that builds and
deploys automatically on every push to `main`.

1. In your GitHub repo, go to **Settings → Pages** and set **Source** to
   **GitHub Actions**.
2. (For the live guest book on the deployed site) go to
   **Settings → Secrets and variables → Actions** and add the two repository
   secrets listed above.
3. Push to `main`. The site will be published at:

   ```
   https://elhassanabdelmeged.github.io/Guest-book-SOODI/
   ```

> The Vite `base` is set to `/Guest-book-SOODI/` in `vite.config.ts` to match
> the repo name. If you rename the repository, update that value too.

### Alternative: manual deploy

```bash
npm run deploy
```

This builds and pushes the `dist` folder to a `gh-pages` branch using the
`gh-pages` package.

## Project Structure

```
src/
  components/    UI sections (Hero, WeddingDetails, GuestBook, PhotoUpload, ...)
  hooks/         useMessages (Supabase fetch + realtime subscription)
  lib/           Supabase client
  locales/       en.json / ar.json translations (henna + wedding event details)
  i18n.ts        i18next + RTL setup
```

Made with love for Ahmed & Mai.
