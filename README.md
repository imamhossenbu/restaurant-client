<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Bistro Boss cover with a sample of its code">

# Bistro Boss

**Bistro Boss: restaurant web app with menu, cart, Stripe payment and dashboard**

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/daisyUI-1AD1A5?style=flat-square&logo=daisyui&logoColor=black" alt="daisyUI">
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
<img src="https://img.shields.io/badge/React%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="React Query">
<img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe">

</div>

---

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
