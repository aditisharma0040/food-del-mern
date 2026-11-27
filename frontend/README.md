# Foodies Customer Frontend

The customer-facing React application for Foodies is built with Vite. It presents
a restaurant-style menu, category filters, an in-memory shopping cart, and a
delivery-information page.

For database setup and backend API details, see the
[project README](../README.md).

## Customer experience

1. **Browse dishes** on the home page.
2. **Filter categories** such as Salad, Rolls, Pasta, Cake, and Pure Veg.
3. **Add dishes** to the cart from a food card.
4. **Adjust quantities** or remove an item using the cart controls.
5. **View totals** including subtotal and delivery charges.
6. **Continue to checkout** to enter delivery information.
7. **Open sign in** from the navigation bar to view the login popup.

## Run locally

Requirements:

- Node.js 18 or newer
- npm

Install dependencies and start Vite:

```powershell
cd frontend
npm ci
npm run dev
```

Vite normally serves the site at:

```text
http://localhost:5173/
```

Vite reports the exact URL in the terminal if that port is occupied.

## Build and lint

```powershell
npm run build
npm run lint
npm run preview
```

`npm run preview` serves the contents of `dist` locally after a build.

## Main routes

- `/` - Home page
- `/cart` - Cart
- `/order` - Delivery information

## Data and state

The current menu comes from
`src/assets/frontend_assets/assets.js`, not the backend. Cart quantities and
totals are held in `src/Context/StoreContext.jsx` using React Context and are
reset whenever the page is refreshed.

The login popup and checkout form are visual prototypes. They do not yet
authenticate users, save orders, or submit payments.

## Technologies

- React 19
- React Router
- Vite
- Context API
- CSS
