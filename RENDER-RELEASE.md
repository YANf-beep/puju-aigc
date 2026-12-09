# Render release update

Source: local tested commit 2eb5516, based on upstream a10defd.

`puju-render-update.zip` contains the updated application source, built frontend, gallery examples, tests and documentation. No credentials or runtime databases are included.

Render Build Command:

```sh
python -m zipfile -e puju-render-update.zip . && pip install -r requirements.txt
```

Start Command remains `uvicorn app.api.main:app --host 0.0.0.0 --port $PORT`.

Secrets and activated-model settings are supplied only through Render Environment Variables. Unused older hashed frontend assets may remain in the repository; the new index references only the new assets.
