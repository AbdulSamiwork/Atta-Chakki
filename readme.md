# Atta Chakki (Suchi Chakki)

<p align="center">
  <img src="Atta Chakki Frontend/public/logo.png" alt="Suchi Chakki logo" width="120" />
</p>

<p align="center">
  <strong>Freshly ground flour, grains and everyday essentials — with convenient ordering and delivery.</strong>
</p>

<p align="center">
  <a href="https://suchi-chakki.vercel.app/">Customer Storefront</a>
</p>

---

## Overview

**Atta Chakki** is a full-stack online store and operations platform for Suchi Chakki. Customers can explore flour, grains, spices and other store categories, place orders for delivery or pickup, request custom grain mixes, and follow order progress. The project also includes an administration workspace for managing day-to-day store operations and a delivery experience with live location tracking.

The repository is split into three main applications:

- **Atta Chakki Frontend** — React customer storefront, account area, delivery panel and admin dashboard.
- **Atta_Chakki_API** — PHP API and backend business logic with a MySQL database.
- **socket-server** — Node.js service for Socket.IO real-time events and email delivery.

## Features

### Customer storefront

- Browse product categories and available store products.
- View featured products, special offers, coupons and store content.
- Add products to a cart and place orders.
- Choose delivery or store pickup where supported by the selected items.
- Enter delivery details and select a location using the map-based address flow.
- Apply eligible coupon codes during checkout.
- Submit custom grain-mix requests with ingredient and quantity details.
- Register, sign in, manage an account and review order history.
- View order confirmation, track orders and access live tracking.
- Submit and view customer reviews.
- Use the multilingual interface and installable Progressive Web App experience.

### Store and admin operations

- Dashboard with daily activity, overall statistics, alerts and low-stock indicators.
- Manage incoming orders, today's work, upcoming work, ready orders and completed orders.
- Create manual orders and manage order records.
- Manage products, categories, services, coupons and inventory.
- Handle pickup requests, delivery personnel and driver assignment.
- View live delivery tracking and route-related tools.
- Manage customer records, comments, contact messages and custom-mix requests.
- Review payments, financial analytics, expenses, digital khata and udhaar ledgers.
- Manage active rentals and store settings.
- Print order slips and operational reports.
- Perform end-of-day order rollover workflows.

### Backend and integrations

- PHP API with authentication and role-based access checks.
- MySQL database connectivity with environment-based configuration.
- Online payment workflow with JazzCash and card-payment configuration, including sandbox/production mode settings.
- Mapbox-based mapping and location features.
- Cloudinary configuration for image/media handling.
- Socket.IO events for real-time updates.
- Node.js email service for order confirmations and contact messages.
- Progressive Web App support through Vite PWA tooling.
- Automated tests for selected frontend utilities, checkout calculations and store behavior.

> Some capabilities depend on database setup, environment variables, third-party credentials, and the services enabled in the deployment.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, JavaScript (ES modules) |
| Build tooling | Vite 6 |
| Styling and UI | Tailwind CSS, Radix UI, custom components |
| Routing | React Router 7 |
| State management | React Context, Zustand |
| Animation and charts | Framer Motion, Recharts |
| Internationalization | i18next, react-i18next |
| Maps | Mapbox GL |
| PWA | vite-plugin-pwa, Workbox |
| Backend API | PHP |
| Database | MySQL (mysqli) |
| Real-time and email service | Node.js, Express, Socket.IO, Nodemailer |

## Repository Structure

```text
Atta-Chakki/
├── Atta Chakki Frontend/
│   ├── public/                 # Static assets, logos, icons and PWA files
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/         # Shared UI components
│   │   │   └── features/       # Customer, admin and checkout features
│   │   ├── hooks/              # Reusable React hooks
│   │   ├── layouts/            # Customer and admin layouts
│   │   ├── pages/              # Customer, auth, delivery and admin pages
│   │   ├── store/              # Cart and authentication state
│   │   ├── utils/              # Frontend helpers
│   │   ├── App.jsx             # Routes and application shell
│   │   └── config.js           # API, socket and third-party config
│   ├── package.json
│   └── vite.config.js
│
├── Atta_Chakki_API/
│   ├── config/                 # Database, CORS and payment configuration
│   ├── controllers/            # API endpoint handlers
│   ├── core/                   # Backend autoloading and core utilities
│   ├── migrations/             # Database migrations
│   ├── models/                 # Data models
│   ├── payments/               # Payment-related code
│   ├── repositories/            # Data access layer
│   ├── services/               # Backend services
│   ├── tests/                  # Backend tests
│   ├── utils/                  # Authentication and shared utilities
│   └── index.php               # API router
│
├── socket-server/
│   ├── server.js               # Socket.IO and email service
│   └── package.json
│
└── readme.md
```

## Getting Started

### Prerequisites

Install the following tools before setting up the project:

- Node.js and npm.
- PHP with the MySQLi extension enabled.
- MySQL server.
- A web server or local PHP environment configured to serve the API.
- Credentials for any optional third-party services you want to enable, such as Mapbox, Google OAuth, Cloudinary, payment gateways or email SMTP.

### 1. Clone the repository

The repository's default branch is `enhancement/code-quality-loc-optmization`.

```bash
git clone https://github.com/AbdulSamiwork/Atta-Chakki.git
cd Atta-Chakki
```

### 2. Configure the database and API

1. Create a MySQL database for the application (the local configuration defaults to `atta_chakki`).
2. Create the API environment file at `Atta_Chakki_API/.env`.
3. Configure the database values used by `Atta_Chakki_API/config/connect.php`.
4. Configure payment and optional integration settings in the environment file. Refer to the corresponding files in `Atta_Chakki_API/config/` for the expected variable names.
5. Configure your local web server to serve `Atta_Chakki_API/` and make the API entry point accessible to the frontend.
6. Apply the database schema/migrations supplied in `Atta_Chakki_API/migrations/` according to the project's migration setup.

Do not commit the real `.env` file or production credentials.

### 3. Install and run the frontend

```bash
cd "Atta Chakki Frontend"
npm install
npm run dev
```

Vite's development server is configured to use port `5173`.

Available frontend scripts:

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run lint     # Run ESLint
npm run test     # Run the Vitest test suite
```

The frontend resolves its API and socket endpoints in `src/config.js`. You can override the defaults with the supported Vite environment variables, including `VITE_API_URL` and `VITE_SOCKET_URL`. Configure these for your own local or production environment before testing the complete application.

### 4. Start the socket and email service

The Node.js service runs separately from the PHP API and frontend.

```bash
cd socket-server
npm install
npm start
```

The service listens on port `3001` by default. Configure SMTP settings in the service environment for email delivery. Keep the service running when real-time notifications or email functionality is required.

## Environment and Integrations

| Configuration | Purpose |
|---|---|
| API `.env` | Local/production database and backend environment settings |
| `VITE_API_URL` | Frontend PHP API base URL override |
| `VITE_SOCKET_URL` | Frontend Socket.IO service URL override |
| Mapbox / Google Maps | Map display, address and location-related features |
| Google OAuth | Google sign-in configuration |
| Cloudinary | Image and media handling |
| JazzCash / card payment settings | Online payment processing and sandbox/production mode |
| SMTP settings | Email delivery through the Node.js service |

Use environment variables or your hosting provider's secret manager for credentials. Never publish database passwords, payment secrets, OAuth client secrets, SMTP passwords, private API tokens or customer data.

## Testing and Quality Checks

Run the frontend checks from the frontend directory:

```bash
npm run lint
npm run test
npm run build
```

The repository includes selected Vitest tests for checkout calculations, formatters and checkout-store behavior. Test the complete order, payment, pickup, delivery, tracking and admin workflows in a configured environment before releasing changes.

## Development Notes

- Keep customer-facing and admin UI code organized under `Atta Chakki Frontend/src/`.
- Keep API endpoint logic in the relevant controller folders under `Atta_Chakki_API/controllers/`.
- Use the existing database and repository/service layers when extending backend functionality.
- Keep frontend API and socket configuration centralized in `Atta Chakki Frontend/src/config.js`.
- Treat the socket server as a separate deployable service.
- Verify payment gateway settings are in sandbox mode during development.

## Security Notes

- Keep all real credentials and environment files out of Git.
- Protect admin and delivery endpoints with the existing authentication and authorization checks.
- Use HTTPS for production storefront, API and socket connections.
- Restrict CORS origins to the domains that actually need access.
- Protect customer details, order records, delivery locations and payment-related data.
- Do not expose database dumps, logs, backups or production data in public commits.

## Contributing

1. Create a feature branch from the project's default branch.
2. Keep changes focused and follow the existing application structure.
3. Run linting, tests and a production build for frontend changes.
4. Test related API and database workflows where backend behavior changes.
5. Submit a pull request with a clear summary and verification notes.

## License

No license file was identified at the repository root when this README was prepared. Unless a license is added, the project remains subject to its copyright holder's rights.

---

<p align="center">
  <strong>Suchi Chakki</strong><br />
  Freshly ground goodness, delivered with care.
</p>
