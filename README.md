This document provides a high level overview of the TradeGuyz platform, its intended users, how it operates, and the systems required to support it.

---

# What is TradeGuyz?

TradeGuyz is a dropshipping storefront that allows customers in Guyana to browse and purchase products sourced from Amazon. The platform handles product discovery, order management, and logistics coordination on behalf of the customer. Products are shipped directly from the supplier, with TradeGuyz acting as the intermediary responsible for pricing, communication, and fulfillment tracking.

The storefront is designed to resemble a familiar e-commerce experience similar to Amazon, with the key difference being longer delivery times due to the nature of international dropshipping.

---

# User Requirements

## Customer

- Paste a product link and receive real time or cached product information including title, images, price, and availability
- Browse a list of in stock items
- View AI-powered product recommendations based on personal purchase history, refreshed once every 24 hours per visit (Per visit 24 time based)
- Add items to cart and proceed to checkout
- Select a shipping weight bracket at checkout to determine the shipping cost
- Make payment via MMG or Visa
- Purchase as a guest without requiring an account
- View order status for pending and active shipments
- View full purchase history

## Admin

- Receive and review incoming orders after a customer completes checkout
- Update order details where necessary including price, shipping cost, and delivery service before accepting
- Accept or reject an order
- Upon acceptance, an automated email is sent to the customer confirming the order has been received, along with a message stating that a final invoice will follow once available
- Update order status as it progresses through fulfillment
- When the order status is changed to ready for delivery, an automated invoice is sent to the customer
- When the customer pays and the status is updated to delivered, the invoice is marked as paid
- If an order is cancelled, the transaction is recorded as a loss or business expense

---

# Systems Needed

## Product API

Canopy API is used to retrieve real time Amazon product data including title, description, images, pricing, availability, and category information. Product data is cached in a local database and refreshed on a schedule to reduce API costs. Customers can trigger a manual price refresh and admins can modify both pricing and product details directly.

## AI Recommendation Engine

A recommendation system that analyses a customer's purchase history and the categories of products they frequently buy. The AI assesses this data and generates a relevant search term which is passed to the Canopy API search endpoint. Results are limited to 10 recommended products per request.

## Weight and Shipping Estimation

Shipping costs are determined using a customer-selected weight bracket at checkout. The available brackets are:

- Under 0.5 kg
- 0.5 kg to 2 kg
- 2 kg to 5 kg
- 5 kg to 10 kg
- Over 10 kg

Each bracket maps to a flat shipping rate calculated using the highest carrier rate for that weight range to ensure the business does not incur a loss. If a customer selects an incorrect bracket, they are responsible for any difference. Shipping is displayed as an estimate at checkout and confirmed by admin before the final invoice is issued.

## Order Management System

An internal system that manages the full order lifecycle from checkout through to delivery. It handles order review, admin approval, status updates, automated customer notifications, and invoice generation. Cancelled orders are logged as losses or expenses.

## Payment Processing

The platform accepts payments via MMG and Visa. For Visa card payments, GBTI Merchant Services and Bursary are the primary options being evaluated given the constraints of operating in Guyana. Cash on delivery is also supported, in which case the customer is returned to the main page after checkout and billed upon delivery confirmation.

## Automated Email and Invoicing

Triggered communications sent to customers at key stages of the order lifecycle. This includes an order received confirmation, a final invoice when the order is ready for delivery, a paid confirmation once payment is completed, and a cancellation notice if the order is cancelled.

## Product Database and Caching Layer

A local database that stores product data retrieved from Canopy API. Prices and availability are refreshed every 6 to 24 hours. Product details such as title, images, and descriptions are refreshed weekly. This reduces API call volume and keeps the storefront fast for customers.

## Invoicing and Document Management

Invoices are generated from a custom PDF template populated with order details and rendered server side. Each PDF is uploaded to Cloudinary and linked to its order record by order ID. Receipts and supporting documents are submitted via an image upload flow that publishes directly to Cloudinary and associates each file with the relevant order. A dedicated page covers this system in detail.

## AI Provider

OpenRouter is used as the AI provider for all AI-powered features within the platform. It provides access to multiple models through a single API key on a pay per token basis, keeping costs low in the early stages. Lightweight models are used for tasks such as recommendation term generation and product data extraction, with more capable models available if needed. A dedicated page covers this in detail.