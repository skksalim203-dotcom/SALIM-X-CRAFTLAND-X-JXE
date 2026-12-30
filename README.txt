Railway deployment files

Put Procfile and railway.toml in the same project root as main.py and requirements.txt.
Railway build command: pip install -r requirements.txt
Railway start command: python main.py

IMPORTANT: In main.py, replace the hard-coded WEB_PORT = 3334 line with:
WEB_PORT = int(os.environ.get("PORT", os.environ.get("WEB_PORT", "3334")))
This lets Railway supply the public service port.

Keep templates/index.html, devices.json, and all imported local .py files in the project.
Do not commit passwords, access tokens, or private account data to GitHub.
