# Documentation Boilerplate Usage Guide

Welcome to the **All-in-One Documentation Suite Boilerplate**! This guide will help you customize and deploy this comprehensive documentation solution for your project.

## Table of Contents

- [What's Included](#whats-included)
- [Quick Start](#quick-start)
- [File Structure](#file-structure)
- [Customization Guide](#customization-guide)
  - [Website Configuration](#website-configuration)
  - [Branding & Styling](#branding--styling)
  - [Content Customization](#content-customization)
  - [Architecture Documentation](#architecture-documentation)
  - [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Advanced Features](#advanced-features)
- [Best Practices](#best-practices)
- [FAQ](#faq)

---

## What's Included

This boilerplate provides a complete documentation solution with:

### 1. **Interactive Documentation Website** (`index.php`)
- ✅ WCAG 2.1 Level AA compliant (accessible)
- ✅ Dark/Light mode with localStorage persistence
- ✅ Multi-language support (EN/TR)
- ✅ Three-layer navigation (Tabs, Accordion, Scroll)
- ✅ Interactive API playground with environment switcher
- ✅ Syntax highlighting with code copy buttons
- ✅ Mermaid diagram support
- ✅ Image lightbox with lazy loading
- ✅ Search functionality with keyboard shortcuts
- ✅ Responsive design (mobile-friendly)
- ✅ Print-optimized styles

### 2. **Architecture Documentation Templates**
- **C4 Model Diagrams** (Context, Container, Component)
- **Architecture Decision Records (ADRs)**
- **PlantUML Diagram Examples**
- **Deployment Architecture**

### 3. **Universal Markdown Templates**
- **README.md** - Comprehensive project README
- **CONTRIBUTING.md** - Contribution guidelines
- **API_REFERENCE.md** - Complete API documentation
- **CHANGELOG.md** template
- **CODE_OF_CONDUCT.md** template

### 4. **Diagram Examples**
- Sequence diagrams (Authentication, Order Processing)
- Component diagrams
- State machine diagrams
- Deployment diagrams

---

## Quick Start

### 1. Clone or Download

```bash
# Option 1: Clone this repository
git clone https://github.com/yourusername/boilerplate-document.git
cd boilerplate-document

# Option 2: Download and extract the ZIP
```

### 2. Configure for Your Project

```bash
# Copy this boilerplate to your project directory
cp -r boilerplate-document/* /path/to/your/project/docs/

# Or create a new docs directory
mkdir -p your-project/docs
cp -r boilerplate-document/* your-project/docs/
```

### 3. Customize the Website

Edit `index.php` to match your project:

```php
// Line 9: Update title
<title>Your Project Name - Documentation</title>

// Line 110: Update logo and branding
<a href="#" class="logo">
    <i class="fas fa-book"></i>
    <span>Your Project Docs</span>
</a>

// Line 203-250: Update sidebar navigation to match your content
```

### 4. Test Locally

```bash
# Start a PHP development server
php -S localhost:8000

# Or use Python
python3 -m http.server 8000

# Or use Node.js http-server
npx http-server -p 8000
```

Visit [http://localhost:8000](http://localhost:8000)

### 5. Customize Content

Replace placeholder content with your actual documentation:

- Update `README.md` with your project details
- Update `CONTRIBUTING.md` with your contribution process
- Update `docs/api/API_REFERENCE.md` with your API endpoints
- Create ADRs in `docs/architecture/adr/`
- Add your architecture diagrams

---

## File Structure

```
boilerplate-document/
├── index.php                          # Main documentation website
├── README.md                          # Project README template
├── CONTRIBUTING.md                    # Contribution guidelines template
├── USAGE_GUIDE.md                     # This file
│
├── docs/                              # Documentation directory
│   ├── api/                          # API documentation
│   │   └── API_REFERENCE.md          # API reference template
│   │
│   ├── architecture/                 # Architecture documentation
│   │   ├── c4-model/                # C4 Model diagrams
│   │   │   ├── README.md            # C4 Model guide
│   │   │   ├── 01-system-context.md # System context diagram
│   │   │   ├── 02-container-diagram.md
│   │   │   └── 03-component-diagram.md
│   │   │
│   │   ├── adr/                     # Architecture Decision Records
│   │   │   ├── README.md            # ADR guide
│   │   │   ├── 0001-use-microservices-architecture.md
│   │   │   └── 0002-choose-postgresql-as-database.md
│   │   │
│   │   └── diagrams/                # PlantUML diagrams
│   │       ├── README.md
│   │       ├── sequence-user-authentication.puml
│   │       └── sequence-order-processing.puml
│   │
│   └── guides/                       # User guides (create as needed)
│
└── assets/                           # Static assets
    ├── images/                       # Images and screenshots
    ├── css/                          # Additional CSS (optional)
    └── js/                           # Additional JavaScript (optional)
```

---

## Customization Guide

### Website Configuration

#### 1. Branding & Logo

**Location:** `index.php` lines 110-115

```html
<!-- Change logo icon and text -->
<a href="#" class="logo">
    <i class="fas fa-rocket"></i>      <!-- Change icon -->
    <span>Your Brand</span>            <!-- Change text -->
</a>
```

**Available Icons:** Use any [Font Awesome icon](https://fontawesome.com/icons)

#### 2. Color Scheme

**Location:** `index.php` lines 25-46 (CSS Variables)

```css
:root {
    /* Change accent color (buttons, links, highlights) */
    --accent-color: #2563eb;        /* Blue - change to your brand color */
    --accent-hover: #1d4ed8;        /* Darker shade for hover */

    /* Change success, warning, danger colors */
    --success-color: #059669;       /* Green */
    --warning-color: #d97706;       /* Orange */
    --danger-color: #dc2626;        /* Red */
}
```

**Popular Brand Colors:**
- Stripe: `#635BFF`
- GitHub: `#24292e`
- Twitter: `#1DA1F2`
- Slack: `#4A154B`
- Notion: `#000000`

#### 3. Supported Languages

**Location:** `index.php` lines 1077-1087

```javascript
// Add more languages
const languages = {
    en: 'English',
    tr: 'Türkçe',
    es: 'Español',      // Add Spanish
    fr: 'Français',     // Add French
    de: 'Deutsch'       // Add German
};
```

Then update content in the HTML with language-specific text.

#### 4. Version Dropdown

**Location:** `index.php` lines 127-131

```html
<select id="versionSelect" class="form-select">
    <option>v3.0</option>      <!-- Add your versions -->
    <option>v2.5</option>
    <option>v2.0</option>
    <option>v1.9</option>
</select>
```

#### 5. Navigation Menu

**Location:** `index.php` lines 156-200

```html
<!-- Add/remove navigation sections -->
<div class="nav-section">
    <div class="nav-section-title">Your Section</div>
    <a href="#your-section" class="nav-link">
        <i class="fas fa-your-icon"></i>
        <span>Your Link</span>
    </a>
</div>
```

### Branding & Styling

#### Custom Fonts

Add Google Fonts or custom fonts:

```html
<!-- In <head> section, after line 20 -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

```css
/* Update font-family in body styles */
body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}
```

#### Custom CSS

Add `assets/css/custom.css`:

```css
/* Override or extend styles */
.custom-banner {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 40px;
    color: white;
    text-align: center;
}
```

Include in `index.php`:

```html
<link rel="stylesheet" href="assets/css/custom.css">
```

### Content Customization

#### 1. Update README.md

Replace placeholders:

```markdown
# Your Actual Project Name

Replace "Project Name" with your actual project name throughout the file.

Update badges with real links:
[![Build Status](https://github.com/yourusername/yourproject/workflows/CI/badge.svg)]

Update demo and documentation links:
[Demo](https://demo.yourproject.com)

Add actual installation instructions for your project.
```

#### 2. Update API Documentation

Edit `docs/api/API_REFERENCE.md`:

```markdown
# Update base URL
**Base URL:** `https://api.yourproject.com`

# Add your actual endpoints
### Your Custom Endpoint

GET /api/v1/your/endpoint

(Add request/response examples)
```

#### 3. Add Your Content

Create content in the tabs by editing `index.php`:

**Documentation Tab** (lines 220-400):
- Add your getting started guide
- Add your tutorials
- Add code examples

**API Tools Tab** (lines 402-600):
- Configure API playground with your endpoints
- Add your API key management

**Architecture Tab** (lines 602-800):
- Link to your architecture diagrams
- Add system overview

**Resources Tab** (lines 802-950):
- Add SDK download links
- Add status dashboard integration
- Add changelog

### Architecture Documentation

#### 1. Create C4 Diagrams

Edit files in `docs/architecture/c4-model/`:

**01-system-context.md:**
```markdown
# Update the Mermaid diagram with your systems
```mermaid
graph TB
    USER[Your Users]
    SYSTEM[Your System Name]
    EXTERNAL[Your External Systems]

    USER -->|Uses| SYSTEM
    SYSTEM -->|Integrates with| EXTERNAL
```
```

**02-container-diagram.md:**
- Replace with your actual containers (services, databases, etc.)
- Update technology stack
- Update communication patterns

**03-component-diagram.md:**
- Replace with your actual components
- Update service architecture
- Add your business logic layers

#### 2. Write ADRs (Architecture Decision Records)

Create new ADRs in `docs/architecture/adr/`:

```bash
# Create a new ADR
touch docs/architecture/adr/0003-your-decision.md
```

Use the template from `docs/architecture/adr/README.md`:

```markdown
# ADR-0003: Your Decision Title

**Status:** Proposed
**Date:** 2025-01-XX
**Decision Makers:** Your Name

## Context
Why do we need to make this decision?

## Decision
What did we decide to do?

## Alternatives Considered
What other options did we consider?

## Consequences
What are the trade-offs?
```

#### 3. Add PlantUML Diagrams

Create diagrams in `docs/architecture/diagrams/`:

```plantuml
@startuml Your Diagram Name

actor User
participant "Your Service" as service
database "Your DB" as db

User -> service: Request
service -> db: Query
db --> service: Data
service --> User: Response

@enduml
```

**Generate PNG/SVG:**

```bash
# Install PlantUML
brew install plantuml  # macOS
sudo apt-get install plantuml  # Ubuntu

# Generate diagram
plantuml your-diagram.puml
```

### API Documentation

#### Interactive API Examples

Update the API playground to work with your actual API:

**Location:** `index.php` lines 450-550

```html
<!-- Update default endpoint URL -->
<input
    type="text"
    id="playgroundUrl"
    value="https://api.yourproject.com/v1/users"
>

<!-- Update default headers -->
<textarea id="playgroundHeaders">{
  "Authorization": "Bearer YOUR_API_KEY",
  "Content-Type": "application/json",
  "X-API-Version": "2024-01-01"
}</textarea>
```

#### Environment Configuration

**Location:** `index.php` lines 1245-1252

```javascript
const environments = {
    production: {
        name: 'Production',
        baseUrl: 'https://api.yourproject.com',
        class: 'production'
    },
    staging: {
        name: 'Staging',
        baseUrl: 'https://staging-api.yourproject.com',
        class: 'staging'
    },
    development: {
        name: 'Development',
        baseUrl: 'http://localhost:3000',
        class: 'development'
    }
};
```

---

## Deployment

### Option 1: Static Hosting (Recommended)

The documentation site is a single PHP file that can be served as static HTML by converting it to `.html`:

```bash
# Rename index.php to index.html
mv index.php index.html
```

Deploy to:
- **Vercel:** `vercel deploy`
- **Netlify:** Drag and drop to Netlify
- **GitHub Pages:** Push to `gh-pages` branch
- **AWS S3 + CloudFront:** Upload to S3 bucket

### Option 2: PHP Hosting

Keep as `index.php` and deploy to PHP hosting:

- **Shared Hosting:** Upload via FTP
- **VPS:** Copy files and configure Apache/Nginx
- **PaaS:** Deploy to Heroku, Platform.sh, etc.

### Option 3: Docker

Create `Dockerfile`:

```dockerfile
FROM php:8.2-apache

COPY . /var/www/html/

RUN chown -R www-data:www-data /var/www/html

EXPOSE 80
```

Build and run:

```bash
docker build -t your-docs .
docker run -p 8080:80 your-docs
```

### Option 4: Integrate with Existing Docs Platform

- **GitBook:** Import Markdown files
- **Docusaurus:** Convert to MDX
- **VuePress:** Use as theme
- **MkDocs:** Import documentation structure

---

## Advanced Features

### 1. Add Real API Integration

Replace mock API playground with real API calls:

```javascript
// Update executePlayground() function
async function executePlayground() {
    const method = document.getElementById('playgroundMethod').value;
    const url = document.getElementById('playgroundUrl').value;
    const headers = JSON.parse(document.getElementById('playgroundHeaders').value);
    const body = document.getElementById('playgroundBody').value;

    try {
        const response = await fetch(url, {
            method,
            headers,
            body: method !== 'GET' ? body : undefined
        });

        const data = await response.json();

        // Display real response
        document.getElementById('playgroundResponseData').textContent = JSON.stringify(data, null, 2);
        Prism.highlightAll();
    } catch (error) {
        console.error('API Error:', error);
    }
}
```

### 2. Add Analytics

```html
<!-- Add Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 3. Add Search Functionality

Integrate Algolia DocSearch or custom search:

```javascript
// Update search functionality to use Algolia
docsearch({
  apiKey: 'YOUR_API_KEY',
  indexName: 'your_index',
  inputSelector: '#searchInput',
  debug: false
});
```

### 4. Add Version Switching

Implement version switching with subdirectories:

```
docs/
├── v1.0/index.html
├── v2.0/index.html
└── latest/index.html (symlink to v2.0)
```

### 5. Integrate with CI/CD

Auto-deploy documentation on git push:

```yaml
# .github/workflows/deploy-docs.yml
name: Deploy Docs

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Netlify
        uses: netlify/actions/cli@master
        with:
          args: deploy --prod --dir=docs
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

---

## Best Practices

### 1. Documentation Maintenance

- **Review quarterly:** Update outdated information
- **Version control:** Track documentation changes in Git
- **Keep in sync:** Update docs when code changes
- **Test examples:** Ensure code examples actually work
- **Update diagrams:** Reflect current architecture

### 2. Content Guidelines

- **Be concise:** Get to the point quickly
- **Use examples:** Show, don't just tell
- **Add screenshots:** Visual aids help understanding
- **Link related content:** Help users navigate
- **Include troubleshooting:** Address common issues

### 3. Accessibility

This boilerplate is WCAG AA compliant. Maintain accessibility:

- Use semantic HTML (`<nav>`, `<main>`, `<header>`)
- Include ARIA labels on interactive elements
- Maintain 4.5:1 color contrast ratio
- Support keyboard navigation
- Add alt text to images

### 4. Performance

- **Lazy load images:** Use `loading="lazy"` attribute
- **Minify assets:** Minify CSS/JS for production
- **Use CDN:** Serve from CDN for faster load times
- **Enable caching:** Set appropriate cache headers
- **Optimize images:** Compress images before upload

### 5. SEO

- Add meta tags in `<head>`:
  ```html
  <meta name="description" content="Your project documentation">
  <meta name="keywords" content="your, keywords, here">
  <meta property="og:title" content="Your Project Docs">
  <meta property="og:description" content="Description">
  <meta property="og:image" content="https://yourproject.com/og-image.png">
  ```

---

## FAQ

### Q: Can I use this for commercial projects?

**A:** Yes! This boilerplate is free to use for any purpose, including commercial projects.

### Q: Do I need PHP to use this?

**A:** No. Despite the `.php` extension, this file doesn't use any server-side PHP code. You can rename it to `.html` and serve it statically.

### Q: How do I change the color scheme?

**A:** Edit the CSS custom properties in `index.php` lines 25-46. Change `--accent-color`, `--success-color`, etc.

### Q: Can I add more languages?

**A:** Yes! Add language configurations in the JavaScript section and create translated content sections.

### Q: How do I generate PlantUML diagrams?

**A:** Install PlantUML (`brew install plantuml`) and run `plantuml diagram.puml` to generate PNG/SVG files.

### Q: Can I integrate this with my existing docs?

**A:** Yes! You can use individual components (like the API playground) or integrate the entire site into your existing documentation platform.

### Q: How do I add authentication to the docs site?

**A:** Add authentication middleware in your web server (Apache `.htaccess`, Nginx config) or use a service like Netlify Identity.

### Q: Is this mobile-friendly?

**A:** Yes! The boilerplate is fully responsive and works on all devices.

### Q: Can I customize the syntax highlighting?

**A:** Yes! Edit Prism.js theme link in `index.php` line 16. Browse [Prism themes](https://prismjs.com/).

### Q: How do I update Mermaid diagrams?

**A:** Edit the mermaid code blocks in the HTML. Mermaid.js automatically renders them on page load.

---

## Support & Contributing

### Get Help

- **GitHub Issues:** [Report bugs or request features](https://github.com/yourusername/boilerplate-document/issues)
- **Discord:** [Join our community](https://discord.gg/yourproject)
- **Email:** docs@yourproject.com

### Contribute

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### License

MIT License - feel free to use, modify, and distribute.

---

## Changelog

### v1.0.0 - 2025-01-15

**Initial Release:**
- ✅ Complete documentation website with WCAG AA compliance
- ✅ C4 Model architecture templates
- ✅ ADR templates with examples
- ✅ PlantUML diagram examples
- ✅ Universal Markdown templates
- ✅ Interactive API playground
- ✅ Multi-language support
- ✅ Dark/light mode

---

**Happy Documenting! 📚**

If you find this boilerplate helpful, please ⭐ star the repository!

