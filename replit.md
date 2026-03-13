# Discord Shop Manager

## Overview

A Discord bot + web admin dashboard for managing a Discord shop. The bot lets Discord users browse products and place orders. The admin dashboard lets you manage products and approve/reject orders.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Frontend**: React + Vite (shadcn/ui, Tailwind, Recharts, Framer Motion)
- **Discord Bot**: Python (discord.py, aiohttp)

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server (products + orders routes)
│   ├── dashboard/          # React admin dashboard
│   └── discord-bot/        # Python Discord bot (standalone)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## Discord Bot Setup

1. Go to the **Replit Secrets** tab (lock icon)
2. Add secret: `DISCORD_BOT_TOKEN` = your bot token from https://discord.com/developers
3. Optionally set `API_BASE_URL` (default: `http://localhost:80/api`)
4. Run: `pip install -r artifacts/discord-bot/requirements.txt`
5. Start: `python artifacts/discord-bot/bot.py`

### Bot Commands
- `!shop` — Shows all products with an Order button
- `!order` — Opens the order form directly  
- `!myorders` — Shows user's recent 5 orders

## Admin Dashboard

Available at `/` (the root preview path). Features:
- **Dashboard** — Stats (revenue, products, orders, pending) + 7-day chart
- **Products** — Edit all 20 product names, prices, and descriptions
- **Orders** — View all orders, approve/reject pending ones

## API Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | /api/products | List all products |
| POST | /api/products | Create a product |
| PUT | /api/products/:id | Update a product |
| DELETE | /api/products/:id | Delete a product |
| GET | /api/orders | List orders (filter by ?status=Pending) |
| POST | /api/orders | Create an order (called by bot) |
| PATCH | /api/orders/:id/status | Approve/reject an order |

## Database Schema

- **products** — id, name, price, description, position
- **orders** — id, username, discordUserId, productId, productName, price, quantity, status, createdAt

## TypeScript & Composite Projects

- `lib/*` packages are composite and emit declarations via `tsc --build`
- Always typecheck from root: `pnpm run typecheck`
- Run codegen: `pnpm --filter @workspace/api-spec run codegen`
- Push DB schema: `pnpm --filter @workspace/db run push`
