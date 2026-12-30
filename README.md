# Gatherly

Gatherly is a community events and meetup platform built with Next.js for the
Full Stack Development Frameworks module.

**Live demo:** https://gatherly-xxxx.vercel.app

## Features (planned)

- Browse and search upcoming events by category, date and format
- Register, log in and host your own events
- RSVP with capacity limits and an automatic waitlist
- Admin area for managing categories, events and users

## Tech stack

- **Framework:** Next.js (App Router) with TypeScript
- **Styling:** Tailwind CSS
- **Database:** PostgreSQL hosted on Neon, accessed through Prisma
- **Authentication:** Better Auth
- **Hosting:** Vercel

## Getting started

Requires Node.js 26.

```bash
git clone https://github.com/jalynch67/Frameworks-Project.git
cd Frameworks-Project
npm install
cp .env.example .env
npm run dev
```

Then open http://localhost:3000.

## Scripts

| Command             | Description                                   |
| ------------------- | --------------------------------------------- |
| `npm run dev`       | Start the development server                  |
| `npm run build`     | Create a production build                     |
| `npm run start`     | Run the production build locally              |
| `npm run lint`      | Check the code with ESLint                    |
| `npm run typecheck` | Check the code for TypeScript errors          |
| `npm run format`    | Format all files with Prettier                |
| `npm run check`     | Run lint, typecheck and format check together |

## Project status
