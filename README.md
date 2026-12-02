# Empire Server

![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-00684A?logo=mongodb&logoColor=white)
![pnpm 10.14.0](https://img.shields.io/badge/pnpm-10.14.0-F69220?logo=pnpm&logoColor=black)
[![MIT License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

Empire Server is a REST API for an e-commerce storefront. It handles customer accounts, product browsing, Paystack checkout, order history, and blog publishing. It runs on Node.js and Express, stores application data in MongoDB through Mongoose, and uses Axios for server-side requests to Paystack.

[Quick start](#quick-start) · [Configuration](#configuration) · [API reference](#api-reference) · [Project structure](#project-structure) · [Implementation status](#implementation-status)

## 🛍️ What the API supports

- **Customer accounts** — Registration, login, logout, session refresh, and a current-user profile. Passwords are hashed with bcrypt.
- **Product catalog** — Public product listing and individual product lookup with populated category details.
- **Checkout and orders** — Paystack transaction initialization and verification, buyer order history, status updates, cancellation, and deletion.
- **Blog** — Public listing and slug-based lookup, plus authenticated creation, editing, and deletion.

<a id="quick-start"></a>

## 🚀 Quick start

Use Node.js 22, pnpm 10.14.0, and a reachable MongoDB instance. Checkout also requires a Paystack test secret key and transaction endpoints.

```bash
git clone https://github.com/devvyhac/empire-server.git
cd empire-server
pnpm install --frozen-lockfile
```

Create a `.env` file in the repository root with the values below, then run `pnpm dev` to start the server with Nodemon or `pnpm start` to run it directly with Node.js. The default API base URL is `http://localhost:9000/api`.

<a id="configuration"></a>

## ⚙️ Configuration

```dotenv
NODE_ENV=development
PORT=9000
FRONTEND=http://localhost:3000
MONGO_DB_URI=mongodb://127.0.0.1:27017/empire
JWT_SECRET=replace-with-a-long-random-secret

# Optional for local development. Omit for host-only cookies.
# DOMAIN=example.com

# Use test credentials for development checkout.
# PAYSTACK_SECRET_KEY=your-paystack-test-secret
# PAYSTACK_INIT_PAYMENT_URL=https://api.paystack.co/transaction/initialize
# PAYSTACK_VERIFY_PAYMENT_URL=https://api.paystack.co/transaction/verify
```

| Variable | Purpose |
| --- | --- |
| `MONGO_DB_URI` | Required MongoDB connection URI. Use this exact name even though the startup error refers to `MONGODB_URI`. |
| `JWT_SECRET` | Secret used to sign and verify access tokens. Required for authentication. |
| `FRONTEND` | Allowed browser origin for credentialed CORS requests. Set it to the storefront origin, including its scheme and port. |
| `PORT` | HTTP listening port. Defaults to `9000`. |
| `NODE_ENV` | Set to `production` to enable `Secure` and `SameSite=None` on auth cookies. Other values use `SameSite=Strict`. |
| `DOMAIN` | Optional cookie domain. Omit it for localhost or host-only cookies. |
| `PAYSTACK_SECRET_KEY` | Server-side credential for Paystack requests. |
| `PAYSTACK_INIT_PAYMENT_URL` | Full URL for Paystack transaction initialization. |
| `PAYSTACK_VERIFY_PAYMENT_URL` | Verification base URL. The server appends `/<reference>`. |

The [Procfile](Procfile) defines the web process as `node server.js`. Set deployment variables through the hosting platform and serve the API over HTTPS when using production cookies. The repository ignores local `.env` files.

<a id="api-reference"></a>

## 📡 API reference

### Authentication and profile

Registration and login set two HTTP-only cookies. The JWT access token lasts 15 minutes, and the MongoDB-backed refresh token lasts one day. Protected routes read the `accessToken` cookie. Browser clients calling the API from the configured storefront origin should use `credentials: "include"` with Fetch or `withCredentials: true` with Axios.

| Method | Path | Input or access |
| --- | --- | --- |
| POST | `/api/auth/register` | JSON with `firstName`, `lastName`, `email`, and `password`. |
| POST | `/api/auth/login` | JSON with `email` and `password`. |
| POST | `/api/auth/refresh-token` | Refresh-token cookie. Issues a new access token. |
| POST | `/api/auth/logout` | Clears both auth cookies and removes the stored refresh token if supplied. |
| GET | `/api/user/me` | Access-token cookie. Returns the current user's profile. |

### Catalog and blog

| Method | Path | Access or behavior |
| --- | --- | --- |
| GET | `/api/products` | Public. Lists products with category details. |
| GET | `/api/products/:slug` | Public. Pass the product's MongoDB `_id` in the `:slug` segment. |
| GET | `/api/blogs` | Public. Lists blog posts. |
| GET | `/api/blogs/:slug` | Public. Looks up a post by its generated slug. |
| POST | `/api/blogs` | Access-token cookie. Creates a post from `title`, `description`, `content`, and `author` (a MongoDB user ID). |
| PUT | `/api/blogs/:slug` | Access-token cookie. Updates a post. |
| DELETE | `/api/blogs/:slug` | Access-token cookie. Deletes a post. |

### Checkout and orders

Every route below requires the access-token cookie. The `:id` parameter is the application's `orderId` reference, such as `ORD-YYYYMMDD-XXXXXXXX`.

| Method | Path | Behavior |
| --- | --- | --- |
| POST | `/api/order` | Initializes a Paystack transaction, creates or updates a pending order, and returns `access_code`. |
| POST | `/api/order/verify` | Accepts a JSON body with `reference` and checks the transaction with Paystack. |
| GET | `/api/order/me` | Lists orders for the signed-in buyer. |
| GET | `/api/order/me/:id` | Retrieves an order belonging to the signed-in buyer. |
| PUT | `/api/order/me/:id/status` | Updates the buyer's order using the JSON field `status`. |
| PUT | `/api/order/me/:id/cancel` | Sets the buyer's order status to `cancelled`. |
| DELETE | `/api/order/me/:id` | Deletes the buyer's order. |
| PUT | `/api/order/me/:id/payment` | Updates payment status using the JSON field `paymentStatus`. See [implementation status](#implementation-status). |

The checkout request takes `email`, `totalAmount`, and an `order` object. For a new order, supply the buyer's MongoDB user ID in `order.buyer`, product IDs with `quantity` and `price` in `order.items`, and `address`, `city`, `state`, `country`, and `zipCode` in `order.shippingDetails`. The server multiplies the submitted total by 100 and stores it in minor currency units.

### Try the API locally

With the server and MongoDB running, request the catalog. It can return an empty product list on a fresh database. Register with a fresh development email and reuse the cookie jar to retrieve the profile.

```bash
curl http://localhost:9000/api/products

curl -c cookies.txt -H "Content-Type: application/json" \
  -d '{"firstName":"Ada","lastName":"Okafor","email":"ada@example.com","password":"local-demo-password"}' \
  http://localhost:9000/api/auth/register

curl -b cookies.txt http://localhost:9000/api/user/me
```

These examples use Bash quoting. The cookie jar contains session credentials and belongs outside version control.

<a id="project-structure"></a>

## 🗂️ Project structure

```text
empire-server/
├── server.js       Express entry point, middleware, and mounted routes
├── config/         MongoDB connection setup
├── routes/         HTTP route definitions
├── controllers/    Request handlers and Paystack integration
├── models/         Mongoose schemas and models
├── middlewares/    Authentication and middleware scaffolding
├── package.json    Dependencies and run scripts
└── Procfile        Deployment web process
```

<a id="implementation-status"></a>

## 🧭 Implementation status

- Cart, categories, integrations, promotions, reviews, seller applications, and wishlists have route scaffolding. Their routers are unmounted in [server.js](server.js). Guest orders have model scaffolding.
- Product writes, password recovery, email verification, password changes, and user management beyond the current-user profile are placeholder handlers. The duplicate `GET /api/order/me` registration leaves the all-orders handler unreachable because the buyer history handler responds first.
- Use test credentials for checkout. Before accepting live payments, enforce ownership and role checks on payment mutations, derive order totals from server-side catalog data, and validate the transaction's status, amount, and association with the order during verification. [Order controller](controllers/order.controller.js)
- Blog create, update, and delete routes require a valid session. Author and role enforcement should be added before enabling blog writes for a public storefront. [Blog controller](controllers/blog.controller.js)
- The repository currently has no test or database seed script. The local requests above provide a starting point for smoke testing.

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE).
