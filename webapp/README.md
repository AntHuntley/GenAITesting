# Webapp (GenAITesting)

This folder contains a minimal Flask application used as a landing page for Gen AI experiments.

Run (development)

1. Install dependencies from repo root:

```bash
python3 -m pip install -r requirements.txt
```

2. Start the Flask development server (bind to all interfaces so previews/forwarding works):

```bash
python3 -m flask --app webapp.app run --host=0.0.0.0 --port=5000
```

3. Open the app in your browser at `http://127.0.0.1:5000` or use your remote environment's forwarded/preview URL.

Tips
- When running in Codespaces or a devcontainer, forward port `5000` in the IDE's Ports view.
- The PID helper used in automated checks stores the server PID at `/tmp/flask.pid` when started via helper commands. Use `kill $(cat /tmp/flask.pid)` to stop.

Development notes
- Templates: `webapp/templates/index.html`
- Static files: `webapp/static/` (CSS and `img/` placeholders)
- If you plan to add routes, keep them small and add matching tests and a `webapp/README.md` section explaining their behavior.
