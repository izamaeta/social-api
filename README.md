# Social Media API

A REST API for a small social media backend: users, posts and votes, built with FastAPI and PostgreSQL, with Redis for login rate limiting and response caching.

## Origin

The project started from Sanjeev Thiyagarajan's FastAPI course (freeCodeCamp), which covers the core CRUD endpoints, JWT authentication, Alembic migrations, Docker and the first Pytest suite. On top of that foundation I added:

- **Login rate limiting with Redis:** at most 5 attempts per IP per minute; further attempts get `429 Too Many Requests` with a `Retry-After` header.
- **Caching of the posts feed with Redis:** results are cached for 30 seconds per query, invalidated on every create, update or delete. The cache fails open: if Redis is unreachable, the API keeps serving from PostgreSQL.
- **CI/CD hardening:** the pipeline is split into a test job and a build-and-push job; Docker images are pushed only from `main`, through a protected `production` environment.
- **Tests for the new behaviour:** rate limiting and cache-related tests alongside the existing suite (34 tests in total).

## Features

- User registration and login with JWT (OAuth2 password flow), passwords hashed with bcrypt
- Posts: create, read, update, delete, with ownership checks, pagination (`limit`, `skip`) and title search
- Votes: upvote and remove a vote, with vote counts returned on posts
- Database schema managed with Alembic migrations
- Interactive API docs at `/docs` (Swagger UI)

## Tech stack

FastAPI · SQLAlchemy · PostgreSQL · Alembic · Redis · Pytest · Docker / Docker Compose · GitHub Actions

## Project structure

```
app/
  main.py            FastAPI app and router registration
  routers/           auth, users, posts, votes
  models.py          SQLAlchemy models
  schemas.py         Pydantic schemas
  oauth2.py          JWT creation and verification
  rate_limiter.py    Redis-based login rate limiter
  redis_client.py    Redis client and fail-open cache helpers
alembic/             database migrations
tests/               Pytest suite
```

## Running locally with Docker

```bash
cp .env.example .env          # then fill in the values
docker compose up --build
docker compose exec api alembic upgrade head
```

The API is then available at http://localhost:4000 and the docs at http://localhost:4000/docs.

## Running the tests

The tests need PostgreSQL and Redis. They create and drop a separate database named `<DATABASE_NAME>_test`.

```bash
pip install -r requirements.txt
pytest
```

## CI/CD

GitHub Actions (`.github/workflows/build-deploy.yml`) runs on every push and pull request:

1. **test:** starts PostgreSQL and Redis service containers and runs the full Pytest suite.
2. **build_and_push:** after the tests pass, on pushes to `main` only, builds the Docker image and pushes it to Docker Hub.
