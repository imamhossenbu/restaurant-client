# Bistro Boss

Bistro Boss: restaurant web app with menu, cart, Stripe payment and dashboard. React and Firebase.

## Features

- Menu and ordering by category
- Cart and Stripe payment with payment history
- Admin pages for menu items and users

## Tech stack

React, Vite, Firebase Auth, Stripe, TanStack Query, Tailwind CSS

## Run locally

```bash
git clone https://github.com/imamhossenbu/restaurant-client.git
cd restaurant-client
npm install
```

Create a `.env` file with your own values:

```env
VITE_apiKey=
VITE_authDomain=
VITE_projectId=
VITE_storageBucket=
VITE_messagingSenderId=
VITE_apiId=
VITE_IMAGE_HOSTING_KEY=
VITE_Payment_Gateway_PK=
```

Then start it:

```bash
npm run dev
```

## Note

The app expects its API at `http://localhost:3000`. The server is not part of this repository.
