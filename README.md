# GrocerMind AI

GrocerMind AI is an AI-powered grocery planning assistant for Sri Lankan households.

The system helps users create a cost-aware meal plan, generate a shopping list, compare grocery prices using a curated dummy price dataset, and estimate total savings.

## MVP Goal

Build one working demo flow:

```text
User Input
↓
Price-Aware Meal Planning
↓
Shopping List Generation
↓
Dummy Grocery Price Lookup
↓
Price Optimization
↓
Savings Summary
```

## Core MVP Features

1. Generate a meal plan based on family size, budget, diet preference, and pantry items.
2. Convert the meal plan into a shopping list.
3. Compare grocery prices from dummy Sri Lankan vendor data.
4. Show estimated total cost and savings.

## Not Included in MVP

* Real-time web scraping
* Login system
* Database
* Route optimization
* Receipt OCR
* Pantry expiry tracking
* Payment or ordering system

## Architecture

GrocerMind AI uses a supervisor-based agentic pipeline.

The backend acts as the Supervisor Agent. It retrieves dummy grocery price data first, then uses that data to support price-aware meal planning, shopping list generation, price optimization, and savings calculation.

## Tech Direction

* Frontend: Web interface
* Backend: API / Supervisor Agent
* AI: Meal planning and shopping list generation
* Data: Dummy grocery price dataset
* Documentation: MVP scope, architecture, API contract, demo flow

## Final Demo Output

The user should see:

* Weekly meal plan
* Shopping list
* Recommended cheapest vendors
* Estimated grocery total
* Estimated savings
