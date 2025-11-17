# GenAITesting

Lightweight repository containing a minimal Flask-based landing page for Gen AI experiments.

Summary
- A small Flask app lives under `webapp/` and serves a dark-themed homepage with placeholder demo cards.
- Static assets (CSS, SVG placeholders) are in `webapp/static/` and templates are in `webapp/templates/`.

Quick start
1. Install dependencies:
```bash
python3 -m pip install -r requirements.txt
```
2. Run the app (development server):
```bash
python3 -m flask --app webapp.app run --host=0.0.0.0 --port=5000
```
3. Open http://127.0.0.1:5000 or use your Codespaces/devcontainer port preview.

Notes
- To stop the test server, find and kill the process (or use the PID saved at `/tmp/flask.pid` when started via helper commands).
- Avoid committing editor or runtime artifacts. A `.gitignore` file is included to prevent common files from being added.

Want changes?
If you want a different language scaffold, Dockerfile, or CI, reply with the target and I will propose a minimal plan before implementing.