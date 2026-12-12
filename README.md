# tenant move-in check for Windows Python

Matches the tenant at move-in to their application. Built for Windows Python in Python.

The agent takes a selfie at handover and compares it with the photo from the application.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Only tested on the hardware I had around, so your mileage may vary.
