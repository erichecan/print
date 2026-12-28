# Souvenir Plus

![A custom merchandise design moving into an order](assets/readme/print-hero.svg)

> Design custom merchandise, manage orders, and review the work in one storefront.

Souvenir Plus is a custom merchandise commerce platform with a product design lab, order management, and an administration dashboard. The repository contains a Next.js web app and an Express API in an npm workspace.

## Start locally

Requires Node.js 18+, npm, a PostgreSQL database, and the service credentials used by the application.

```bash
npm install
cp backend/env.example backend/.env
cp apps/web/.env.example apps/web/.env.local
```

Fill in the local environment values, then run the database migration and start the web and backend workspaces. Deployment and backup notes are kept in the repository docs.
