# Tiny Hearts Refuge — Next.js App

A Next.js homepage for a children's charity/refuge concept, built while learning Next.js (August 2023). The home page (`src/app/(main-layout)/page.tsx`) composes section components: Banner, Welcome, TinyHearts, OurServices, Carousel, HelpUs, WhoDonateUs, DonateOurChild, and OurEvents, with a shared NavBar and footer.

There is also a blogs page (`src/app/(main-layout)/blogs/page.js`) that fetches the first 20 posts from the JSONPlaceholder demo API and links to a `/blogs/[id]` route. Content is static/demo data — there is no backend, database, or real donation/payment flow in this repo.

## Tech

Next.js 13.4 (App Router), React 18, Tailwind CSS 3, Flowbite / Flowbite React, React Awesome Reveal, Emotion. TypeScript config is present and some files are `.tsx`, alongside plain `.js`/`.jsx` components.

## Run

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Other scripts: `npm run build`, `npm run start`, `npm run lint`.

> Learning/practice project from my early Next.js days, kept for reference. Layout uses fixed pixel widths, so it is not fully responsive.
