This page documents the full technology stack used across the TradeGuyz platform, covering the frontend, backend, database, third party services, and hosting infrastructure.

---

# Frontend

## Framework

React with TypeScript is used for both the customer facing storefront and the admin panel. TypeScript is enforced across the entire frontend codebase to ensure type safety, reduce runtime errors, and improve maintainability as the platform grows.

## Styling

Tailwind CSS is used for all styling. A consistent design token configuration covering brand colors, font sizes, and spacing is defined early to ensure visual consistency across the storefront and admin panel.

## HTTP Client

Axios is used for all API communication between the frontend and the backend. A shared Axios instance is configured with the base URL and Supabase auth token attached automatically via an interceptor, ensuring consistent request handling across the application.

## Icons

React Icons is used for all iconography across the platform.

## Admin Panel

React Admin is used to build the admin interface. It provides built in components for data tables, filters, forms, and detail views, reducing the amount of custom UI that needs to be built for order management, product management, and invoice tracking. Custom pages and components are used alongside React Admin where the standard conventions do not fit the required workflow.

## Hosting

The frontend is hosted on Netlify. Deployments are triggered automatically from the GitHub repository.

---

# Backend

## Framework

Node.js with TypeScript and Express is used for the custom backend. The backend acts as the sole gateway between the frontend and all external services and the database. No external API keys or service credentials are ever exposed to the frontend.

## Responsibilities

The backend handles all business logic including:

- Fetching and caching product data from Canopy API
- Running the OpenRouter AI recommendation logic
- Generating and uploading PDF invoices via PDFShift and Cloudinary
- Sending automated emails via Resend at order lifecycle events
- Processing and managing orders
- Handling file uploads to Cloudinary
- Enforcing rate limiting on API-heavy endpoints

## Rate Limiting

Express Rate Limit is applied to endpoints that trigger external API calls, particularly those that interact with Canopy API, to prevent a single user from exhausting the API quota.

## Environment Configuration

All API keys and credentials are stored as environment variables. The server validates all required environment variables at startup using Zod so that missing configuration causes an immediate and clear failure rather than a silent runtime error.

## Hosting

The backend is hosted on Render.

---

# Database

## Provider

Supabase is used as the database provider. It runs on Postgres and provides Row Level Security to enforce access control at the database level, ensuring customers can only access their own data and admins have broader access where permitted.

Supabase also generates TypeScript types directly from the database schema, which are used throughout the backend and frontend for type safe data access.

---

# Authentication

Supabase Auth handles all authentication. Two login methods are supported:

- Google login for customers who prefer a one click sign in experience
- Email OTP magic link for customers who prefer not to use Google or do not have an account

Guest checkout is also supported. Guest orders are linked by email so that if the customer later creates an account, their order history is claimable.

The recommendation engine and localStorage-based suggestion refresh are features available to logged in users only.

---

# AI

## Provider

OpenRouter is used as the AI provider, giving access to multiple models through a single API key on a pay per token basis.

## Models

| Task | Model |
| --- | --- |
| Recommendation term generation | Gemini Flash or Claude Haiku |
| Feature bullet extraction | Gemini Flash or Claude Haiku |
| Future customer facing features | Claude Sonnet or GPT-4o |

## Recommendation Refresh Logic

Recommendations are triggered client side. When a logged in user visits the platform, the frontend checks localStorage for the timestamp of the last recommendation refresh. If more than 24 hours have passed, the frontend calls the backend which runs the OpenRouter logic and returns fresh results. The updated timestamp is saved back to localStorage. If under 24 hours, the cached recommendations are served without making an AI call.

---

# Third Party Services

## Product Data

Canopy API is used to retrieve real time Amazon product data. See the Product API page for full endpoint documentation.

## Email

Resend is used to send all transactional emails including order confirmations, invoices, and cancellation notices.

## File Storage

Cloudinary is used to store all order related documents including invoices, receipts, and package photos. Every uploaded file is linked to its corresponding order record by order ID in the database.

## PDF Generation

PDFShift is used to render HTML invoice templates into PDFs server side. The generated PDF is then uploaded to Cloudinary and the resulting URL is saved against the order record.

## Payments

MMG is the primary payment gateway. For Visa card payments, GBTI Merchant Services and Bursary are the options being evaluated given the constraints of operating in Guyana. Cash on delivery is also supported.

---

# Stack Summary

| Layer | Technology |
| --- | --- |
| Frontend Framework | React with TypeScript |
| Styling | Tailwind CSS |
| HTTP Client | Axios |
| Icons | React Icons |
| Admin UI | React Admin |
| Frontend Hosting | Netlify |
| Backend Framework | Node.js with TypeScript and Express |
| Backend Hosting | Render |
| Database | Supabase (Postgres) |
| Authentication | Supabase Auth, Google Login, Email OTP Magic Link |
| AI Provider | OpenRouter |
| Product Data | Canopy API |
| Email | Resend |
| File Storage | Cloudinary |
| PDF Generation | PDFShift |
| Payments | MMG, GBTI Merchant Services or Bursary |
| Rate Limiting | Express Rate Limit |