This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

---

## Local dev with Docker, Prisma & NextAuth 🔧

This project ships with a Docker Compose stack that runs Postgres and the Next.js app for local development.

Quick start:

1. Copy environment variables:

```bash
cp .env.example .env.local
# edit .env.local to set GITHUB_ID/GITHUB_SECRET and NEXTAUTH_SECRET
```

2. Bring up the stack:

```bash
pnpm dev:docker
# or
# docker-compose up --build
```

3. Initialize Prisma (run locally or in your host shell):

```bash
pnpm prisma:generate
pnpm prisma:migrate
# or, if you prefer, pnpm db:push
```

4. Create an OAuth app (GitHub) and set `GITHUB_ID` / `GITHUB_SECRET` in your `.env.local`.

5. Visit `http://localhost:3000` and use Sign In → GitHub to authenticate.

Notes:
- Use `NEXTAUTH_SECRET` (generate with `openssl rand -base64 32`).
- Database URL used by Docker Compose: `postgresql://prisma:prisma@db:5432/nextjs_interview_prep`.
- The Prisma client is available at `src/lib/prisma.ts`.

---

## Next steps & recommended commands ✅

- Generate Prisma client:

```bash
pnpm prisma:generate
```

- Run migrations (applies schema and creates tables):

```bash
pnpm prisma:migrate
```

- Seed the database (you may need `tsx` installed or run via `ts-node`):

```bash
pnpm tsx prisma/seed.ts
```

- Bring up the Docker stack (db + app):

```bash
pnpm dev:docker
```




