# Sample Django API App

This is a sample Django application built with uv for dependency management, demonstrating basic backend API development using Django REST Framework (DRF).

## General Django Project Structure

A typical Django project follows this structure:

- **Project Root**: Contains `manage.py`, configuration files, and app directories.
- **Project Directory** (e.g., `myproject/`): Core settings, URLs, and WSGI/ASGI configs.
- **Apps**: Modular components (e.g., `api/`) containing models, views, templates, and static files.
- **Static/Media Files**: For serving CSS, JS, images.
- **Database**: SQLite by default, with migrations in `app/migrations/`.
- **Templates**: HTML templates for rendering views.

Django promotes the "MTV" pattern: Model (data), Template (presentation), View (logic).

## This Project's File Structure

```
djangotest/
├── .gitignore              # Git ignore rules
├── .python-version         # Python version for uv
├── README.md               # This file
├── main.py                 # Entry point (from uv init, not used)
├── manage.py               # Django management script
├── pyproject.toml          # uv project configuration
├── uv.lock                 # uv dependency lock file
├── myproject/              # Main Django project directory
│   ├── __init__.py
│   ├── asgi.py             # ASGI config for async servers
│   ├── settings.py         # Project settings (apps, DB, etc.)
│   ├── urls.py             # Root URL configuration
│   └── wsgi.py             # WSGI config for servers
├── api/                    # Django app for API functionality
│   ├── __init__.py
│   ├── admin.py            # Admin interface registration
│   ├── apps.py             # App configuration
│   ├── migrations/         # Database migrations
│   │   ├── __init__.py
│   │   └── 0001_initial.py # Initial migration for Item model
│   ├── models.py           # Data models (Item)
│   ├── serializers.py      # DRF serializers for API
│   ├── tests.py            # Unit tests
│   ├── urls.py             # App URL routing
│   └── views.py            # API views (ItemViewSet)
└── db.sqlite3              # SQLite database file
```

## How to Run

### Prerequisites
- Install uv: Follow instructions at https://github.com/astral-sh/uv

### Setup
1. Clone or navigate to the project directory.
2. Install dependencies:
   ```
   uv sync
   ```
3. Run database migrations:
   ```
   uv run python manage.py migrate
   ```

### Running the App
Start the development server:
```
uv run python manage.py runserver
```

The app will be available at `http://127.0.0.1:8000/`.

### API Endpoints
- **GET/POST** `/api/items/`: List all items or create a new item.
- **GET/PUT/DELETE** `/api/items/<id>/`: Retrieve, update, or delete a specific item.

Use the browsable API interface at `/api/items/` for testing.

### Additional Commands
- Create a superuser: `uv run python manage.py createsuperuser`
- Run tests: `uv run python manage.py test`
- Access admin: `http://127.0.0.1:8000/admin/` (after creating superuser)