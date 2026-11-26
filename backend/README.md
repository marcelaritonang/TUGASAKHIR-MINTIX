# Mintix API

The Express API used by the Mintix frontend. It stores concerts, users, and ticket records in MongoDB, serves uploaded event posters, and coordinates seat reservations with Socket.IO.

The server entry point is `src/server.js`.

## Local setup

Install Node.js, npm, and MongoDB, then run the following from the repository root:

```bash
cd backend
npm ci
cp .env.example .env
```

Fill in `.env` with your local settings:

```dotenv
PORT=5000
MONGO_URI=mongodb://localhost:27017/concert_nft_tickets
JWT_SECRET=
SOLANA_RPC_URL=https://api.testnet.solana.com
NODE_ENV=development
```

Set `JWT_SECRET` to a random value before starting the server. Keep the populated `.env` file local.

```bash
npm run dev
```

Use `npm start` to run the server without the development watcher. The default API address is [localhost:5000/api](http://localhost:5000/api).

Check the server health with:

```bash
curl http://localhost:5000/health
```

## Configuration

| Variable         | Usage                                                                  |
| ---------------- | ---------------------------------------------------------------------- |
| `PORT`           | HTTP server port; defaults to 5000                                     |
| `MONGO_URI`      | MongoDB connection string                                              |
| `DATABASE_URL`   | Alternative MongoDB connection string; takes priority over `MONGO_URI` |
| `JWT_SECRET`     | JWT and session signing secret                                         |
| `SOLANA_RPC_URL` | RPC endpoint used by the blockchain service                            |
| `FRONTEND_URL`   | Frontend origin included in the CORS configuration                     |
| `NODE_ENV`       | Development or production behavior                                     |

The database fallback points to the Docker hostname `concert-mongodb`. Set `MONGO_URI` explicitly when running MongoDB on your own machine.

## API routes

Routes are registered in `src/server.js`. The main groups are:

| Prefix            | Purpose                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| `/api/auth`       | Wallet login, nonce requests, session validation, and logout              |
| `/api/concerts`   | Concert listings, event submissions, seat information, and review updates |
| `/api/tickets`    | Ticket records, minting requests, reservations, resale, and verification  |
| `/api/admin`      | Admin review queues and concert statistics                                |
| `/api/blockchain` | Transaction lookup and blockchain-related requests                        |

Examples from the current route definitions:

| Method | Route                         | Purpose                                                  |
| ------ | ----------------------------- | -------------------------------------------------------- |
| GET    | `/api/concerts`               | List concerts                                            |
| POST   | `/api/concerts`               | Submit an event; accepts a `posterImage` multipart field |
| GET    | `/api/concerts/me/pending`    | View the connected organizer's submissions               |
| GET    | `/api/tickets`                | Read the authenticated user's tickets                    |
| POST   | `/api/tickets/mint`           | Submit a ticket creation request                         |
| GET    | `/api/tickets/market`         | List tickets available for resale                        |
| PUT    | `/api/tickets/:id/verify`     | Mark a ticket as verified                                |
| GET    | `/api/admin/concerts/pending` | Read the admin review queue                              |

Protected routes read the JWT from the `x-auth-token` header. See the route files for the middleware applied to each endpoint.

## Source layout

| Path                  | Contents                                         |
| --------------------- | ------------------------------------------------ |
| `src/controllers/`    | Request handlers                                 |
| `src/models/`         | MongoDB schemas                                  |
| `src/routes/`         | API routes and route-specific middleware         |
| `src/services/`       | Blockchain, WebSocket, and seat-locking services |
| `src/middleware/`     | Authentication and admin checks                  |
| `src/utils/upload.js` | Poster upload handling                           |
| `public/uploads/`     | Uploaded images served at `/uploads`             |
| `idl/`                | Anchor program interface                         |
| `scripts/`            | Database inspection and IDL utilities            |

## Current limitations

Seat locks use server memory, so they are cleared when the server restarts. This version does not have an automated backend test suite configured. Wallet authentication and transaction flows still need end-to-end verification with the frontend and deployed Solana program.

See the [project overview](../README.md) for the rest of Mintix.
