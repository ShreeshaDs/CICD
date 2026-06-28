# Flask CI/CD Portfolio Project

A simple Flask web app with a full CI/CD pipeline — built for resume purposes.

## Stack
- **Python + Flask** — web framework
- **GitHub Actions** — CI (runs tests on every push)
- **Netlify** — CD (auto-deploys on every passing build)

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

Visit `http://localhost:5000`

## Run tests

```bash
pip install pytest
pytest test_app.py -v
```

## Project structure

```
flask-cicd-app/
├── app.py                  # Flask routes
├── requirements.txt        # Python dependencies
├── Procfile                # Deployment command
├── test_app.py             # Automated tests
├── templates/
│   ├── index.html          # Home page
│   └── about.html          # About page
├── static/
│   ├── css/style.css       # Styles
│   └── js/main.js          # Scripts
└── .github/
    └── workflows/
        └── ci.yml          # GitHub Actions CI pipeline
```

## CI/CD flow

1. Push code to `main`
2. GitHub Actions triggers → installs deps → runs pytest
3. If tests pass → Netlify auto-deploys to live URL
