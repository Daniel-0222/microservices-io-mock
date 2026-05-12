### 描述

The homepage is completely missing. The original site displays a rich homepage with an introduction to microservices, recent blog posts, featured content, and multiple informational sections.

### 复现步骤

1. Start the application
2. Navigate to the root URL (`/`)

### 期望行为

A homepage should be displayed containing:
- A header with the site title "Microservice Architecture" and sponsor attribution
- A "What are microservices?" introductory section with diagrams
- A "New and notable" section highlighting recent content
- Sections about "Microservices enable fast flow", "Design microservices using Assemblage", "Dark energy and dark matter", "The pattern language is your guide", and "Incrementally refactor a monolith to microservices"
- A left sidebar with "Recent posts" listing
- A right sidebar with "About Microservices.io" author info and resource links

### 实际行为

No homepage template or route exists. The `site_sim/templates/` directory is empty.
