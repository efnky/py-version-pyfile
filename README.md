# py-version-pyfile

A stdlib HTTP server that returns the running **`sys.version`**, with a
**`.python-version`** file pinning `3.11`.

## Expected on deploy
**The buildpack should install the pinned Python (3.11).** `GET /` returns the
actual runtime Python version, so the response directly shows whether the pin
was honored (expect `python 3.11.x`). `requirements.txt` carries one unused pure
dep (`requests`) so Python is detected; the app itself is stdlib-only.

> Verifies whether komuta's build honors `.python-version` or ignores it (using
> a fixed base image instead).

## Run
```bash
python main.py    # GET / -> python <version>
```
