This page documents the TradeGuyz brand identity, design language, and the page topology for both the customer facing storefront and the admin panel.

---

# Brand Identity

## Logo

The TradeGuyz logo is a geometric double Z mark with an arrow and a connector line overlaid on top. The Z forms reference the brand name directly. The arrow communicates movement, delivery, and direction. The connector line with circular endpoints reads as a route or circuit, reinforcing the logistics and technology positioning of the brand.

The logo uses a gradient running from magenta on one end to blue on the other, passing through purple at the midpoint. It is bold, tech forward, and modern, differentiating TradeGuyz from traditional logistics brands.

## Logo Usage

- On desktop the full logo is displayed: icon mark alongside the TradeGuyz wordmark
- On mobile and narrow screen widths the icon mark is displayed alone to preserve navbar space

---

# Color Palette

| Name | Hex | Usage |
| --- | --- | --- |
| Background | #F8F9FA | Page and section backgrounds |
| Surface | #FFFFFF | Cards, modals, and elevated surfaces |
| Primary Blue | #2563EB | Gradient end, links, active states |
| Primary Magenta | #D946EF | Gradient start, highlights |
| Gradient | #D946EF to #2563EB | Primary buttons, key headings, active indicators, decorative accents |
| Heading Text | #111827 | All headings and prominent labels |
| Body Text | #4B5563 | Paragraphs, descriptions, secondary labels |
| Border | #E5E7EB | Dividers, card borders, input borders |
| Success | #10B981 | Order confirmed, payment success, in stock indicators |
| Error | #EF4444 | Validation errors, out of stock, cancelled orders |

---

# Typography

**Font Family:** Inter

Inter is a clean, geometric, and highly readable sans serif typeface that complements the modern and tech forward aesthetic of the logo.

| Role | Weight | Usage |
| --- | --- | --- |
| Display | 700 Bold | Hero headings and major section titles |
| Heading | 600 Semibold | Page headings and card titles |
| Subheading | 500 Medium | Section labels and subheadings |
| Body | 400 Regular | Paragraphs and descriptions |
| Caption | 400 Regular | Small labels, timestamps, and metadata |

---

# Design Language

## Theme

Light theme with high contrast accents. The base background is off-white to avoid the harshness of pure white. Cards and surfaces sit on white to create subtle elevation. The brand gradient is used deliberately as the primary accent across the UI.

## Buttons

- **Primary:** Solid gradient fill from magenta to blue, white text, border radius 8px
- **Secondary:** White background with gradient border, gradient text, border radius 8px
- **Destructive:** Solid red fill, white text, border radius 8px

## Navbar

White background with a subtle bottom shadow. Logo on the left with icon and wordmark on desktop, icon only on mobile. Navigation links centered or right aligned. Cart and account icons on the far right.

## Cards

White background, light border, subtle box shadow, border radius 12px. Used for product listings, order summaries, and dashboard widgets.

## Inputs

White background, light grey border that transitions to the primary blue on focus, border radius 8px.

---

# Storefront Topology

## Home

The entry point for all customers. Communicates the value proposition and drives product discovery.

- Hero section with headline, subheading, and primary call to action
- AI powered product recommendations for logged in users
- Featured or trending products
- How it works section covering the three step order process

## Shop

The main product browsing experience.

- Search bar
- Category filters and sort options
- Product grid displaying title, image, price, and availability
- Paste a product link to fetch and add a specific Amazon product

## Product Detail

Full product information page.

- Product image gallery
- Title, brand, rating, and price
- Feature description
- Weight bracket selector for shipping estimation
- Shipping cost estimate based on selected bracket
- Add to cart button

## Cart

- List of items with quantity controls
- Shipping estimate summary
- Proceed to checkout button

## Checkout

- Order summary
- Shipping weight bracket confirmation
- Payment method selection: MMG, Visa, or cash on delivery
- Place order button

## Order Confirmation

- Confirmation message and order ID
- Summary of items and estimated shipping
- Message that a final invoice will be sent once the order is reviewed

## Order History

Available to logged in users only.

- List of all past and active orders
- Status indicator per order
- Link to individual order detail

## Order Detail

- Order status timeline
- Itemised product and shipping summary
- Invoice download when available
- Package photos when available

## Account

- Profile information
- Login method and preferences
- Link to order history

---

# Admin Panel Topology

## Dashboard

- Order volume summary
- Revenue overview
- Recent order activity
- Quick links to pending orders

## Orders

- Full order list with filters by status: pending, accepted, ready for delivery, delivered, cancelled
- Search by order ID or customer

## Order Detail

- Full order information
- Edit price, shipping cost, and delivery service
- Accept or reject the order
- Update order status
- Upload receipts and package photos with label selector
- View all documents linked to the order

## Products

- Cached product list
- Manual price editing
- Manual product detail editing
- Trigger price refresh per product

## Customers

- Customer list
- Order history per customer

## Invoices

- Full invoice list
- Filter by status: unpaid, paid, cancelled
- Link to corresponding order