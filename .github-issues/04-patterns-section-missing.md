### 描述

The Patterns section is entirely missing. This is the core content section of microservices.io, presenting a comprehensive pattern language for microservice architectures.

### 复现步骤

1. Start the application
2. Navigate to `/patterns/index.html` or click "Patterns" in the navigation

### 期望行为

A patterns index page should be displayed showing:
- Title "A pattern language for microservices"
- A link to Chinese translation
- A large architecture diagram showing the Microservice Architecture Pattern Language with categories including Application patterns, Application Infrastructure patterns, and Infrastructure patterns
- Clickable pattern boxes that link to individual pattern pages
- Individual pattern pages (e.g., `/patterns/microservices.html`) with structured content: Context, Problem, Forces, Solution, Examples, Related patterns

### 实际行为

No patterns page, routes, or templates exist. Navigating to the patterns URL returns nothing.
