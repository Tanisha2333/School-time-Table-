# Where Did My Time Go?

A server-rendered daily activity tracker built with Python, Flask, and SQLite. The browser uses standard HTML forms; there is no client-side JavaScript.

## Run locally

Python 3.10 or newer is recommended.

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. Create an account from the login page; activities are stored per account in `data/time-tracker.sqlite`.

For a persistent session-signing key, set `SECRET_KEY` in the environment before starting the server. The default development key is generated at startup. Set `FLASK_ENV=production` when serving over HTTPS so the authentication cookie is marked Secure.

## Tests

```powershell
python -m unittest -v test_app
```
