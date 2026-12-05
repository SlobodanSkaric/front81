# front81 — Inco Print Portal

React frontend for **Inco Print** company operations. Pairs with the NestJS API in [`inco81app`](https://github.com/SlobodanSkaric/inco81app).

Admin users sign in against the backend (`POST /auth/administrator/`), then manage orders, customers, services, and admin accounts from a sidebar layout.

## Features

- **Public home** — Inco Print portal landing with nav to login
- **Administrator login** — email/password form, Axios client with `withCredentials` (httpOnly cookie session from the API)
- **Admin shell** — sidebar + nested routes for:
  - View orders (`/adminprofile/showlistjob`)
  - Create orders (`/adminprofile/createlistjob`)
  - Current state / inventory (`/adminprofile/curentstate`)
  - Customers / komitenti (`/adminprofile/customers`)
  - Services (`/adminprofile/services`)
  - Administrators panel (`/adminprofile/administratorspanel`)
- **UI building blocks** — Tailwind layout, reusable dropdown, orders table scaffolding

> Auth against the API is wired. Several admin pages are still UI scaffolding and will be connected to API endpoints next.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19, TypeScript |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Routing | React Router 7 (`createBrowserRouter`) |
| HTTP | Axios (`baseURL` → `http://localhost:3000`, cookies enabled) |

## Prerequisites

- Node.js 20+ (recommended)
- npm
- Running [`inco81app`](https://github.com/SlobodanSkaric/inco81app) API on port **3000** (or change `src/api/apiCliner.ts`)

## Setup

```bash
git clone https://github.com/SlobodanSkaric/front81.git
cd front81
npm install
```

## Run

```bash
npm run dev
```

App defaults to Vite’s local URL (usually `http://localhost:5173`).

Login calls `http://localhost:3000/auth/administrator/` with credentials. Ensure the API is up and CORS/cookies allow the Vite origin.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Typecheck + production build |
| `npm run preview` | Preview production build |
| `npm run lint` | ESLint |

## Project layout

```
src/
  api/           # Axios client (base URL, credentials, 401 handling)
  Services/      # AuthServices — administrator login
  Layouts/       # Home, Login, UserProfile, AdministratorProfile shell
  Pages/         # Admin feature pages (orders, customers, services, …)
  Components/ui/ # Shared UI (e.g. Dropdown)
  router.tsx     # Route tree
  main.tsx       # Entry
```

## Related

Backend API: [SlobodanSkaric/inco81app](https://github.com/SlobodanSkaric/inco81app)
