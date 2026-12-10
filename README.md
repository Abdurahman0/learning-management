# EnglishLabs — IELTS learning platform

Next.js learning-management platform for IELTS preparation, with a student app and an admin panel.

**Live demo:** https://learning-management-seven-tau.vercel.app

## Features
- **Student app:** dashboard, listening and reading tests with results and review, assignments with feedback, marathons with daily tasks and a leaderboard, mistake analysis, analytics, AI coach page, messages
- **Admin panel:** test and passage builders, question and content bank, marathons, users, subscriptions, reports, analytics, notifications
- Localised routes (`/[locale]`) with next-intl, light/dark theme

## Tech stack
Next.js (App Router) · TypeScript · Tailwind CSS · shadcn/ui (Radix) · next-intl · next-themes · Recharts · Axios

## Run locally
```bash
npm install
cp .env.example .env.local   # set the API URL
npm run dev
```
