# Step-up face check (Windows Python)

Asks for a face check only when a login or payment looks risky. I put this together in Python for Windows Python.

Risk rules run on the backend. The capture page opens only when they fire.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Not production code. Review the thresholds before you ship anything.
