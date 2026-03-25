# Django JWT Auth API

A REST API built with Django and Django REST Framework featuring JWT authentication, a custom user model, and PostgreSQL.

## Stack

- **Django 6.0.3** — web framework
- **Django REST Framework** — API layer
- **SimpleJWT** — JWT token authentication
- **PostgreSQL** — database
- **django-cors-headers** — CORS support for frontend integration

## Features

- Custom user model with email + username
- JWT authentication (access + refresh tokens)
- User registration and login
- Protected profile endpoint
- CORS configured for local frontend development

## Project Structure

```
core/
├── core/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── users/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
├── manage.py
└── requirements.txt
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

### 2. Create and activate virtual environment

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create PostgreSQL database

```bash
sudo -u postgres psql
```

```sql
CREATE DATABASE db;
CREATE USER admin WITH PASSWORD '1234';
GRANT ALL PRIVILEGES ON DATABASE db TO admin;
\q
```

### 5. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Start the server

```bash
python manage.py runserver
```

API will be available at `http://localhost:8000`.

## Endpoints

| Method | URL | Auth required | Description |
|--------|-----|---------------|-------------|
| POST | `/api/users/register/` | No | Create a new user |
| POST | `/api/users/login/` | No | Get access + refresh tokens |
| POST | `/api/users/token/refresh/` | No | Get a new access token |
| GET | `/api/users/profile/` | Yes | Get current user data |

## Usage

### Register

```bash
curl -X POST http://localhost:8000/api/users/register/ \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "username": "user", "password": "securepass123"}'
```

### Login

```bash
curl -X POST http://localhost:8000/api/users/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "securepass123"}'
```

Response:

```json
{
    "access": "eyJhbGci...",
    "refresh": "eyJhbGci..."
}
```

### Access protected endpoint

```bash
curl http://localhost:8000/api/users/profile/ \
  -H "Authorization: Bearer eyJhbGci..."
```

Response:

```json
{
    "id": 1,
    "email": "user@example.com",
    "username": "user"
}
```

### Refresh access token

```bash
curl -X POST http://localhost:8000/api/users/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "eyJhbGci..."}'
```

## Token Lifetime

| Token | Lifetime |
|-------|----------|
| Access | 30 minutes |
| Refresh | 7 days |

## Environment Variables

Before deploying, move sensitive values out of `settings.py` into environment variables:

- `SECRET_KEY`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`

## Notes

- `DEBUG = True` and `ALLOWED_HOSTS = ['*']` are set for development only — change both before deploying to production
- Passwords are stored using Django's PBKDF2 hashing algorithm
- CORS is currently allowing `http://localhost:3000` for local Next.js development