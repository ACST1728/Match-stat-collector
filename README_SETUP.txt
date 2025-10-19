Rugby Stats App v3z — Ready-to-Deploy

What’s inside
-------------
- streamlit_app.py       Login wrapper + admin tools (launches your existing app)
- rugby_stats_app_v3y.py Your original application (unchanged)
- requirements.txt       Cloud-safe dependencies (Python 3.13 compatible)

Default admin (created on first run)
------------------------------------
Username: ACST28
Password: COYB1527

Local run
---------
pip install -r requirements.txt
python -m streamlit run streamlit_app.py

Deploy to Streamlit Cloud
-------------------------
1) Create a GitHub repo and upload all three files:
   - streamlit_app.py
   - rugby_stats_app_v3y.py
   - requirements.txt
2) On share.streamlit.io → New app → select your repo/branch.
3) Set Main file path to: streamlit_app.py
4) Deploy. App will show a Login sidebar. Sign in with the admin above.
5) Add more users under: Admin tools → User Management.

Where is the database?
----------------------
- By default, the app creates/uses a local SQLite file named: rugby_stats.db
- To change the path, set an environment variable or Streamlit secret:
  RUGBY_DB_PATH = "/path/to/your/db.sqlite3"

Tips
----
- If you ever can’t log in, delete rugby_stats.db to reset (dev only), or
  set a new admin via RUGBY_DB_PATH pointing to a fresh db path.
