# CakeVue Starter

A full-stack starter template combining **CakePHP 5** (API backend) with **Vue 3** (SPA frontend). Batteries included: JWT authentication, CRUD scaffolding, PrimeVue UI, Tailwind CSS, and TypeScript throughout.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | CakePHP 5, CakePHP CRUD plugin, PHP 8.1+ |
| **Frontend** | Vue 3 (Composition API), Vite, TypeScript |
| **UI Components** | PrimeVue 4, PrimeIcons, Aura theme |
| **Styling** | Tailwind CSS 4, tailwindcss-primeui |
| **State** | Pinia |
| **Routing** | Vue Router 4 with navigation guards |
| **HTTP** | Axios with interceptors (auto token refresh) |
| **Auth** | JWT (access + refresh tokens), bcrypt passwords |
| **Testing** | Vitest (frontend), PHPUnit (backend) |

## Prerequisites

- **PHP** 8.1+, **Composer** 2.x
- **Node.js** 18+, **npm** or **pnpm**
- **MySQL** 8+ (or MariaDB / SQLite for development)
- **Git**

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/Noahbrat/cakevue-starter.git
cd cakevue-starter

# 2. API setup
cd api
cp .env.example .env           # Edit with your DB credentials
cp config/app_local.example.php config/app_local.php
composer install
bin/cake migrations migrate     # Create tables

# 3. Frontend setup
cd ../frontend
npm install                     # or pnpm install
npm run dev                     # Starts Vite on http://localhost:5173

# 4. Start the API server (separate terminal)
cd api
bin/cake server -p 8765         # PHP built-in server at http://localhost:8765
```

The Vite dev server proxies `/api` requests to `localhost:8765` automatically.

## Project Structure

```
cakevue-starter/
├── api/                         # CakePHP 5 API backend
│   ├── config/
│   │   ├── Migrations/          # Database migrations
│   │   ├── app.php              # Core config
│   │   ├── app_local.example.php
│   │   ├── routes.php           # API route definitions
│   │   └── bootstrap.php
│   ├── src/
│   │   ├── Application.php      # Middleware stack
│   │   ├── Controller/
│   │   │   ├── Api/
│   │   │   │   ├── AppController.php   # Base API controller
│   │   │   │   ├── ItemsController.php # Example CRUD resource
│   │   │   │   └── UsersController.php # Auth endpoints
│   │   │   ├── JwtAuthTrait.php
│   │   │   └── Trait/
│   │   ├── Middleware/
│   │   │   ├── CorsMiddleware.php
│   │   │   └── RateLimitingMiddleware.php
│   │   └── Model/
│   │       ├── Entity/
│   │       └── Table/
│   └── composer.json
│
├── frontend/                    # Vue 3 SPA frontend
│   ├── src/
│   │   ├── assets/              # Global CSS (Tailwind)
│   │   ├── components/          # Reusable Vue components
│   │   │   └── AppNavbar.vue
│   │   ├── layouts/             # Layout wrappers
│   │   │   └── DefaultLayout.vue
│   │   ├── router/              # Vue Router config + guards
│   │   │   └── index.ts
│   │   ├── services/            # API client + storage
│   │   │   ├── api.ts           # Axios instance + resource APIs
│   │   │   └── storage.ts       # Token persistence (localStorage + cookie)
│   │   ├── stores/              # Pinia stores
│   │   │   ├── auth.ts
│   │   │   └── items.ts
│   │   ├── types/               # TypeScript interfaces
│   │   │   └── api.ts
│   │   ├── utils/               # Utility functions
│   │   │   └── navigation.ts
│   │   ├── views/               # Page-level components
│   │   │   ├── HomeView.vue
│   │   │   ├── ItemsView.vue
│   │   │   ├── LoginView.vue
│   │   │   └── RegisterView.vue
│   │   ├── App.vue              # Root component (sidebar layout)
│   │   └── main.ts              # App entry point
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── shared/                      # Shared TypeScript types
│   └── src/
│       ├── index.ts
│       └── types/api.ts
│
├── CLAUDE.md                    # AI-assisted dev conventions
├── README.md                    # This file
└── package.json                 # Root workspace scripts
```

## Auth Flow

1. **Registration** → `POST /api/users/register` → creates user with bcrypt-hashed password
2. **Login** → `POST /api/users/jwt_login` → returns `access_token` + `refresh_token`
3. **Authenticated requests** → Axios interceptor auto-attaches `Authorization: Bearer <token>`
4. **Token refresh** → When access token expires (< 5 min remaining), interceptor calls `POST /api/users/jwt_refresh`
5. **Logout** → `POST /api/users/logout` → blacklists refresh token, clears local storage

Tokens are stored using **dual-write** (localStorage + cookie fallback) for Safari iOS resilience.

## Adding a New CRUD Resource

### 1. Backend (CakePHP)

```bash
# Generate migration
bin/cake bake migration CreateProjects name:string description:text user_id:uuid status:string created modified

# Run it
bin/cake migrations migrate

# Create the model files
bin/cake bake model Projects

# Create the controller (copy ItemsController as template)
cp src/Controller/Api/ItemsController.php src/Controller/Api/ProjectsController.php
# Edit: rename class, update model references
```

Add the route in `config/routes.php`:
```php
$routes->resources('Projects', [
    'controller' => 'Api/Projects',
]);
```

### 2. Frontend (Vue)

**Types** — Add to `frontend/src/types/api.ts`:
```typescript
export interface Project {
    id: number;
    user_id: string;
    name: string;
    description?: string;
    status: 'active' | 'archived';
    created?: string;
    modified?: string;
}
export type ProjectInput = Omit<Project, 'id' | 'user_id' | 'created' | 'modified'>;
```

**API** — Add to `frontend/src/services/api.ts`:
```typescript
export const projectsApi = {
    getAll: (page = 1, limit = 20) =>
        api.get<PaginatedApiResponse<Project[]>>(`/projects.json?page=${page}&limit=${limit}`),
    getById: (id: number) =>
        api.get<ApiResponse<Project>>(`/projects/${id}.json`),
    create: (data: ProjectInput) =>
        api.post<ApiResponse<Project>>('/projects.json', data),
    update: (id: number, data: Partial<ProjectInput>) =>
        api.put<ApiResponse<Project>>(`/projects/${id}.json`, data),
    delete: (id: number) =>
        api.delete<ApiResponse<null>>(`/projects/${id}.json`),
};
```

**Store** — Copy `stores/items.ts` → `stores/projects.ts` and adapt.

**View** — Copy `views/ItemsView.vue` → `views/ProjectsView.vue` and adapt.

**Route** — Add to `router/index.ts`:
```typescript
{
    path: '/projects',
    name: 'projects',
    component: () => import('../views/ProjectsView.vue'),
    meta: { requiresAuth: true },
},
```

## Environment Variables

### Frontend (`frontend/.env.development`)
```
VITE_API_BASE_URL=/api
```

### Backend (`api/.env`)
```
DATABASE_URL=mysql://user:pass@localhost/cakevue_starter
JWT_SECRET=your-secret-key
```

## Available Scripts

### Frontend
| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Type-check + production build |
| `npm run preview` | Preview production build |
| `npm run test` | Run Vitest unit tests |
| `npm run lint` | Lint + fix with ESLint |
| `npm run type-check` | TypeScript type checking |

### Backend
| Command | Description |
|---------|-------------|
| `bin/cake server -p 8765` | Start PHP dev server |
| `bin/cake migrations migrate` | Run database migrations |
| `vendor/bin/phpunit` | Run PHPUnit tests |

## License

MIT
