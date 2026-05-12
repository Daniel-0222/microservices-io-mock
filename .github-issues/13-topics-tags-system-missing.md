### 描述

The Topics/Tags browsing system is missing. The original site has an extensive tag-based content organization system that appears on multiple pages as a sidebar and links within content.

### 复现步骤

1. Start the application
2. Look for topic tags on article pages, the homepage, or navigate to `/tags/index.html`
3. Try clicking on any topic tag (e.g., "DDD", "sagas", "kubernetes")

### 期望行为

- Multiple pages should display tag links next to content (e.g., articles tagged with "pattern", "application architecture")
- A Topics sidebar should appear on the Articles, Refactoring, Testing, Presentations, and All Posts pages, listing all available tags
- Clicking a tag should navigate to a tag page (e.g., `/tags/DDD`) showing all content with that tag
- An "All content" link at `/tags/index.html` should list all available tags

### 实际行为

No tag system, tag pages, or tag-based browsing exists anywhere in the application.
