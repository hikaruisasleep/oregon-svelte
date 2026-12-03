# oregon-svelte

A full-stack e-commerce web application (`pw-ecommerce`) with a SvelteKit storefront/admin frontend, a .NET backend (`oregon-backend/`), and SQL Server.

## Tech Stack

- **Frontend:** SvelteKit, TypeScript, Tailwind CSS, Drizzle ORM, Vite
- **Backend & Database:** .NET (`oregon-backend/oregon-backend.sln`), Microsoft SQL Server Express, Docker Compose

## Development

Start the backend and SQL Server:

```bash
docker compose up -d
```

Start the frontend:

```bash
npm install
npm run dev
```
