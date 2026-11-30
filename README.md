# Mintix

Concert ticketing on Solana, developed for my final-year thesis.

Mintix brings event browsing, seat selection, and wallet-based ticketing into one web application. This repository contains the React frontend, the Node.js API, and the Solana program written with Anchor.

**Live demo:** [tugasakhir-mintix-bjin.vercel.app](https://tugasakhir-mintix-bjin.vercel.app). The hosted API is no longer running, so the demo shows the interface only. Run the API locally for the full flow.

## What the project covers

- Browsing concerts, ticket sections, and available seats.
- Submitting an event with its details and poster for admin review.
- Connecting a Solana wallet and creating a ticket.
- Viewing owned tickets, listing tickets for resale, and checking tickets at entry.
- Tracking seat availability through the API and Socket.IO.

## Project structure

| Directory                                                      | Contents                                                                     |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [app/](app/)                                                   | React 18 frontend with React Router, Tailwind CSS, and Solana Wallet Adapter |
| [backend/](backend/)                                           | Express API, MongoDB models, uploads, and seat-locking services              |
| [programs/concert_nft_tickets/](programs/concert_nft_tickets/) | Rust program for concert and ticket accounts                                 |
| [tests/](tests/)                                               | Anchor integration tests                                                     |
| [scripts/](scripts/)                                           | Scripts for interacting with the Solana program                              |

The browser handles the wallet connection. The API stores application records in MongoDB and serves event posters. The Solana program defines the concert and ticket instructions.

## Running locally

Start MongoDB and the API before running the frontend.

1. Follow the [backend setup](backend/README.md) to configure the database and start the API.
2. Follow the [frontend setup](app/README.md) to install dependencies and start the web application.
3. Open [localhost:3000](http://localhost:3000) and connect a wallet when a flow requires one.

The API uses port 5000 by default. The frontend API URL includes the `/api` suffix.

To run MongoDB and the API with Docker instead, set `JWT_SECRET` in a `.env` file at the repository root and run `docker compose up`.

## Solana program

The Rust program uses Anchor 0.28.0. Working on the program also requires Rust, the Solana CLI, Anchor CLI, and the root JavaScript dependencies.

From the repository root:

```bash
yarn install
anchor build
```

`anchor test` runs the integration tests in `tests/`. Check the wallet path and cluster in [Anchor.toml](Anchor.toml) before running it.

The frontend currently points to Solana Testnet, while the Anchor provider defaults to Localnet. Keep the network, deployed program ID, and IDL aligned when testing the full flow.

## Development status

This is an academic prototype. Frontend and API cleanup is ongoing, along with end-to-end testing of wallet sign-in, ticket creation, resale, and verification.

## Author

[Rianco Marcellino Andreas](https://github.com/marcelaritonang)
