# Mintix frontend

The web application for browsing concerts, creating events, selecting seats, and managing tickets through a Solana wallet.

Built with React 18, React Router, Tailwind CSS, and Solana Wallet Adapter. The build uses Create React App with `react-app-rewired` for the browser polyfills needed by the Solana libraries.

## Local setup

Run these commands from the repository root:

```bash
cd app
npm ci
cp .env.example .env.local
```

Set the local API and RPC URLs in `.env.local`:

```dotenv
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_SOLANA_RPC_URL=https://api.testnet.solana.com
```

Start the API using the [backend instructions](../backend/README.md), then start the frontend:

```bash
npm start
```

Open [localhost:3000](http://localhost:3000). Restart the development server after changing environment variables.

## Commands

| Command         | Purpose                                 |
| --------------- | --------------------------------------- |
| `npm start`     | Run the development server              |
| `npm run build` | Write the production bundle to `build/` |
| `npm test`      | Open the Jest test runner               |

The test setup still needs work; the starter assertion in `src/App.test.js` does not describe the current application.

## Source layout

| Path              | Contents                                         |
| ----------------- | ------------------------------------------------ |
| `src/pages/`      | Home and concert detail pages                    |
| `src/components/` | Booking, ticket, organizer, and admin interfaces |
| `src/context/`    | Shared concert and ticket state                  |
| `src/services/`   | API, authentication, and blockchain calls        |
| `src/utils/`      | Anchor setup, formatting, and ticket helpers     |
| `src/idl.json`    | Solana program interface used by the client      |

## Wallet and network settings

The wallet provider in `src/App.js` and the Anchor connection in `src/utils/anchor.js` currently use Testnet. The payment service reads `REACT_APP_SOLANA_RPC_URL` separately.

Changing an environment variable alone does not switch every connection. Check those files together when changing networks or deploying another program.

The API address must include `/api`. The frontend also contains older requests with fixed addresses, which are part of the ongoing API cleanup.
