# Quick Notes

Quick Notes is a simple web application that allows users to write and save personal notes. It is designed for anyone who wants to store short notes and access them later.

![Screenshot](screenshot.png)

## Built with

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)

## Run it on your computer

**Requirements:** Python 3.10 or newer.

### Windows (PowerShell)

Open the project folder in the terminal and run:

```powershell
cd starter
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

Open http://127.0.0.1:5000 in your browser.

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/notes` | Retrieves all notes, newest first |
| POST | `/notes` | Saves a note using `{"text": "..."}` |

## How I tested it

- Started the Flask server successfully.
- Checked that the application opens in the browser.
- Tested saving and displaying notes.
- Tested invalid inputs.
- Checked that saved notes remain available after restarting the server.

**Persistence test result: 2 passed, 0 failed.**

## Project structure

```text
virtualworks-full-stack-development-task-1/
│
├── starter/
│   ├── app.py
│   ├── notes.db
│   ├── requirements.txt
│   └── static/
│       ├── index.html
│       ├── app.js
│       └── style.css
│
├── check_notes.py
├── README.md
└── screenshot.png
```

## What I learned

- Creating a web application using Flask.
- Connecting a Flask application with SQLite.
- Creating API routes using GET and POST methods.
- Using JavaScript Fetch API to communicate with the backend.
- Validating user input.
- Testing API functionality and database persistence.

## Credits

No external images or icons used.