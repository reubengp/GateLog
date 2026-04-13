# GateLog - Apartment Guest Register

GateLog is a simple Flask web application for apartment guest management with separate resident and security logins.

## Features

- Resident login with flat number and password
- Security login with security name and password
- Residents can add, view, and delete guests
- Security can view all guest records
- Security can mark guest entry and exit times
- In-memory storage with no database setup required

## Run Locally

Open Terminal and run:

```bash
cd "/Users/geephylimon/Documents/New project/GateLog-Apartment-Guest-Register"
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

Then open:

`http://127.0.0.1:5001`

## Run on Replit

1. Create a new Replit project and upload this folder.
2. Replit will install dependencies from `requirements.txt`.
3. Click `Run`.
4. Replit will start the app using the `.replit` configuration and expose the web preview automatically.

## Demo Credentials

### Resident

- Flat Number: `A101`
- Password: `resident123`

### Security

- Security Name: `Security 1`
- Password: `gate123`

- Security Name: `Security 2`
- Password: `gate234`

- Security Name: `Security 3`
- Password: `gate345`

## Project Structure

```text
GateLog-Apartment-Guest-Register/
├── app.py
├── requirements.txt
├── README.md
├── static/
│   └── style.css
├── templates/
│   ├── add_guest.html
│   ├── login.html
│   ├── resident.html
│   └── security.html
└── test_app.py
```

## Notes

- Data is stored in memory, so guest records reset whenever the app restarts.
- Timestamps are generated using Python's `datetime`.
- The app reads `PORT` and `HOST` from environment variables, which makes it compatible with Replit.
