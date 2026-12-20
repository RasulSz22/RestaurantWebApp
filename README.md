# Restaurant Web App

A restaurant ordering app with a customer menu and a staff dashboard. Diners can browse dishes, add items to a cart, enter table details and place an order. Staff can update the menu, change order status and review feedback.

**Frontend** · React · TypeScript · Vite · Tailwind CSS · Lucide React
**Backend** · Node.js · Express · SQL Server · mssql · msnodesqlv8

## A table-to-kitchen walkthrough

1. Open the landing page and select the menu, or append `?menu=true` to the site URL.
2. Browse main courses, desserts, drinks, salads and starters. Add dishes to the cart and enter the customer and table details.
3. Open `/admin` or `?admin=true` in a separate window. Sign in with a local staff account to manage the order.
4. Follow the order through the kitchen. The Azerbaijani labels are **Yeni** (new), **Hazırlanır** (preparing), **Hazırdır** (ready) and **Təhvil verilib** (delivered).

For a QR menu, encode the customer URL with `?menu=true`. The current client calls localhost, so phone testing requires a reachable API address in the frontend and a reachable web server.

## How the app connects

[MenuView](src/app/components/MenuView.tsx), [AdminDashboard](src/app/components/AdminDashboard.tsx) and [Feedback](src/app/components/Feedback.tsx) call the [Express API](backend/index.js) at `http://localhost:4000`. The active client uses these routes for menu, order and feedback data. The repository also contains a Supabase directory.

| Resource | Operations |
| --- | --- |
| /api/menu | List, create, edit and delete dishes |
| /api/orders | Submit orders, list orders, update status and delete |
| /api/feedback | Submit and read customer feedback |
| /api/auth | Staff login and logout |

## Local development

Use Node.js with npm. The database adapter in [backend/db.js](backend/db.js) targets Windows, SQL Server Express and **ODBC Driver 17 for SQL Server** with Windows authentication.

### 1. Prepare SQL Server

The configured instance is `localhost\SQLEXPRESS` and the database is `RESTAURANTWEBAPP`. Adjust the local configuration as needed. [users.sql](backend/users.sql) covers staff accounts. A complete database migration for the remaining tables is not included. Prepare these tables using the queries in [index.js](backend/index.js) as the field reference.

| Table | Fields used by the API |
| --- | --- |
| Menu | id, name, price, description, category, imageUrl |
| Orders | id, items, customerName, tableNumber, tableDescription, totalPrice, status, createdAt |
| Feedback | id, name, email, type, message, createdAt, rating |
| Users | id, username, password, language |

### 2. Start the API

The backend manifest lists Express and CORS. The additional runtime packages imported by the server are installed locally below. Set a private JWT secret before starting.

```powershell
cd backend
npm ci
npm install --no-save mssql msnodesqlv8 bcryptjs jsonwebtoken
$env:JWT_SECRET = [Guid]::NewGuid().ToString('N') + [Guid]::NewGuid().ToString('N')
npm start
```

### 3. Start the web client

Open another terminal at the repository root.

```powershell
npm ci
npm run dev
```

Open the local URL printed by Vite. Use `npm run build` to compile the frontend. A quick connection check is to open [the menu endpoint](http://localhost:4000/api/menu) and compare the returned dishes with the customer menu.

## Before sharing a deployment

Use a dedicated staff account and private configuration. Verify server-side authorization for management routes before exposing the app publicly. See [attributions](ATTRIBUTIONS.md) for third-party resources.
