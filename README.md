# R-Buffer — Frontend

### A Smarter Way to Manage Products, Orders, and Digital Payments

R-Buffer is a web-based platform designed to bring customers and administrators together in one organized environment.

The frontend is the part of R-Buffer that users interact with. It provides a clean and responsive interface for exploring the platform, managing accounts, viewing products, handling orders, and keeping track of financial activities.

More than just a user interface, R-Buffer aims to make everyday platform operations easier, clearer, and more accessible.

---

## About the Project

R-Buffer is built around two main experiences:

- **Customer Experience:** A personal environment where approved customers can access products, manage orders, view wallets, submit payment requests, and follow their account activities.
- **Administration Experience:** A management environment where administrators can manage customers, products, categories, orders, payment requests, platform content, and settings.

The frontend communicates with a separate Spring Boot backend through REST APIs, allowing the application to work with real platform data rather than relying only on static interface content.

## What Can You Do with R-Buffer?

### For Customers

- Create an account and submit registration information.
- Follow account approval status.
- Access the customer dashboard after approval.
- Browse available products and categories.
- View product information and prices.
- Manage orders and follow their progress.
- View wallet balances and transaction history.
- Submit payment requests.
- Receive platform notifications.
- Manage personal account information.

### For Administrators

- Manage customer accounts and approval requests.
- Review customer identity-verification information.
- Create, update, and manage products.
- Organize products through categories.
- Review and manage customer orders.
- Process payment requests.
- Manage customer wallet-related operations.
- Publish announcements and manage website content.
- Configure platform settings.
- Monitor important platform activities.

## Languages and Accessibility

R-Buffer is designed to support users with different language preferences.

The interface supports:

- English
- Dari
- Pashto

Right-to-left (RTL) layout support is included for languages that require it, helping provide a more natural experience for Dari and Pashto users.

## Design and User Experience

The frontend focuses on making the platform practical and comfortable to use.

Some of its interface considerations include:

- Responsive layouts for different screen sizes.
- Organized dashboards for customers and administrators.
- Clear navigation between platform sections.
- Light and dark theme support.
- Reusable interface components.
- Consistent presentation of products, orders, and financial information.
- User-friendly forms and feedback messages.

## Technology Stack

The frontend is built with modern web technologies:

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type-safe application development |
| Vite | Development server and build tooling |
| Tailwind CSS | Styling and responsive layouts |
| REST API | Communication with the backend |

## Backend Integration

R-Buffer's frontend is designed to communicate with the separate R-Buffer backend through HTTP requests and REST API endpoints.

The backend is responsible for authentication, authorization, business logic, data processing, and database operations, while the frontend presents the information and provides the interface through which users interact with those services.

The frontend and backend are maintained as separate projects.

## Getting Started

To run the frontend locally, make sure you have Node.js and npm installed.

### 1. Clone the repository

```bash
git clone https://github.com/Mahdi2026-EN/r-buffer-frontend.git
```

### 2. Enter the project directory

```bash
cd r-buffer-frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Create a production build

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

## Project Structure

The project is organized to separate application pages, reusable components, services, and supporting resources.

```text
src/
├── components/    # Reusable interface components
├── pages/         # Application pages
├── services/      # API and application services
├── assets/        # Images and other static resources
└── ...
```

*The exact structure may evolve as the project develops.*

## Deployment

The frontend is intended for web deployment, with Vercel as the planned hosting platform.

For a production deployment, the frontend must be configured to communicate with the correct production backend API.

## Project Vision

R-Buffer is an evolving project. Its goal is to provide a reliable, accessible, and well-organized platform where customers can manage their activities and administrators can operate the system efficiently.

The frontend is an important part of that experience: turning the platform's functionality into an interface that feels simple, understandable, and practical.

