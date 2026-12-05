# Shop Here — Full-Stack E-Commerce Application

Shop Here is a full-stack online shopping application with a React frontend and an Express backend. The project brings product discovery and shopping workflows together with account, cart, wishlist, order, and seller-management capabilities.

## Project Features

- **Authentication:** User registration and login with password hashing and JWT-based authentication.
- **Product catalogue:** Browse products and organize them by category.
- **Product reviews:** Read and submit product reviews.
- **Cart and wishlist:** Manage products saved for purchase or later.
- **Orders and payments:** Support order and payment workflows.
- **Seller dashboard:** Provide seller-facing product and order management.
- **Image uploads:** Handle product image uploads through Multer.
- **REST API:** Separate frontend and backend responsibilities through API endpoints.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, React Router, Zustand |
| Styling | Tailwind CSS |
| Backend | Node.js, Express |
| Database | MySQL |
| Authentication | bcrypt, JSON Web Tokens |
| Uploads | Multer |
| Tooling | Vite, ESLint |

## Repository Structure

```text
shop-here/
├── shop-here-frontend/   # React application
└── shop-here-backend/    # Express REST API
```

## Run Locally

### Prerequisites

- Node.js and npm
- MySQL server
- A database configured for the backend

### 1. Clone the repository

```bash
git clone https://github.com/ravikr08/shop-here.git
cd shop-here
```

### 2. Configure the backend

```bash
cd shop-here-backend
npm install
```

Create a local `.env` file using the environment variable names expected by the backend configuration. Add your database connection details and authentication secret. Do not commit `.env` or production credentials.

Start the backend using its application entry point:

```bash
node index.js
```

### 3. Start the frontend

Open a second terminal:

```bash
cd shop-here/shop-here-frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

## Frontend Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Notes

- The frontend and backend are maintained in separate directories.
- Configure the frontend API base URL to point to your local backend before testing integrated workflows.
- Database schema and environment configuration must be set up locally; no production credentials are included in this README.

## Repository

[View the source code](https://github.com/ravikr08/shop-here)
