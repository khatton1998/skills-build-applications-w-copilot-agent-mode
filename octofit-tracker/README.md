# OctoFit Tracker (scaffold)

Minimal scaffold for the OctoFit Tracker project.

Structure

```
octofit-tracker/
├── backend/
│   └── requirements.txt
└── frontend/
```

Quick setup (Linux / bash)

```bash
# create python venv
python3 -m venv octofit-tracker/backend/venv
source octofit-tracker/backend/venv/bin/activate
# install requirements
pip install -r octofit-tracker/backend/requirements.txt
```

Ports used (do not change):

- `8000` (public) - Django dev server
- `3000` (public) - React dev server (frontend)
- `27017` (private) - MongoDB

Refer to the project instructions for more details.
