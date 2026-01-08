# Next.js Full-Stack Template

This is a template repository for building full-stack applications with [Next.js](https://nextjs.org) and [Prisma](https://www.prisma.io). It includes:

- **Next.js** - Full-stack React framework with App Router
- **Prisma** - Type-safe ORM for database operations
- **Prisma Postgres** - Managed Postgres database
- **NextAuth.js** - Authentication solution

Use this template to quickly bootstrap full-stack Next.js projects with database integration.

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

## Local Development with Prisma & NextAuth

This template uses Prisma with Prisma Postgres for database management and NextAuth.js for authentication.

Quick start:

1. Copy environment variables:

```bash
cp .env.example .env.local
# edit .env.local to set DATABASE_URL, GITHUB_ID/GITHUB_SECRET and NEXTAUTH_SECRET
```

2. Set up your Prisma Postgres database:
   - Sign up at [Prisma Data Platform](https://console.prisma.io)
   - Create a new Prisma Postgres database
   - Copy the connection string to `DATABASE_URL` in `.env.local`

3. Initialize Prisma:

```bash
pnpm prisma:generate
pnpm prisma:migrate
```

4. Create an OAuth app (GitHub) and set `GITHUB_ID` / `GITHUB_SECRET` in your `.env.local`.

5. Run the development server:

```bash
pnpm dev
```

6. Visit `http://localhost:3000` and use Sign In → GitHub to authenticate.

Notes:
- Generate `NEXTAUTH_SECRET` with `openssl rand -base64 32`
- The Prisma client is available at `src/lib/prisma.ts`

---

## Prisma Commands

- Generate Prisma client:

```bash
pnpm prisma:generate
```

- Run migrations (applies schema and creates tables):

```bash
pnpm prisma:migrate
```

- Push schema changes to database (alternative to migrations):

```bash
pnpm db:push
```

- Open Prisma Studio to view/edit data:

```bash
pnpm prisma:studio
```

- Seed the database:

```bash
pnpm tsx prisma/seed.ts
```




