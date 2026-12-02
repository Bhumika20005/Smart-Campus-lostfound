CAMPUSFIND - UPDATED FLASK PROJECT

WHAT IS INCLUDED
- Responsive home page and consistent styling
- Lost and found item reports
- Search by item, description, location and category
- Account signup/login/logout with hashed passwords
- Private dashboard for your reports and claims
- Claim submission and approve/reject workflow
- Basic suggested matches by opposite report status + same category
- Admin overview (restricted to ADMIN_EMAIL)
- SQLite for local testing; PostgreSQL when DATABASE_URL is configured

LOCAL SETUP (VS CODE / WINDOWS)
1. Extract this ZIP into a NEW folder. Keep your old folder and backup unchanged.
2. Open the new folder in VS Code.
3. Open Terminal > New Terminal.
4. Run: py -m venv venv
5. Run: venv\Scripts\activate
6. Run: pip install -r requirements.txt
7. Run: py app.py
8. Open http://127.0.0.1:5000

The local SQLite database is created automatically in this folder. The first run starts with an empty database. Keep the folder if you want to retain local test records.

RENDER + PERSISTENT DATABASE
1. Create a PostgreSQL database with a provider such as Supabase.
2. Copy its PostgreSQL connection URI. If it starts with postgres://, the app converts it automatically.
3. In Render > your web service > Environment, add:
   DATABASE_URL = your PostgreSQL connection URI
   SECRET_KEY = a long random secret value
   ADMIN_EMAIL = the exact email address used by the admin account
4. Ensure requirements.txt is in the repository root, then deploy.
5. Register using the email configured in ADMIN_EMAIL. That account sees the Admin link.

IMPORTANT
- Do not commit DATABASE_URL or SECRET_KEY to GitHub.
- Do not share database credentials in chat or screenshots.
- The database schema is created automatically. This version intentionally starts with a fresh database; it does not import the old four test reports.
- Contact details are not shown on public item listings or detail pages. They are stored for the report owner/admin workflow; direct contact exchange is not yet automated.
- Image uploads, email notifications and advanced text-based matching are not included in this first working version and can be added in a later version.
- The Supabase free tier and Render free tier have their own limits. This setup avoids losing data just because the Render web service sleeps/restarts, but it is not a guarantee of unlimited free hosting.
