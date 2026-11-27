# Foodies

Foodies is a full-stack food ordering application with a React customer website,
an Express/MongoDB API, and an optional separate admin application.

> This repository is a development project under active implementation. The
> customer UI currently uses bundled demo data, while the backend provides
> food-management API endpoints.

## How the project works

### Customer flow

1. The home page shows a food banner and menu categories.
2. Choosing a category filters the available dishes.
3. The user adds dishes to the cart with the `+` and `-` controls.
4. Cart data is kept in React context for the duration of the browser session.
5. The cart displays the subtotal, delivery fee, and estimated total.
6. **Proceed to Pay** opens the delivery-information form.
7. The sign-in popup displays login and account-creation UI.

### Intended full-stack flow

- The React frontend presents and filters food items.
- The Express backend exposes food CRUD routes.
- MongoDB stores food records.
- Multer accepts uploaded food images and stores them in `backend/uploads`.
- The API returns image paths that can be served under `/images`.
- The optional admin application is intended to add or remove menu items.

The customer frontend currently uses `frontend/src/assets/frontend_assets/assets.js`
as its data source. It does not yet fetch `/api/food/list` in
`StoreContext.jsx`, and cart/login/order state is not persisted in MongoDB.

## Project structure

```text
foodies/
├── frontend/       Customer-facing React and Vite application
├── backend/        Express API and MongoDB integration
└── admin/          Optional React admin application
```

### Frontend

- React 19
- Vite
- React Router
- React Context for in-memory cart state
- Static menu and food assets

### Backend

- Node.js
- Express
- MongoDB and Mongoose
- Multer for image uploads
- CORS
- Nodemon

## Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB Atlas cluster or a local MongoDB database
- Internet access for MongoDB Atlas and Google Fonts

Verify Node and npm:

```powershell
node --version
npm --version
```

## Installation

From the project directory:

```powershell
cd frontend
npm ci

cd ..\backend
npm ci
```

The optional admin portal has separate dependencies:

```powershell
cd ..\admin
npm ci
```

## MongoDB configuration

The backend currently contains its MongoDB connection configuration in
`backend/config/db.js`. It should be moved to an environment variable before
publishing or sharing the project.

Create `backend/.env`:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/foodies
```

Then update `backend/config/db.js` to use the environment variable:

```js
import mongoose from "mongoose";

export const connectDB = async () => {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log("DB Connected");
};
```

Load the environment file by adding `import "dotenv/config"` near the top of
`backend/server.js`, or by starting the server with an appropriate environment
loader.

Never commit a real MongoDB username, password, or connection string. If a
shared connection string was already committed, rotate its database password.

## Running the application

### Start the backend

Open a PowerShell terminal:

```powershell
cd backend
npm run server
```

The API listens on `http://localhost:4000`.

Check the server at:

```text
http://localhost:4000/
```

### Start the customer frontend

Open a second terminal:

```powershell
cd frontend
npm run dev
```

Vite prints the available local URL, usually:

```text
http://localhost:5173/
```

If ports 5173 or 5174 are already occupied, Vite automatically chooses the next
available port.

## API endpoints

All food routes are mounted under `/api/food`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/food/list` | Return all stored food items |
| `POST` | `/api/food/add` | Add a food item with an image |
| `POST` | `/api/food/remove` | Remove a food item by ID |

Uploaded files are available through:

```text
http://localhost:4000/images/<filename>
```

Example response from the list endpoint:

```json
{
  "success": true,
  "data": []
}
```

## Routes in the customer application

| Route | Page |
| --- | --- |
| `/` | Home, category menu, dishes, and app-download section |
| `/cart` | Shopping cart and totals |
| `/order` | Delivery information and order summary |

The sign-in form is currently a popup and does not perform authentication.

## Current implementation limitations

- The frontend menu is hardcoded rather than loaded from MongoDB.
- Login and account creation do not call a backend authentication API.
- Cart contents are not saved in local storage or MongoDB.
- Checkout only displays a form and does not create an order or charge a payment.
- The backend food controller has implementation typos that must be corrected
  before the add-food route works reliably.
- MongoDB connection success, network configuration, and database credentials
  are required before the API can serve data.
- The admin portal is independent and is not required to run the customer site.

## Production build

Build the customer frontend:

```powershell
cd frontend
npm run build
```

The optimized output is written to `frontend/dist`.

Lint the frontend:

```powershell
cd frontend
npm run lint
```

## GitHub Pages

The customer frontend can be deployed through GitHub Pages with the included
workflow at `.github/workflows/deploy.yml`. It builds `frontend/` and publishes
`frontend/dist` whenever `main` receives a push.

After pushing:

1. Open the repository **Settings**.
2. Open **Pages**.
3. Select **GitHub Actions** as the deployment source.
4. Run or wait for the `Deploy customer frontend to GitHub Pages` workflow.

The resulting URL will be:

```text
https://aditisharma0040.github.io/food-del-mern/
```
