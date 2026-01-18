🛒 DroidRun Smart Shopper
An Autonomous Android Agent that finds the best deals across Amazon and Flipkart.

This project implements an AI-powered agent capable of navigating real Android applications to shop on your behalf. Using computer vision and LLM reasoning, it searches for products, reads prices from the screen, compares options against a budget, and autonomously adds the best deal to your cart.

🚩 The Problem Statement
Online shopping, while convenient, often involves repetitive manual tasks:

App Switching: Constantly toggling between Amazon, Flipkart, and other apps to compare prices.

Mental Filtering: Manually ignoring "Sponsored" or "Ad" listings to find organic search results.

Data Overload: trying to balance price, star ratings, and delivery times in your head.

Repetition: The search-scroll-compare loop is identical every time you shop.

Humans shouldn't have to act as middleware between two shopping apps.

💡 The Solution
The Smart Shopper is an "Agentic AI" that lives on your computer but operates your Android device.

Autonomous Navigation: It opens apps and types search queries just like a human.

Visual Intelligence: It "sees" the screen to identify product titles, prices, and ratings, intelligently ignoring sponsored ads.

Smart Decision Making: It aggregates data into a local memory, compares items based on a weighted score (Price vs. Rating), and respects your strictly set budget.

Action Oriented: It doesn't just give you a link; it navigates back to the winning app and adds the item to your cart, ready for checkout.

🤖 Automation using DroidRun
This project relies on DroidRun, an agent framework designed for Android automation. Unlike standard web scrapers, DroidRun interacts with the device visually and programmatically.

How DroidRun powers this project:
Vision-Language Planning: The agent uses Vision to take screenshots of the Android device. It uses these images to understand context (e.g., "I am on the search results page," or "The cart is empty").

Reasoning Engine: We configure config.agent.reasoning = True. This allows the agent to break the high-level goal ("Buy headphones under ₹2000") into atomic steps:

Step 1: Open Amazon -> Search -> Scroll -> Log Prices.

Step 2: Open Flipkart -> Search -> Scroll -> Log Prices.

Step 3: Compare data -> Decide winner.

Step 4: Execute purchase (Add to Cart).

Custom Tool Use: The agent is equipped with specific Python tools (defined in app/tools.py) that DroidRun invokes:

log_price: Parses unstructured text from the screen into structured JSON.

prepare_cart: Uses UIAutomator2 and ADB to physically click buttons and type text on the device.