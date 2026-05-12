This page documents how TradeGuyz uses OpenRouter as its AI provider, which models are used for each task, and how the integration fits into the broader platform architecture.

---

# What is OpenRouter?

OpenRouter is an API gateway that provides access to a wide range of AI models from different providers through a single unified API and API key. Instead of managing separate integrations and subscriptions for each AI provider, OpenRouter allows the platform to route requests to the most appropriate model for each task on a pay per token basis.

---

# Why OpenRouter

- Single API key and integration point for all AI tasks regardless of which model is used
- Pay per token pricing with no flat monthly subscription, keeping costs proportional to actual usage
- Ability to switch or upgrade models without changing the underlying integration
- Access to lightweight and cost-efficient models for simple tasks and more capable models for complex ones
- Low cost in early stages given the limited and scheduled nature of AI calls within the platform

---

# How It Is Used in TradeGuyz

## Recommendation Engine

The primary use of OpenRouter within the platform is powering the AI recommendation engine. The process works as follows:

- The AI receives a summary of the customer's purchase history and the categories of products they frequently buy
- It assesses this data and generates a relevant search term
- That search term is passed to the Canopy API search endpoint to retrieve up to 10 matching products
- Recommendations are refreshed once every 24 hours per customer visit to limit API usage

A lightweight model such as Gemini Flash or Claude Haiku is sufficient for this task as it involves straightforward pattern recognition and short text generation.

## Product Data Extraction

OpenRouter can also be used to parse product feature bullets returned by Canopy API to extract useful attributes such as weight and dimensions. This is used as a fallback when structured weight data is not available, before defaulting to the customer weight bracket selection.

A lightweight model is also appropriate for this task.

---

# Model Selection Strategy

| Task | Complexity | Recommended Model |
| --- | --- | --- |
| Recommendation term generation | Low | Gemini Flash or Claude Haiku |
| Feature bullet extraction | Low | Gemini Flash or Claude Haiku |
| Future customer facing AI features | Higher | Claude Sonnet or GPT-4o |

The goal is to use the cheapest model capable of completing each task reliably. More capable models are reserved for tasks that require deeper reasoning or higher quality output.

---

# Integration Notes

- The OpenRouter API key must be stored as a secure environment variable and must never be hardcoded in the codebase
- The account must be set up under the admin email in line with the platform login policy
- AI calls for recommendations are scheduled and cached, meaning the platform does not make a live AI request on every customer page load
- Token usage should be monitored periodically to ensure costs remain within expectations as order and user volume grows