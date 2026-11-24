# Clothing E-commerce Backend

A FastAPI-based REST API for a clothing e-commerce store serving Men, Women, and Kids collections. The backend provides authentication, product discovery, catalog filtering, cart-related services, order creation, Stripe payment records, Redis caching, email support, and PostgreSQL persistence.

- **API:** FastAPI + Uvicorn
- **Database:** PostgreSQL + SQLAlchemy Async ORM
- **Migrations:** Alembic
- **Cache:** Redis
- **Payments:** Stripe
- **Authentication:** JWT and bcrypt
- **Email:** FastAPI-Mail
- **Containerization:** Docker and Docker Compose

## Features

- User registration and login with bcrypt password hashing
- JWT access tokens and guest-token support
- Men, women, kids, and unisex product catalog support
- Product filtering by gender, category, price range, and search text
- Product variants with SKU, size, color, pricing, and stock tracking
- Categories, product images, reviews, wishlists, and address models
- Guest and authenticated cart data models with guest-cart merge support
- Order creation with inventory locking and coupon support
- Stripe Payment Intent records and webhook handling
- Order status history and payment status tracking
- Redis cache wrapper with JSON serialization
- Interactive Swagger/OpenAPI documentation
- PostgreSQL and Redis available through Docker Compose

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python 3.11 |
| API framework | FastAPI |
| ASGI server | Uvicorn |
| Database | PostgreSQL 15 |
| ORM | SQLAlchemy 2.0 (async) |
| Database driver | asyncpg / psycopg2-binary |
| Migrations | Alembic |
| Cache | Redis |
| Authentication | python-jose, bcrypt |
| Validation | Pydantic v2 |
| Payments | Stripe |
| Email | FastAPI-Mail |
| Rate limiting | SlowAPI |
| Containers | Docker / Docker Compose |

## Project Structure

```text
.
├── app/
│   ├── main.py                 # FastAPI application entry point
│   ├── api/v1/
│   │   ├── auth.py             # Registration, login, and guest tokens
│   │   ├── products.py         # Product list and detail endpoints
│   │   ├── orders.py           # Order placement endpoint
│   │   └── webhooks.py         # Stripe webhook handling
│   ├── core/
│   │   ├── cache.py            # Async Redis wrapper
│   │   ├── config.py           # Environment-based settings
│   │   ├── database.py         # Async SQLAlchemy engine and sessions
│   │   ├── email.py            # FastAPI-Mail configuration
│   │   └── security.py         # Password hashing and JWT utilities
│   ├── models/
│   │   ├── models.py           # SQLAlchemy entity definitions
│   │   └── base.py             # Shared declarative base
│   ├── schemas/
│   │   └── schemas.py          # Pydantic request/response schemas
│   └── services/
│       ├── cart_service.py     # Cart operations and guest-cart merging
│       └── order_service.py    # Order, coupon, inventory, and payment logic
├── alembic/
│   ├── env.py                  # Migration environment
│   └── versions/               # Migration revision files
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
└── requirements.txt
```

## API Overview

The API is served under `/api/v1`. Interactive documentation is available at:

- Swagger UI: `http://localhost:8000/api/v1/docs`
- OpenAPI JSON: `http://localhost:8000/api/v1/openapi.json`
- Health check: `http://localhost:8000/health`

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/register` | Register a customer and return a JWT |
| `POST` | `/api/v1/auth/login` | Authenticate a customer and return a JWT |
| `POST` | `/api/v1/auth/geust-token` | Generate a guest JWT (the route is intentionally spelled as implemented) |

Example registration request:

```bash
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "customer@example.com",
    "password": "a-secure-password",
    "first_name": "Example",
    "last_name": "Customer"
  }'
```

### Products

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/products/` | List products with optional filters |
| `GET` | `/api/v1/products/{slug}` | Retrieve a product by slug |

Supported list query parameters:

- `gender`: `men`, `women`, `kids`, or `unisex`
- `category_slug`: category slug
- `min_price`: minimum base price
- `max_price`: maximum base price
- `search`: search product name or description
- `skip`: pagination offset
- `limit`: page size (default `20`)

Example:

```bash
curl "http://localhost:8000/api/v1/products/?gender=women&category_slug=dresses&min_price=20&max_price=200&limit=20"
```

### Orders

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/orders/` | Place an order |

Example payload:

```json
{
  "shipping_address_id": "00000000-0000-0000-0000-000000000000",
  "billing_address_id": null,
  "coupon_code": "WELCOME10",
  "stripe_payment_intent_id": "pi_example"
}
```

### Stripe Webhooks

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/webhooks/stripe` | Process Stripe payment events |

The webhook currently handles successful and failed Payment Intent events and updates payment and order statuses.

## Data Model

The SQLAlchemy models cover:

- Users and addresses
- Categories and product-category relationships
- Products, variants, and images
- Reviews and wishlists
- Guest and authenticated carts
- Orders, order items, and order status history
- Payments
- Coupons
- Shipping zones
- Administrative activity logs

Database tables are declared in `app/models/models.py` and exposed through `app/models/__init__.py`.

## Environment Variables

Create a `.env` file in the project root before starting the API.

```dotenv
# Database
DATABASE_URL=postgresql+asyncpg://postgres:1009@localhost:5432/ecommerce
REDIS_URL=redis://localhost:6379

# JWT authentication
SECRET_KEY=replace-with-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Stripe
STRIPE_API_KEY=sk_test_replace_me
STRIPE_WEBHOOK_SECRET=whsec_replace_me

# Email (if order emails are enabled)
MAIL_USERNAME=your-email@example.com
MAIL_PASSWORD=your-email-password-or-app-password
MAIL_FROM=noreply@example.com
MAIL_PORT=587
MAIL_SERVER=smtp.example.com

# Optional application settings
API_V1_PREFIX=/api/v1
RATE_LIMIT_DEFAULT=100/minute
```

Required settings are validated when `app/core/config.py` is imported. Docker Compose also provides PostgreSQL and Redis defaults, but the API container still requires `.env`.

> Do not commit real secrets or credentials. Use separate test credentials for Stripe and mail providers.

## Running with Docker Compose

The recommended setup starts PostgreSQL, Redis, and the FastAPI application:

```bash
cp .env.example .env
# Edit .env with real or test credentials
docker compose up --build
```

If `.env.example` is not present, create `.env` manually using the environment template above.

Services:

- API: `http://localhost:8000`
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`

Useful commands:

```bash
docker compose logs -f api
docker compose ps
docker compose down
docker compose down -v  # Remove containers and the PostgreSQL volume
```

## Running Locally

### Primitives

- Python 3.11+
- PostgreSQL
- Redis

### Setup

```bash
git clone https://github.com/salmanbashar1009/ecommerce-backend.git
cd ecommerce-backend

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt

cp .env.example .env
# Edit .env with local database, Redis, JWT, Stripe, and mail settings
```

Start PostgreSQL and Redis locally or with Docker:

```bash
docker compose up db redis
```

Then run database migrations and start the API:

```bash
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## Database Migrations

Alembic reads database settings from `app/core/config.py`. It automatically converts an `asyncpg` database URL to a synchronous URL for migrations.

```bash
# Create a migration after changing models
alembic revision --autogenerate -m "describe the change"

# Apply migrations
alembic upgrade head

# Undo the latest migration
alembic downgrade -1
```

The `alembic/versions/` directory is currently prepared but contains no checked-in revisions.

## Cache

`app/core/cache.py` provides an asynchronous Redis wrapper with:

- JSON serialization and deserialization
- Configurable expiration
- Graceful failure handling
- Product-key invalidation helpers

Example Redis URL:

```text
redis://localhost:6379
```

## Development Notes

- CORS currently allows all origins. Restrict `allow_origins` before production deployment.
- Order placement currently uses a mock user ID and cart-item behavior in the route/service flow.
- Authentication exists, but production authorization dependencies are not fully wired into all protected routes.
- The guest route is currently named `/api/v1/auth/geust-token`.
- The webhook module is not included by `app/main.py` yet.
- The current model/schema code contains fields and implementation details that should be reviewed before release (for example, cart and order edge cases, email configuration fields, and product gender spelling).
- No automated test suite is currently included in the repository.
- The checked-in Docker Compose credentials are development defaults and should be replaced for any shared or public environment.

## Contributing

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Install dependencies and make your changes.
4. Test the API locally with PostgreSQL and Redis running.
5. Commit the change and open a pull request.

## License

No license has been added to this repository. All rights are retained by the repository owner unless a license is explicitly added.
