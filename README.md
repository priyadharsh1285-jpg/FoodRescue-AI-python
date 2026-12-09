# FoodRescue AI (Python / Flask version)

Surplus food donation website with a Python backend and SQLite database.

## Features
- Donor registration saved in the database (hotel, function or home)
- Organization registration (NGOs, orphanages, old-age homes, charities)
- Python matching: nearest organization whose food need fits the quantity
- Donor delivery or organization pickup choice
- Donation status saved per donation ID (status steps are simulated by time)
- Admin page at /admin (password protected)

## Run on your computer
1. Install Python 3.9 or newer
2. `pip install -r requirements.txt`
3. `python app.py`
4. Open http://127.0.0.1:5000

## Admin page
Open /admin. Default login is `admin` / `admin123`. Change it before publishing:
- Windows: `set ADMIN_PASSWORD=YourStrongPassword`
- Linux/Mac: `export ADMIN_PASSWORD=YourStrongPassword`

## Put it online (GitHub Pages cannot run Python)
Use a Python host such as PythonAnywhere or Render. Start command: `gunicorn app:app`.
Note: free hosts may reset the SQLite file, so use a hosted database for real use.

## Limits
- Sample organizations are fictional
- Distance is a straight-line estimate, not a road route
- No donor login yet, and no real SMS or live delivery tracking
