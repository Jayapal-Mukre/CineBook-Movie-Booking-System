# CineBook — Movie Ticket Booking & Seat Allocation System

This repository keeps **two separate editions** of the Team 09 CineBook project:

1. **Streamlit + Aiven edition** — the original working Streamlit application, preserved under `streamlit/` and intended for the existing Aiven MySQL database.
2. **Flask edition** — the Flask application at the repository root, restored from the supplied Team 09 ZIP and intended for its own compatible MySQL schema.

These editions are kept separate because they use different application frameworks and different database schemas.

## Repository layout

```text
.
├── app.py                    # Flask application
├── requirements.txt          # Flask dependencies
├── schema.sql                # Flask ZIP edition schema only
├── templates/                 # Flask Jinja templates
├── static/                    # Flask CSS and JavaScript
└── streamlit/
    ├── streamlit_app.py       # Original Streamlit application
    ├── requirements.txt       # Streamlit dependencies
    └── README.md              # Streamlit + Aiven setup
```

## A. Run the Streamlit + Aiven edition

Use this edition to continue running the existing Streamlit app against your current Aiven database.

From the repository root, on Windows PowerShell:

```powershell
python -m venv .venv-streamlit
.\.venv-streamlit\Scripts\Activate.ps1
pip install -r streamlit/requirements.txt
streamlit run streamlit/streamlit_app.py
```

Configure the Aiven connection and SSL CA certificate in `streamlit/.streamlit/secrets.toml` locally, or in Streamlit Community Cloud → App Settings → Secrets. See [streamlit/README.md](streamlit/README.md) for the required settings.

## B. Run the Flask edition

From the repository root:

```powershell
python -m venv .venv-flask
.\.venv-flask\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python app.py
```

Then open `http://127.0.0.1:5000`. Configure the Flask database variables in `.env` before running it.

The root `schema.sql` belongs only to the Flask ZIP edition and is intended for a separate compatible MySQL database.

## Database safety — read before running SQL

The two editions do **not** share an identical schema:

- Streamlit edition: existing Aiven schema, including `booking_seats` and its allocation status values.
- Flask edition: ZIP schema, including its own seat allocation table and constraints.

**Do not execute the root `schema.sql` against the existing Aiven `movie_booking` database.** It is not a migration and may conflict with the tables used by the working Streamlit application. Do not place database passwords, CA private material, or Streamlit secrets in GitHub.

## Notes

- Keep Streamlit and Flask dependencies in their respective requirements files.
- Use separate virtual environments to avoid dependency conflicts.
- The Flask edition is an academic prototype. Review security controls and test it before any public deployment.
- The Streamlit edition's existing booking flow uses database transactions and row locking; keep the live Aiven schema unchanged unless a reviewed migration and backup are prepared.
