**Version 2.0 · May 2026 · Owner: Nickelcy Francois · Status: Active**

| Field | Detail |
| --- | --- |
| Project | TradeGuyz — Logistics and E-commerce Platform |
| Owner | Nickelcy Francois |
| Version | 2.0 |
| Date | May 2026 |
| Status | Active |
| Audience | Developer, Stakeholders |

---

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification defines the functional and non-functional requirements for the TradeGuyz platform. TradeGuyz is a dropshipping storefront that allows customers in Guyana to browse and purchase products sourced from Amazon. The platform handles product discovery, order management, logistics coordination, invoicing, and document management on behalf of the customer.

## 1.2 Scope

TradeGuyz consists of the following major components:

- Customer storefront — product browsing, AI recommendations, ordering, order tracking, and account management
- Admin dashboard — order management, product management, invoice generation, and document uploads
- Product data layer — Canopy API integration with local caching
- AI recommendation engine — purchase history analysis via OpenRouter
- Authentication system — Supabase Auth with Google login and email OTP magic link
- Invoicing and document management — PDFShift rendering, Cloudinary storage
- Payment processing — MMG and Visa via GBTI Merchant Services or Bursary

## 1.3 Definitions and Acronyms

| Term | Definition |
| --- | --- |
| SRS | Software Requirements Specification |
| ASIN | Amazon Standard Identification Number — unique product identifier used by Canopy API |
| OTP | One-Time Password — used for email magic link authentication |
| RLS | Row Level Security — Supabase database access control enforced at the database level |
| Weight Bracket | A customer-selected weight range used to determine the shipping cost estimate at checkout |
| Guest | A user who places an order without creating a full account |
| Admin | The TradeGuyz operator who reviews orders, manages products, and handles fulfillment |

---

# 2. Overall System Description

## 2.1 System Context

TradeGuyz operates as a dropshipping intermediary between Amazon and customers in Guyana. The platform does not hold physical stock. Products are sourced from Amazon on behalf of the customer, shipped internationally to Guyana, and delivered to the customer. TradeGuyz handles pricing, communication, order management, and logistics coordination.

## 2.2 User Classes

- **Customer** — browses products, places orders, tracks deliveries. May be logged in or a guest.
- **Registered customer** — full account with order history, purchase-based AI recommendations, and manual price refresh.
- **Guest** — completes a single order without an account. May create an account post-order to claim order history.
- **Admin** — manages all orders, products, pricing, invoices, and document uploads.

## 2.3 Operating Environment

- **Frontend:** React with TypeScript, Tailwind CSS, Axios, React Icons. Hosted on Netlify. Mobile responsive.
- **Admin panel:** React Admin. Separate interface from the customer storefront.
- **Backend:** Node.js with TypeScript and Express. Hosted on Render. Acts as the sole gateway between the frontend and all external services.
- **Database:** PostgreSQL managed on Supabase with Row Level Security.
- **Authentication:** Supabase Auth — Google login and email OTP magic link.
- **Product data:** Canopy API with local database caching.
- **AI:** OpenRouter — lightweight models for recommendation and data extraction tasks.
- **Email:** Resend — transactional emails at order lifecycle events.
- **File storage:** Cloudinary — invoices, receipts, and package photos.
- **PDF generation:** PDFShift — server side HTML to PDF rendering.
- **Payments:** MMG and Visa via GBTI Merchant Services or Bursary.

## 2.4 Assumptions and Constraints

- Amazon PA API is not used due to its high barrier to entry. Canopy API is used instead.
- Stripe does not support Guyanese merchant accounts without a US business entity. MMG and GBTI are used instead.
- The cart is managed on the frontend using React state. There is no cart table in the database. Cart contents are converted to an order record at checkout.
- Guest order history is linked by email and is claimable when the customer creates an account.
- Recommendations are available to logged in users only and are refreshed once every 24 hours per visit using a localStorage timestamp trigger.
- All API keys and credentials are stored as environment variables and are never exposed to the frontend.

---

# 3. Authentication Requirements

## 3.1 Login Methods

### Google Login

Customers may sign in using their Google account via Supabase Auth. On successful authentication, Supabase creates the user session and a database trigger creates the corresponding user profile record.

### Email OTP Magic Link

Customers may sign in by entering their email address. Supabase Auth sends a one-time magic link. On successful verification, Supabase creates the session and the user profile record.

### Guest Checkout

Customers may place a single order without creating an account by providing their name and email. A guest identifier is stored in the browser. After order confirmation, the customer is prompted to create a full account with automatic order history transfer.

## 3.2 Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| AUTH-01 | Support Google login via Supabase Auth | High |
| AUTH-02 | Support email OTP magic link via Supabase Auth | High |
| AUTH-03 | Allow guest checkout with name and email only | High |
| AUTH-04 | Guest orders must be linked to the customer email for future account claiming | High |
| AUTH-05 | Prompt guests to create an account post-order with automatic order history transfer | Medium |
| AUTH-06 | Admin dashboard must require an authenticated admin account | High |
| AUTH-07 | All protected backend routes must validate the Supabase Auth JWT token | High |

---

# 4. Product Catalog Requirements

## 4.1 Product Data Source

All product data is sourced from Amazon via the Canopy API. Data is cached locally in the Supabase database and refreshed on a schedule. The Canopy API is called directly only when a cache refresh is triggered.

## 4.2 Caching Strategy

- Prices and availability are refreshed every 6 to 24 hours
- Product details including title, images, and description are refreshed weekly
- Customers can manually trigger a price refresh on any product
- Admins can modify both pricing and product details directly without waiting for a scheduled refresh

## 4.3 Weight and Shipping

Products do not always include structured weight data from the Canopy API. The system attempts to extract weight from product feature bullets. If unavailable, the customer selects a weight bracket at checkout. Available brackets:

- Under 0.5 kg
- 0.5 kg to 2 kg
- 2 kg to 5 kg
- 5 kg to 10 kg
- Over 10 kg

Each bracket maps to a flat shipping rate calculated using the highest carrier rate for that weight range.

## 4.4 Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| PROD-01 | Customer can paste an Amazon URL or ASIN to fetch and view a product | High |
| PROD-02 | Product data must be cached locally and served from the database on subsequent requests | High |
| PROD-03 | Prices and availability must be refreshed every 6 to 24 hours | High |
| PROD-04 | Product details must be refreshed weekly | Medium |
| PROD-05 | Customer can trigger a manual price refresh on any product | Medium |
| PROD-06 | Admin can modify product pricing and details directly | High |
| PROD-07 | System must attempt to extract weight from Canopy API feature bullets before prompting customer bracket selection | Medium |
| PROD-08 | Customer must select a weight bracket at checkout when weight data is unavailable | High |
| PROD-09 | Products must display title, images, price, availability, rating, and feature description | High |

---

# 5. Order Management Requirements

## 5.1 Order Lifecycle

| Status | Meaning |
| --- | --- |
| Pending | Order placed, awaiting admin review |
| Accepted | Admin has reviewed and accepted the order |
| Ready for Delivery | Order is prepared and a final invoice has been sent to the customer |
| Delivered | Customer has received the order and the invoice is marked as paid |
| Cancelled | Order was cancelled and recorded as a loss or expense |

## 5.2 Admin Order Flow

When a customer completes checkout:

- Admin receives the order for review
- Admin can update price, shipping cost, and delivery service before accepting
- On acceptance, an automated email is sent to the customer confirming the order has been received
- Admin updates the order status as it progresses through fulfillment
- When status is changed to ready for delivery, a final invoice is automatically generated and emailed to the customer
- When the customer pays and the status is updated to delivered, the invoice is marked as paid
- If cancelled, the order is recorded as a loss or business expense

## 5.3 Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| ORD-01 | Customer can add products to cart and proceed to checkout | High |
| ORD-02 | Customer must select a payment method at checkout: MMG, Visa, or cash on delivery | High |
| ORD-03 | Orders must transition through defined status stages | High |
| ORD-04 | Admin must be able to review, edit, accept, or reject incoming orders | High |
| ORD-05 | Automated email must be sent to the customer when the order is accepted | High |
| ORD-06 | Final invoice must be generated and emailed when status changes to ready for delivery | High |
| ORD-07 | Invoice must be marked as paid when status changes to delivered | High |
| ORD-08 | Cancelled orders must be logged as a loss or expense | High |
| ORD-09 | Registered customers can view their full order history and individual order detail pages | High |
| ORD-10 | Guest customers can look up their order using their email and order ID | Medium |

---

# 6. AI Recommendation Engine

## 6.1 Overview

The recommendation engine surfaces personalised product suggestions for logged in customers. It analyses the customer's purchase history and product categories, generates a relevant search term via OpenRouter, and passes that term to the Canopy API search endpoint to retrieve up to 10 matching products.

## 6.2 Recommendation Refresh Logic

Recommendations are triggered client side. When a logged in customer visits the platform, the frontend checks localStorage for the timestamp of the last recommendation refresh. If more than 24 hours have passed, the frontend calls the backend which runs the OpenRouter logic and returns fresh results. The updated timestamp is saved back to localStorage. Recommendations are not shown to guest users.

## 6.3 Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| REC-01 | Recommendations must be based on the customer purchase history and product categories | High |
| REC-02 | OpenRouter must generate a relevant search term based on purchase history analysis | High |
| REC-03 | Search term must be passed to the Canopy API search endpoint with results limited to 10 | High |
| REC-04 | Recommendations must be refreshed once every 24 hours per customer visit using a localStorage timestamp | High |
| REC-05 | Recommendations must not be shown to guest users | High |
| REC-06 | A lightweight model such as Gemini Flash or Claude Haiku must be used to minimise cost | Medium |

---

# 7. Invoicing and Document Management

## 7.1 Invoice Generation

Invoices are generated from a custom HTML template populated with order data. PDFShift renders the template to a PDF server side. The PDF is uploaded to Cloudinary and the resulting URL is saved against the order record in the database.

## 7.2 Document Storage

All order documents are stored in Cloudinary organised by order ID:

- tradeguyz/invoices/{order_id}/invoice.pdf
- tradeguyz/receipts/{order_id}/{order_id}*{label}*{number}.jpg
- tradeguyz/packages/{order_id}/{order_id}*{label}*{number}.jpg

## 7.3 File Naming

File names are generated automatically based on a label the admin selects at upload. Available labels: Packed, Dispatched, In Transit, Received, Damaged, Receipt, Other. The Other label allows a short custom text input. A number suffix increments automatically to prevent overwriting.

## 7.4 Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| INV-01 | Final invoice must be generated automatically when the order status changes to ready for delivery | High |
| INV-02 | Invoice must be rendered as a PDF via PDFShift from a custom HTML template | High |
| INV-03 | Generated PDF must be uploaded to Cloudinary and the URL saved against the order record | High |
| INV-04 | Invoice must be emailed to the customer automatically via Resend | High |
| INV-05 | Admin can upload receipts and package photos via a label-based upload portal | High |
| INV-06 | All uploaded files must be stored in Cloudinary and linked to the order ID in the database | High |
| INV-07 | Customer can view and download their invoice from the order detail page | High |
| INV-08 | Package photos must be viewable from the order detail page | Medium |

---

# 8. Non-Functional Requirements

## 8.1 Performance

- Storefront page load time must be under 3 seconds on a standard mobile connection
- Product search results must return within 1 second for catalogs up to 10,000 cached products
- Canopy API must not be called on every page load — all product data must be served from the local cache

## 8.2 Security

- All backend API endpoints must require authentication except public product browsing and guest checkout initiation
- Admin routes must be protected by role-based access control enforced on the backend
- All API keys and credentials must be stored as environment variables and validated at server startup using Zod
- All data in transit must be encrypted via HTTPS
- Supabase Row Level Security must enforce data isolation at the database level

## 8.3 Availability

- The platform must target 99.5% uptime during business hours
- Backend retry logic must handle transient failures from Canopy API and other external services

## 8.4 Usability

- The storefront must be fully responsive and optimised for mobile browsers
- The checkout flow must complete in no more than 3 steps for a logged in customer
- The admin order flow must be completable from a single order detail page

---

# 9. Database Schema

All tables use UUID primary keys. Timestamps are stored in UTC.

## 9.1 Core Tables

| Table | Purpose |
| --- | --- |
| users | All user accounts including registered customers and guests |
| products | Cached product data retrieved from Canopy API |
| product_images | Product image URLs with sort order |
| orders | All customer orders |
| order_items | Line items within each order |
| order_documents | Cloudinary URLs for invoices, receipts, and package photos linked to order ID |
| purchase_history | Completed order references per registered user used by the recommendation engine |

## 9.2 Key Field Notes

| Field | Values and Notes |
| --- | --- |
| users.auth_provider | google, magic_link, guest |
| users.role | admin, customer — enforced by backend on every protected route |
| products.asin | Amazon ASIN used as the Canopy API lookup key |
| products.cached_at | Timestamp of the last data refresh from Canopy API |
| products.weight_kg | Nullable — extracted from feature bullets where available |
| orders.status | pending, accepted, ready_for_delivery, delivered, cancelled |
| orders.weight_bracket | Customer-selected bracket used to calculate the shipping estimate |
| orders.shipping_cost | Admin-confirmed shipping cost set before the order is accepted |
| orders.payment_method | mmg, visa, cash_on_delivery |
| order_documents.label | Packed, Dispatched, In Transit, Received, Damaged, Receipt, Other |
| order_documents.cloudinary_url | Public URL of the document stored in Cloudinary |

---

# 10. Third-Party Integrations

| Integration | Purpose |
| --- | --- |
| Canopy API | Real-time Amazon product data including title, price, images, availability, and feature bullets |
| OpenRouter | AI provider for recommendation term generation and feature bullet extraction |
| Supabase Auth | Google login and email OTP magic link authentication |
| Resend | Transactional email — order confirmations, invoices, and cancellation notices |
| Cloudinary | File storage for invoices, receipts, and package photos |
| PDFShift | Server side HTML to PDF rendering for invoice generation |
| MMG | Primary payment gateway |
| GBTI Merchant Services or Bursary | Visa card payment processing for Guyanese merchant accounts |

---

# 11. Technology Stack

For the full technology stack see the Tech Stack page in the Documentation database.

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
| Authentication | Supabase Auth — Google Login and Email OTP Magic Link |
| AI Provider | OpenRouter |
| Product Data | Canopy API |
| Email | Resend |
| File Storage | Cloudinary |
| PDF Generation | PDFShift |
| Payments | MMG and GBTI Merchant Services or Bursary |
| Rate Limiting | Express Rate Limit |