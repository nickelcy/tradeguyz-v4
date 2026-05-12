This page documents the APIs considered for retrieving product data for the TradeGuyz storefront, and the rationale behind the chosen solution.

---

# APIs Considered

- [Canopy API](http://Canopyapi.co)
    - https://rest.canopyapi.co/
- [Amazon Product Search API via RapidAPI](https://rapidapi.com/remote-skills-remote-skills-default/api/amazon-product-search-api1)

---

# Why We Are Using Canopy API

## The Problem with Amazon's PA-API

Amazon's official Product Advertising API (PA-API) has a significant barrier to entry. It requires an active Amazon Associates account with a proven sales history before access is granted. This makes it impractical for a storefront that is still in its early stages.

## Why Canopy API

Canopy API provides real-time Amazon product data including pricing, descriptions, images, reviews, and sales estimates, without the restrictions of PA-API. It was chosen for the following reasons:

- **Low barrier to entry:** No sales history or affiliate approval required. Signup is straightforward and access is immediate
- **Free tier available:** The free plan includes 100 requests per month, which is sufficient for development and early testing
- **Flexible pricing:** Beyond the free tier, pricing is pay-as-you-go at a low per-request rate, meaning costs scale with actual usage rather than requiring a large upfront commitment
- **Real-time data:** Product prices and availability on Amazon change frequently. Canopy API returns live data, which is critical for keeping the storefront accurate
- **Reliable and well-documented:** Canopy API is used by established companies and has clear documentation, making integration straightforward

## Role of the RapidAPI Alternative

The Amazon Product Search API on RapidAPI will be kept as a secondary fallback option in case Canopy API experiences downtime. It will not be used as the primary source due to less consistent reliability.

---

# Caching Strategy

To manage API costs, product data retrieved from Canopy API will be stored in a local database and refreshed on a schedule rather than fetching live on every customer request.

## Scheduled Refresh

- **Prices and availability:** Refreshed every 6 to 24 hours
- **Product details (title, images, description):** Refreshed weekly
- **On-demand fetching:** Only triggered if cached data exceeds the refresh threshold

## Customer Controls

Customers will have the ability to manually trigger a price refresh on any product. This will fetch the latest price from Canopy API in real time and update the displayed price to match what is currently listed on Amazon.

## Admin Controls

Admins will have broader control over the cached data. They can modify both pricing and product details directly when needed, without waiting for the scheduled refresh. This allows the team to make corrections or adjustments quickly.

This ensures the storefront remains fast and cost-efficient while keeping product information accurate and giving both customers and admins the flexibility to act when needed.

---

# Endpoints

The following Canopy API endpoints are used within the TradeGuyz platform and the purpose each one serves.

## Product Information

This endpoint retrieves detailed data for a specific product including its title, description, images, pricing, and availability.

**Used for:** Powering the storefront search interface. When a customer searches for a product, this endpoint is called to fetch and display the relevant product details.

### Endpoint

GET https://rest.canopyapi.co/api/amazon/product

### Parameters

| Name | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| asin | string | query | No | The ASIN for a product (e.g. B01HY0JA3G) |
| url | string | query | No | The Amazon URL for a product |
| gtin | string | query | No | The GTIN (ISBN, UPC or EAN code) for a product |
| domain | string | query | No | The Amazon domain to fetch from. Defaults to US. Available values: US, UK, CA, DE, FR, IT, ES, AU, IN, MX, BR, JP, PL |
| API-KEY | string | header | Yes | API key for authentication |

### Response

200 Success

Returns a JSON object containing full Amazon product information including title, brand, pricing, images, availability, ratings, feature bullets, categories, coupon, and seller details.

400 Input Validation Error

Returned when the request parameters fail validation. Response includes an error code and message indicating which field failed.

401 Unauthorized

Returned when the API key is missing or invalid.

402 Payment Required

Returned when the account has exceeded its request limit or requires an active paid plan.

500 Internal Server Error

Returned when the request fails on Canopy's end. Retry logic should be implemented to handle occasional 500 responses gracefully.

## Search

This endpoint performs a keyword-based product search and returns a list of matching results.

**Used for:** Powering the AI recommendation engine. The recommendation system works as follows:

- The AI reviews the customer's purchase history and identifies the categories of products they frequently buy
- Based on this, the AI assesses and generates a relevant search term
- That search term is passed to this endpoint to retrieve matching products
- Results are limited to 10 items per recommendation request

This approach allows the platform to surface personalized product suggestions without requiring the customer to search manually.

### Endpoint

GET https://rest.canopyapi.co/api/amazon/search

### Parameters

| Name | Type | Location | Required | Description |
| --- | --- | --- | --- | --- |
| searchTerm | string | query | Yes | The search term for fetching search results |
| domain | string | query | No | The Amazon domain to search. Defaults to US. Available values: US, UK, CA, DE, FR, IT, ES, AU, IN, MX, BR, JP, PL |
| categoryId | string | query | No | An optional category ID used to filter search results |
| page | number | query | No | The page number requested for product results |
| limit | number | query | No | Optionally limit the product results, typically between 20 and 40. TradeGuyz sets this to 10 for AI recommendations |
| minPrice | number | query | No | Minimum price filter |
| maxPrice | number | query | No | Maximum price filter |
| conditions | string | query | No | Product conditions to filter by, comma separated. Available values: NEW, USED, RENEWED |
| sort | string | query | No | Sort order for results. Defaults to FEATURED. Available values: FEATURED, MOST_RECENT, PRICE_ASCENDING, PRICE_DESCENDING, AVERAGE_CUSTOMER_REVIEW |
| API-KEY | string | header | Yes | API key for authentication |

### Response

200 Success

Returns a JSON object containing search results including a list of matching products with title, URL, ASIN, price, image, rating, prime status, and pagination details showing current page, total pages, and total results.

400 Input Validation Error

Returned when required parameters are missing or invalid.

401 Unauthorized

Returned when the API key is missing or invalid.

500 Internal Server Error

Returned when the request fails on Canopy's end. Retry logic should be implemented to handle occasional 500 responses gracefully.