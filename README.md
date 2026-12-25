# Canvas Plant

> **Full-stack environmental fundraising platform for mangrove planting** — built for Canisius Vanguard SDGs (Kolese Kanisius) to support coastal restoration in Muara Gembong.

![Python](https://img.shields.io/badge/Python-3.12.3-3776AB) ![Django](https://img.shields.io/badge/Django-092E20) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1) ![React](https://img.shields.io/badge/React-18.3.1-61DAFB) ![MUI](https://img.shields.io/badge/MUI-5.16.4-007FFF) ![Webpack](https://img.shields.io/badge/Webpack-5.93.0-8DD6F4)

Canvas Plant is a unified Django and React web application that lets supporters sponsor mangrove trees (configured at IDR 15,000/tree toward a 1,000-tree target), upload payment proof, track campaign progress, search verified contributions, and view donor leaderboards. Designed as a single Django project serving both a REST API and a Webpack-bundled React SPA, it eliminates separate frontend/backend hosting overhead while centralizing transaction verification in Django Admin. Over the course of the initiative, the platform helped raise **Rp19,000,000** for mangrove planting.

---

## Architecture

```mermaid
flowchart LR
    Users(["Donors"])
    Admins(["Organizers (Superuser)"])
    FE["React 18 + MUI 5 SPA<br/>(Webpack 5 bundle)"]
    BE["Django + DRF + Admin<br/>(Gunicorn / WhiteNoise)"]
    DB[("PostgreSQL")]
    EXT["Cloudinary<br/>(Media Storage)"]

    Users --> FE --> BE --> DB
    Admins --> BE
    BE --> EXT
```

### Key Engineering Decisions
- **Single-Origin Django + Webpack SPA:** `frontend/webpack.config.js` compiles React 18 into `frontend/static/frontend/main.js`, rendered inside `frontend/templates/index.html` and served with WhiteNoise (`CompressedManifestStaticFilesStorage`). This keeps deployment to one Gunicorn web process and lets Axios reuse Django's same-origin `csrftoken` cookie without CORS configuration, at the cost of coupling frontend builds to Django's static asset pipeline.
- **Manual Payment-Proof Verification Gate:** Instead of integrating a live payment gateway, `PostTransaction` accepts multipart proof-of-payment uploads (`transaction_prove`) and saves each record with `is_success=False`. Organizers verify transactions through Django Admin (`TransactionAdmin`), which locks all fields except `is_success`, `amount`, and `type` and provides a bulk `toggle_is_success` action — avoiding payment gateway fees while trading instant confirmation for manual review latency.
- **Denormalized Donor Totals Synced via Signals:** The `User` model stores pre-aggregated `tree` and `donation` counters kept in sync by a `post_save` signal in `api/signals.py` whenever a `Transaction` is saved (with explicit refreshes on `GetUser` and `PostTransaction`). This turns `/api/leaderboard/tree` into a simple filtered order-and-limit query (`[:20]`) rather than aggregating transactions on every read, trading extra write-time queries for fast leaderboard reads.
- **Cloud Media Offloading & Email-Keyed Donor Identity:** Routing `DEFAULT_FILE_STORAGE` to `cloudinary_storage.storage.MediaCloudinaryStorage` keeps uploaded receipts off Heroku's ephemeral disk. Modeling `User` with `email` as the primary key and a unique international `PhoneNumberField` (default region `ID`) lets `TransactionSerializerPOST.create()` reconcile returning donors cleanly while rejecting email/phone mismatches across records.

---

## Modules

| Module | Path | Stack | Purpose |
| :--- | :--- | :--- | :--- |
| **Project Config** | `CanisiusVanguardSDG/` | Django, `environ`, `dj_database_url`, `django_heroku`, WhiteNoise | Settings, PostgreSQL/Cloudinary wiring, root URL routing, WSGI/ASGI entry points |
| **REST API** | `api/` | Django REST Framework, `phonenumber_field` | `User`/`Transaction` models, signal syncing, admin verification, upload/search/leaderboard APIs |
| **Frontend SPA** | `frontend/` | React 18, MUI 5, Axios, React Router 6, Webpack 5, Babel 7 | Campaign landing page, tree sponsorship form, receipt upload, leaderboard, progress bar, and search |
| **Static Assets** | `staticfiles/` | WhiteNoise (`staticfiles.json`) | Collected static output and manifest for Django Admin, DRF, Cloudinary, and bundled assets |

### API Endpoints

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/user/` | Public | Fetch or auto-create donor by `email` (optional `name`, `phone`) and return synced totals |
| `GET` | `/api/transaction/` | `IsSuperUser` | Retrieve a single transaction record by `id` query parameter (excludes `transaction_prove`) |
| `GET` | `/api/donation/` | Public | Return total verified `TREE` count (`{"total": <int>}`) |
| `POST` | `/api/search/` | Public | Search verified transactions by `keyword` on `field` (`user__name`, `message`, or `timestamp`) |
| `POST` | `/api/transaction/post` | Public | Submit a pending (`is_success=False`) transaction with multipart `transaction_prove` image upload |
| `GET` | `/api/leaderboard/tree` | Public | Return top 20 donors with non-zero verified tree counts ordered by `-tree` |
| `GET` | `/api/leaderboard/recent` | Public | Return top 20 most recent verified transactions (`name`, `message`, `timestamp`, `amount`) |

---

## Repository Structure

```text
tokinohana-canvas-plant/
├── CanisiusVanguardSDG/    # Django project settings, root URLs, WSGI/ASGI entry points
├── api/                    # Models, serializers, views, permissions, signals, admin, migrations
├── frontend/               # React 18 SPA, Webpack/Babel configs, templates, and CSS
│   ├── src/
│   │   ├── Components/     # Navbar, Footer, ColorPalette, ImageUpload, Popup, form controls
│   │   └── Pages/
│   │       └── CANVASPLANT/# HomePlant, Banner, Tree, Donate, Leaderboard, Progress, PlantingProjects, Search, Success
│   ├── static/css/         # Global stylesheet (index.css)
│   └── templates/          # Django template entry point (index.html)
├── staticfiles/            # WhiteNoise collected static files and manifest (staticfiles.json)
├── manage.py               # Django management CLI
├── Procfile                # Heroku Gunicorn web process definition
├── requirements.txt        # Python dependencies manifest
└── runtime.txt             # Python runtime pin (python-3.12.3)
```

---

## Local Setup

### Prerequisites
- `Python 3.12.3`
- `Node.js` and `npm`
- `PostgreSQL`
- Cloudinary account credentials (for media storage via `cloudinary_storage`)

### Install & Run
```bash
# Backend (Django)
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/ transaction approval
python manage.py collectstatic
python manage.py runserver

# Frontend (React / Webpack)
cd frontend
npm install
npm run build                      # production bundle -> frontend/static/frontend/main.js
# npm run dev                      # watch mode during development
```

### Tests & Useful Commands
```bash
python manage.py test              # Django test suite
python manage.py collectstatic     # rebuild WhiteNoise staticfiles/ manifest
```

---

## Environment Variables

Create a `.env` file in the repository root (loaded by `django-environ` in `CanisiusVanguardSDG/settings.py`) and set:

| Variable | Scope | Purpose |
| :--- | :--- | :--- |
| `SECRET_KEY` | Backend | Django cryptographic secret key (required) |
| `DEBUG` | Backend | Boolean debug toggle (defaults to `False`) |
| `DATABASE_URL` | Backend | PostgreSQL connection string used by `dj-database-url` with SSL required and `conn_max_age=600` (takes precedence when set) |
| `DB_NAME` | Backend | Local PostgreSQL database name (used when `DATABASE_URL` is unset) |
| `DB_USER` | Backend | Local PostgreSQL username |
| `DB_PASSWORD` | Backend | Local PostgreSQL password |
| `DB_HOST` | Backend | Local PostgreSQL host |
| `DB_PORT` | Backend | Local PostgreSQL port |

---

## Deployment

- **Platform & Runtime:** Heroku with `runtime.txt` pinned to `python-3.12.3` and `django_heroku.settings(locals())` applied in `CanisiusVanguardSDG/settings.py`.
- **Web Process:** `Procfile` starts Gunicorn (`gunicorn CanisiusVanguardSDG.wsgi:application --log-file -`).
- **Database, Static & Media:** Heroku's `DATABASE_URL` enables SSL-enforced PostgreSQL pooling (`conn_max_age=600`). WhiteNoise (`CompressedManifestStaticFilesStorage`) serves compiled static assets from `staticfiles/`, while Cloudinary (`MediaCloudinaryStorage`) persists uploaded transaction proofs across dyno restarts.
- **Asset Build Note:** Run `npm run build` inside `frontend/` followed by `python manage.py collectstatic` before deploying so `frontend/static/frontend/main.js` and `staticfiles/staticfiles.json` remain current.

---

## Docs & License

- **License:** All rights reserved — Copyright © 2024, Canisius College (per footer notice in `frontend/src/Components/Footer.js`).
