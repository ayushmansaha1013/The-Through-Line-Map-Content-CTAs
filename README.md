# The-Through-Line-Map-Content-CTAs
## Structure

| Page | Purpose | Primary CTA |
|------|---------|-------------|
| `index.html` | Value proposition & project overview | View Data Contract Case Study |
| `case-study.html` | Deep dive into DuckDB + Parquet validation system | Inspect GitHub Repository |
| `contact.html` | Direct hire channel & artifact links | Schedule 15-Min Technical Call |

**Navigation Logic:**  
Home → Case Study (proof) → GitHub (code)  
Parallel exit to Contact available on every page.

---

## Tech Stack

- **Frontend:** Semantic HTML5, CSS Grid/Flexbox
- **Styling:** Vanilla CSS (no frameworks, loads in <100ms)
- **Assets:** System fonts (no external font dependencies)
- **Deployment:** Static site (GitHub Pages/Netlify/Vercel)

---

## Quick Start

### Local Development
```bash
git clone https://github.com/ayushmansaha1013/portfolio.git
cd portfolio
# Open in browser
open index.html        # macOS
start index.html       # Windows
