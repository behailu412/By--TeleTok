# BY_TeleTok

## Deploy (Render + Aiven)

This project expects a database connection URL to be provided via environment variables.

Required environment variables:
- `DATABASE_URL`: Connection string from Aiven (Postgres or MySQL) in a format compatible with SQLAlchemy.
  - Examples:
    - Postgres: `postgresql+psycopg2://...` (or `postgres://...` / `postgresql://...`)
    - MySQL: `mysql+pymysql://...` (or `mysql://...`)
- `SECRET_KEY`: Flask session signing key (set this to a strong random value).

Notes:
- User uploads are stored in the local `uploads/` directory on the Render container filesystem.
- If `default.jpg` is missing, the server generates a placeholder image dynamically.