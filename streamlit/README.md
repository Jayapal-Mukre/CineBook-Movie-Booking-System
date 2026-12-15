# CineBook — Streamlit edition

This folder contains the original Streamlit application restored from the repository's pre-Flask history.

## Run locally

From the repository root:

```powershell
python -m venv .venv-streamlit
.\.venv-streamlit\Scripts\Activate.ps1
pip install -r streamlit/requirements.txt
streamlit run streamlit/streamlit_app.py
```

## Aiven / Streamlit secrets

The application reads these values from Streamlit secrets (or environment variables):

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `DB_SSL_CA` — the complete PEM certificate contents, not a file path

For local Streamlit use, place the values in `streamlit/.streamlit/secrets.toml`. For Streamlit Community Cloud, add them in the app's Settings → Secrets. Never commit the secrets file or paste real credentials into GitHub.

Example structure (use your own values; do not copy placeholders as working credentials):

```toml
DB_HOST = "your-aiven-host"
DB_PORT = "your-aiven-port"
DB_USER = "your-db-user"
DB_PASSWORD = "your-db-password"
DB_NAME = "movie_booking"
DB_SSL_CA = """-----BEGIN CERTIFICATE-----
PASTE_YOUR_CA_CERTIFICATE_CONTENT_HERE
-----END CERTIFICATE-----"""
```

## Database compatibility warning

This Streamlit version targets the existing Aiven CineBook schema, including the `users.status`, `movies.status='Active'`, `shows.status='Scheduled'`, and `booking_seats.allocation_status` fields.

**Do not run the repository-root `schema.sql` against the existing Aiven database.** That SQL file belongs to the separate Flask ZIP edition and is not a migration for the Aiven schema.

The Streamlit app includes transactional booking logic with `SELECT ... FOR UPDATE`. It uses the existing Aiven database and does not create or migrate tables.
