# Happy Hoppy Eats: Backend API

REST API for a food ordering app, with customer and admin roles.

**Stack:** Node.js, TypeScript (ES modules), Express 5, MongoDB with Mongoose, JWT, bcryptjs, Zod, Pexels API.

> The repository name mentions AI, but the backend has no AI features yet.

## Features
- Registration, login, token refresh, logout, password change, account deactivation and reactivation
- Categories, foods (search, featured, available) and food options such as sizes or add-ons
- Food images searched on Pexels and saved to the database
- Customer addresses, cart and orders
- Admin management of the menu, images, customers and order status

## Setup
You need Node.js 18 or newer, MongoDB and a Pexels API key.

```bash
cd backend
npm install
# These are imported by the code but missing from package.json
npm install mongoose cors dotenv jsonwebtoken bcryptjs zod
npm install -D @types/cors @types/jsonwebtoken
```

Create `backend/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/happy-hoppy-eats
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me-too
PEXELS_API_KEY=your-key
CLIENT_URL=http://localhost:5173   # optional
```

```bash
npm run dev                # development
npm run build && npm start # production
```

Health check: `GET /api/v1/health`

There is no admin sign-up. Register a user, then set `role: "admin"` on it in MongoDB.

## Structure
```
src/
  server.ts, app.ts   startup and route mounting
  config/             environment, database, Pexels
  routes/             URL definitions
  controllers/        request handling
  services/           business logic
  models/             Mongoose schemas
  validations/        Zod schemas
  middleware/         authentication, admin check, errors
  types/, utils/
```

## API
All paths start with `/api/v1`. Protected routes need `Authorization: Bearer <accessToken>`. Access tokens last 15 minutes. Refresh tokens last 7 days and are set as an HttpOnly cookie.

| Base | Access | Endpoints |
|---|---|---|
| `/auth` | Public | `POST /register`, `/login`, `/reactivate`, `/refresh`, `/logout`, `/admin/login`, `/reset-test-password` |
| `/auth` | User | `GET /me`, `PATCH /profile`, `PATCH /password` |
| `/auth` | Admin | `GET /admin/me` |
| `/user` | User | `GET, PATCH /profile`, `PATCH /avatar`, `/phone`, `/status` |
| `/admin` | Admin | `GET /users`, `GET /users/:id`, `PATCH /users/:id/status` |
| `/categories` | Public read, admin write | `GET /`, `/:id`; `POST /`; `PATCH /:id`, `/:id/status`; `DELETE /:id` |
| `/foods` | Public read, admin write | `GET /`, `/available`, `/featured`, `/search`, `/category/:categoryId`, `/:id`; `POST /`; `PATCH /:id`, `/:id/status`; `DELETE /:id` |
| `/food-options` | Public read, admin write | `GET /`, `/:id`, `/food/:foodId/group/:groupName`; `POST /`; `PATCH /:id`, `/:id/status`; `DELETE /:id` |
| `/images` | Admin | `GET /search`, `/`, `/:id`; `POST /`; `PATCH /:id/usage`; `DELETE /:id` |
| `/addresses` | User | `POST /`; `GET /`, `/:id`; `PATCH /:id`, `/:id/default`; `DELETE /:id` |
| `/cart` | User | `GET /`; `POST /items`; `PATCH, DELETE /items/:itemId`; `DELETE /` |
| `/orders` | User | `POST /`; `GET /my`, `/my/:id`; `PATCH /my/:id/cancel` |
| `/orders` | Admin | `GET /admin/all`, `/admin/:id`; `PATCH /admin/:id/status` |

**Order statuses:** `pending`, `confirmed`, `preparing`, `ready`, `out_for_delivery`, `delivered`, `cancelled`. Customers can cancel only while `pending` or `confirmed`. The delivery fee and discount are currently 0.

## Known issues
1. **Critical:** `POST /auth/reset-test-password` needs no login, so anyone who knows an email can reset that account's password, including an admin's. Remove it before deploying.
2. A customer disabled by an admin can re-enable the account through `/auth/reactivate`.
3. Invalid input on cart, address and order routes returns 500 instead of 400.
4. Orders use the prices saved in the cart, and option availability is not checked.
5. Admins can move an order from any status to any other.
6. Deleting a category or food does not handle the records that depend on it.
7. `node_modules/` and `dist/` are committed. Add them to `.gitignore`.
8. There are no automated tests.
