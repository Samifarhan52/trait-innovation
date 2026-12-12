# TRAIT Innovation Web Platform

Flask web application for **TRAIT Innovation** (`www.traitinnovation.com`), configured for deployment on Vercel (`@vercel/python`).

## Project Structure

- `app.py` — Flask application routes, API handlers, and Admin Console controllers
- `admin_store.py` — JSON-backed CMS configuration and activity logging store
- `templates/` — Jinja2 templates for all pages and reusable UI components
- `static/` — CSS, JavaScript modules, brand assets, favicons, and SEO files (`robots.txt`, `sitemap.xml`)
- `data/` — Runtime CMS configuration (`admin_store.json`)
- `vercel.json` — Vercel serverless routing configuration

## Local Development

```bash
pip install -r requirements.txt
python app.py
```

The server listens on `http://localhost:5000` (or the `PORT` environment variable).
