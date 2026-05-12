### 描述

The sidebar components that appear across multiple pages of the original site are completely missing. These include the "About Microservices.io" author section, the "Recent posts" listing, and various promotional/resource sections.

### 复现步骤

1. Start the application
2. Open the homepage
3. Look for sidebar content on the left and right sides of the page

### 期望行为

The homepage and other pages should display:
- **Left sidebar**: "Recent posts" section with an RSS feed icon and a list of the 10 most recent blog posts with dates
- **Right sidebar (homepage)**: "About Microservices.io" with author photo, bio, and book mention; "Need help modernizing your architecture?" section; "Microservices Patterns, 2nd edition" book promotion; "ASK CHRIS" question form link; "NEED HELP?" consulting info; "PREMIUM CONTENT" link; "MICROSERVICES WORKSHOPS" info; example applications link; virtual bootcamp info; newsletter signup
- **Left sidebar (other pages)**: "About Microservices.io" author section with the same bio and book info

### 实际行为

No sidebar components are implemented. No templates or HTML for any sidebar content exist.
